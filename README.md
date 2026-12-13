# Nubis Weather apps

The Flux configuration of the `nubis` tenant: the Nubis Weather services, their
cache and the clients that send them traffic. Each cluster runs the tenant in the
`nubis` namespace.

## Layout

```sh
components/nubis/
├── base          # everything the tenant runs
│   ├── chart.yaml        # OCIRepository of the microservice chart, signature verified
│   ├── nubis.yaml        # HelmRelease of the main app, exposed through the gateway
│   ├── nowcast.yaml      # HelmReleases of the backends
│   ├── forecast.yaml
│   ├── climate.yaml
│   ├── station.yaml
│   ├── satellite.yaml
│   ├── radar.yaml
│   ├── cache.yaml        # OCIRepository of the Valkey chart and HelmRelease of the cache
│   └── clients.yaml      # web-client and mobile-client load generators
├── dev           # follows the services' main branches
├── preview       # pinned chart and images
└── production    # pinned chart and images, at least two nubis replicas
```

Every service is a HelmRelease of the `microservice` chart from
`oci://ghcr.io/nubis-weather/charts/microservice`, named after the service, so
service `station` is reachable at `http://station:9898`. The base sets each
service's image repository, backends, cache and resources; it sets no image
tag, each environment supplies one.

Traffic flows through the cluster's Envoy Gateway: `nubis` attaches an
HTTPRoute for `/` to the `envoy` Gateway in `envoy-gateway-system`, and
`web-client` and `mobile-client` call `http://envoy.envoy-gateway-system/echo`.
`nubis` calls `nowcast`, `forecast` and `climate`; `nowcast` calls `station`,
`satellite` and `radar`; the other backends use the cache at
`redis://cache:6379`.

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

1. A ResourceSetInputProvider per service watches the `main` tag of
   `ghcr.io/nubis-weather/<service>` and checks its digest every minute.
2. The `images` ResourceSet writes a ConfigMap `<service>-image` with the
   `tag` and `digest` of each provider. The ConfigMaps carry the
   `reconcile.fluxcd.io/watch: Enabled` label, so a change upgrades the
   HelmRelease at once.
3. Each HelmRelease reads `image.tag` and `image.digest` from its ConfigMap
   through `valuesFrom` with `targetPath`.

A merge to a service's `main` reaches dev within about a minute, with no change
to this repository. A HelmRelease waits until its ConfigMap exists: on a new
cluster the services install once the providers have reported their first tag.

### preview and production

preview and production pin the chart to `1.0.0` and every image to a
`main-<commit sha>` tag and its digest, in `components/nubis/<env>/chart.yaml`
and `components/nubis/<env>/image-values.yaml`. To change what runs there,
open a pull request that edits these pins.

`nubis` scales with a HorizontalPodAutoscaler: from a minimum of two
replicas in production, with a PodDisruptionBudget, and from one in preview.

Find the tag and digest of the image currently on `main`:

```sh
crane digest ghcr.io/nubis-weather/<service>:main
crane ls ghcr.io/nubis-weather/<service> | grep '^main-'
```

## Artifact

On every push to `main`, the `Push artifact` workflow packages `components/nubis`
as the Flux OCI artifact `ghcr.io/nubis-weather/k8s-apps/nubis:latest`, if the
content changed, and signs its digest with cosign keyless. Every cluster pulls
`latest`, verifies its signature, and applies its overlay path, for example
`./dev` for the dev cluster.

Verify the signature:

```sh
cosign verify ghcr.io/nubis-weather/k8s-apps/nubis:latest \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity https://github.com/nubis-weather/k8s-apps/.github/workflows/push.yaml@refs/heads/main
```

Pull requests are checked by the `Validate` workflow: `manifests / validate`
builds every overlay and validates it against the Flux schemas, and
`actions / validate` lints the workflows.

## License

The services and their chart are derived from
[podinfo](https://github.com/stefanprodan/podinfo), licensed under Apache-2.0.
The cache runs [Valkey](https://github.com/valkey-io/valkey) from the
[valkey-helm](https://github.com/valkey-io/valkey-helm) chart, both licensed
under BSD-3-Clause.
This repository is licensed under the [Apache License 2.0](LICENSE).
