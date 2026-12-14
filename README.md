# Nubis Weather apps

The Flux configuration of two tenants: `nubis`, the Nubis Weather services and
their cache, and `loadtest`, the clients that send them traffic. Each cluster
runs the tenants in the `nubis` and `loadtest` namespaces.

## Layout

```sh
apps/
├── nubis/
│   ├── base/             # everything the tenant runs, as staging and production run it
│   │   ├── chart.yaml        # OCIRepository of the microservice chart, pinned, signature verified
│   │   ├── nubis.yaml        # image pin and HelmRelease of the main app, exposed through the gateway
│   │   ├── nowcast.yaml      # image pins and HelmReleases of the backends
│   │   ├── forecast.yaml
│   │   ├── climate.yaml
│   │   ├── station.yaml
│   │   ├── satellite.yaml
│   │   ├── radar.yaml
│   │   └── cache.yaml        # OCIRepository of the Valkey chart and HelmRelease of the cache
│   ├── dev/              # base, every 1.x chart, the main image of every service
│   ├── staging/          # base
│   └── production/       # base, at least two nubis replicas
└── loadtest/
    └── clients.yaml      # web-client and mobile-client load generators
```

Every service is a HelmRelease of the `microservice` chart from
`oci://ghcr.io/nubis-weather/charts/microservice`, named after the service, so
service `station` is reachable at `http://station:9898` and over gRPC at
`station:9999`. The base sets each service's image repository, gRPC service
name, backends, cache and resources. Each HelmRelease reads `image.tag` and
`image.digest` from the ConfigMap `<service>-image` through `valuesFrom`. The
base pins each image in that ConfigMap, at the top of the service's file, and
dev replaces it. The ConfigMaps carry the `reconcile.fluxcd.io/watch: Enabled`
label, so a new tag or digest upgrades the HelmRelease at once.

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
`oci://ghcr.io/valkey-io/valkey-helm/valkey`, pinned to a version. It keeps
at most 64 MB, evicts the least recently used keys, persists nothing and
requires no auth: a restart empties it. The chart is not signed, so Flux pulls
it without verifying a signature.

## Environments

### dev

dev takes every new `1.x` chart release and runs the image that each service
publishes from its `main` branch:

1. The `image-providers` ResourceSet creates a ResourceSetInputProvider per
   service, which watches the `main` tag of `ghcr.io/nubis-weather/<service>`
   and checks its digest every minute.
2. The `images` ResourceSet writes the ConfigMap `<service>-image` with the
   `tag` and `digest` that each provider reports, in place of the pinned one
   of the base, which the dev overlay drops.

A merge to a service's `main` reaches dev within about a minute, with no change
to this repository. A HelmRelease waits until its ConfigMap exists: on a new
cluster the services install once the providers have reported their first tag.

### staging and production

staging and production run the base as it is: the chart version pinned in
`base/chart.yaml` and, per service, the `main-<commit sha>` tag and digest
pinned in `base/<service>.yaml`. production also runs `nubis` from a minimum
of two replicas, with a PodDisruptionBudget; staging from one.

Find the tag and digest that dev runs, or that a service has on `main`:

```sh
kubectl -n nubis get configmap <service>-image -o jsonpath='{.data}'
crane digest ghcr.io/nubis-weather/<service>:main
crane ls ghcr.io/nubis-weather/<service> | grep '^main-'
```

## Promotion

Every cluster follows its own tag of the `ghcr.io/nubis-weather/k8s-apps`
artifact: dev follows `dev`, staging `staging` and production `production`.

- Every push to `main` packages `apps/` and moves `dev`, if the content
  changed, and signs the digest with cosign keyless.
- The `Promote` workflow, run with `environment: staging`, points `staging`
  at the digest of `dev`; run with `environment: production`, it points
  `production` at the digest of `staging`. It verifies the signature first.
  An optional `digest` input makes it fail if the previous environment's tag
  has moved on since that digest was checked. Promoting to production waits
  for a reviewer of the `production` GitHub Environment.

What a change goes through:

| Change | How |
|---|---|
| A service image | Dev runs it once it is on `main`. A pull request sets its tag and digest in `base/<service>.yaml`; after the merge, promote to staging, then to production. |
| A chart version | Dev runs every `1.x` release. A pull request sets the version in `base/chart.yaml`; after the merge, promote. |
| Anything else in `apps/` | A pull request to `main` reaches dev; promote to staging, then to production. |

A promotion takes everything merged up to the promoted commit: to hold a change
back, revert it on `main` first.

Each cluster splits the artifact it pulls with an ArtifactGenerator in the
tenant's namespace: `nubis` keeps `base` and its own environment's overlay,
`loadtest` keeps `loadtest`. A change that does not touch what a
tenant keeps leaves its artifact as it was, so nothing in that tenant
reconciles.

Show what each environment runs:

```sh
flux list artifacts oci://ghcr.io/nubis-weather/k8s-apps
```

Verify a signature:

```sh
cosign verify ghcr.io/nubis-weather/k8s-apps:<environment> \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity https://github.com/nubis-weather/k8s-apps/.github/workflows/push.yaml@refs/heads/main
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
