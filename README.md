# Nubis Weather apps

The Flux configuration of two tenants: `nubis`, the Nubis Weather services and
their cache, and `loadtest`, the clients that send them traffic. Each cluster
runs the tenants in the `nubis` and `loadtest` namespaces.

## Layout

```sh
apps/
├── nubis/
│   ├── base/             # everything the tenant runs, with no chart version and no image version
│   │   ├── chart.yaml        # OCIRepository of the microservice chart, signature verified
│   │   ├── images.yaml       # ResourceSets: an image provider and a <service>-image ConfigMap per service
│   │   ├── nubis.yaml        # HelmRelease of the main app, exposed through the gateway
│   │   ├── nowcast.yaml      # HelmReleases of the backends
│   │   ├── forecast.yaml
│   │   ├── climate.yaml
│   │   ├── station.yaml
│   │   ├── satellite.yaml
│   │   ├── radar.yaml
│   │   └── cache.yaml        # HelmRelease of the cache, with the Valkey chart inline
│   ├── dev/              # versions.yaml: main; chart.yaml: the chart from k8s-charts main; cache.yaml: a Valkey 1.x range
│   ├── staging/          # versions.yaml: the latest release; chart.yaml: the latest 1.x release; cache.yaml: a Valkey version
│   └── production/       # versions.yaml: a release per service; chart.yaml: a version; cache.yaml: a Valkey version; two nubis replicas
└── loadtest/
    ├── base/             # web-client and mobile-client load generators
    ├── dev/              # base
    ├── staging/          # base
    └── production/       # base
```

Every service is a HelmRelease of the `microservice` chart from
`oci://ghcr.io/nubis-weather/charts/microservice`, named after the service, so
service `station` is reachable at `http://station:9898` and over gRPC at
`station:9999`. The base sets each service's image repository, gRPC service
name, backends, cache and resources. Each HelmRelease reads `image.tag` and
`image.digest` from the ConfigMap `<service>-image` through `valuesFrom`, so
every service runs `<tag>@<digest>`. The ConfigMaps carry the
`reconcile.fluxcd.io/watch: Enabled` label, so a new tag or digest upgrades
the HelmRelease at once.


Traffic flows through the cluster's Envoy Gateway, the `envoy` Gateway in
`envoy-gateway-system`:

- `nubis` attaches an HTTPRoute for `/` to the Gateway's `http` listener on
  port 80, which `web-client` calls at `http://envoy.envoy-gateway-system/echo`.
- `nubis` attaches a GRPCRoute for every gRPC method it serves to the
  Gateway's `grpc` listener on port 9999, which `mobile-client` calls at
  `envoy.envoy-gateway-system:9999` (`echo.v1.EchoService/Echo`).

Over HTTP and over gRPC alike, `nubis` calls `nowcast`, `forecast` and
`climate`, and `nowcast` calls `station`, `satellite` and `radar`; the other
backends use the cache at `redis://cache:6379`.

The `loadtest` tenant runs `web-client` and `mobile-client` (`podcli` on the
upstream podinfo image), each sending five requests a second. It attaches no
routes: it only calls the Envoy Service, as users outside the cluster would.

The cache is a single [Valkey](https://valkey.io) instance, installed by the
`cache` HelmRelease from the Valkey project's chart
`oci://ghcr.io/valkey-io/valkey-helm/valkey`, with the image the chart ships. It keeps
at most 64 MB, evicts the least recently used keys, persists nothing and
requires no auth: a restart empties it. The chart is not signed, so Flux pulls
it without verifying a signature.

Each environment sets the chart version in its `cache.yaml`. dev follows a
range within the chart's current major version, so it runs each new upstream
release first; staging and production each pin a version. A new release moves
one environment at a time: once dev has run it healthy, a pull request sets it
in `staging/cache.yaml` and the change is promoted to staging; once staging
has run it healthy, a pull request sets it in `production/cache.yaml`, shipped
with a release.

## Environments

Every environment gets its images the same way; only its `versions.yaml`
differs:

1. `versions.yaml` is a ResourceSetInputProvider `image-versions` of type
   `Static`. It names a version per service, or a `channel` for the services
   it does not name: `main` follows the `main` tag, any other value is a
   semver range.
2. The `image-providers` ResourceSet of the base creates a
   ResourceSetInputProvider per service, which looks up that version or channel
   in `ghcr.io/nubis-weather/<service>` every minute and reports its tag and
   digest.
3. The `images` ResourceSet writes the ConfigMap `<service>-image` with that
   `tag` and `digest`.

No digest is written in this repository: the providers resolve it in the
cluster. A HelmRelease waits until its ConfigMap exists: on a new cluster the
services install once the providers have reported their first tag.

| Environment | `versions.yaml` | Chart | Runs |
|---|---|---|---|
| dev | `channel: main` | k8s-charts `main` | what each service publishes from `main`, within a minute of the merge |
| staging | `channel: ">=1.0.0"` | the latest `1.x` release | the latest release of each service, within a minute of the release |
| production | a version per service | the version in `production/chart.yaml` | the releases named in `versions.yaml` |

Naming a service in staging's `versions.yaml` holds it at that release while
the others follow the channel. production also runs `nubis` from a minimum of
two replicas, with a PodDisruptionBudget; dev and staging from one.

Find what a cluster runs, and the releases of a service:

```sh
kubectl -n nubis get configmap <service>-image -o jsonpath='{.data}'
crane ls ghcr.io/nubis-weather/<service> | grep -E '^[0-9]+\.[0-9]+\.[0-9]+$'
```

## Promotion

Every cluster follows its own tag of the `ghcr.io/nubis-weather/k8s-apps`
artifact: dev follows `dev`, staging `staging` and production `production`.

- **dev:** every push to `main` packages `apps/` and moves `dev`, if the
  content changed, and signs the digest with cosign keyless, as
  `push.yaml` on `main`.
- **staging:** the `Promote` workflow points `staging` at the digest of
  `dev`, after verifying its signature. An optional `digest` input makes it
  fail if `dev` has moved on since that digest was checked.
- **production:** a `vX.Y.Z` tag runs the `Release` workflow, which packages
  the tagged commit as `k8s-apps:vX.Y.Z`, points `production` at it and signs
  it as `release.yaml` on that tag. Production accepts only that signature.
  Tag the commit that staging runs:
  ```sh
  flux list artifacts oci://ghcr.io/nubis-weather/k8s-apps --filter-regex '^staging$'
  git tag -s -m vX.Y.Z vX.Y.Z <commit of the staging revision> && git push origin vX.Y.Z
  ```

What a change goes through:

| Change | How |
|---|---|
| A service release | Staging runs it once the service tags it. A pull request sets its version in `production/versions.yaml`; after the merge, promote to staging, then tag a release. |
| A chart change | Dev runs it once it is on k8s-charts `main`, as the chart version `1.0.0+<commit>`; staging runs it once k8s-charts tags a release. A pull request sets the version in `production/chart.yaml`; after the merge, promote to staging, then tag a release. |
| Anything else in `apps/` | A pull request to `main` reaches dev; promote to staging, then tag a release. |

A promotion or a release takes everything merged up to its commit: to hold a
change back, revert it on `main` first.

Each cluster splits the artifact it pulls with an ArtifactGenerator in each
tenant's namespace, which keeps the tenant's `base` and its own environment's
overlay. A change that does not touch what a tenant keeps leaves its artifact
as it was, so nothing in that tenant reconciles.

Show what each environment runs:

```sh
flux list artifacts oci://ghcr.io/nubis-weather/k8s-apps
```

Verify the signature of dev and staging, and of production:

```sh
cosign verify ghcr.io/nubis-weather/k8s-apps:staging \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity https://github.com/nubis-weather/k8s-apps/.github/workflows/push.yaml@refs/heads/main
cosign verify ghcr.io/nubis-weather/k8s-apps:production \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/nubis-weather/k8s-apps/\.github/workflows/release\.yaml@refs/tags/v[0-9]+\.[0-9]+\.[0-9]+$'
```


Pull requests are checked by the `Validate` workflow: `manifests / validate`
builds every overlay and the `loadtest` tenant and validates them against the
Flux schemas, and `actions / validate` lints the workflows.

## License

The services and their chart are derived from
[podinfo](https://github.com/stefanprodan/podinfo), licensed under Apache-2.0.
The cache runs [Valkey](https://github.com/valkey-io/valkey) from the
[valkey-helm](https://github.com/valkey-io/valkey-helm) chart, both licensed
under BSD-3-Clause.
This repository is licensed under the [Apache License 2.0](LICENSE).
