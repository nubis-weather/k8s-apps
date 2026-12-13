# Nubis Weather apps

The Flux configuration of two tenants: `nubis`, the Nubis Weather services and
their cache, and `loadtest`, the clients that send them traffic. Each cluster
runs the tenants in the `nubis` and `loadtest` namespaces.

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
│   └── cache.yaml        # OCIRepository of the Valkey chart and HelmRelease of the cache
├── dev           # follows the services' main branches
├── preview       # pinned chart and images
└── production    # pinned chart and images, at least two nubis replicas
components/loadtest/
└── clients.yaml  # web-client and mobile-client load generators, the same in every cluster
```

Every service is a HelmRelease of the `microservice` chart from
`oci://ghcr.io/nubis-weather/charts/microservice`, named after the service, so
service `station` is reachable at `http://station:9898` and over gRPC at
`station:9999`. The base sets each service's image repository, gRPC service
name, backends, cache and resources; it sets no image tag, each environment
supplies one.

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

## Artifacts

On every push to `main`, the `Push artifact` workflow packages each component
as a Flux OCI artifact, if its content changed, and signs its digest with
cosign keyless:

| Component | Artifact | Applied from |
|---|---|---|
| `components/nubis` | `ghcr.io/nubis-weather/k8s-apps/nubis:latest` | the overlay of the cluster, for example `./dev` |
| `components/loadtest` | `ghcr.io/nubis-weather/k8s-apps/loadtest:latest` | `./`, once `nubis` is ready |

Every cluster pulls `latest` of both, verifies their signatures and applies
them.

Verify a signature:

```sh
cosign verify ghcr.io/nubis-weather/k8s-apps/<component>:latest \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity https://github.com/nubis-weather/k8s-apps/.github/workflows/push.yaml@refs/heads/main
```

Pull requests are checked by the `Validate` workflow: `manifests / validate`
builds every overlay and the `loadtest` component and validates them against
the Flux schemas, and `actions / validate` lints the workflows.

## License

The services and their chart are derived from
[podinfo](https://github.com/stefanprodan/podinfo), licensed under Apache-2.0.
The cache runs [Valkey](https://github.com/valkey-io/valkey) from the
[valkey-helm](https://github.com/valkey-io/valkey-helm) chart, both licensed
under BSD-3-Clause.
This repository is licensed under the [Apache License 2.0](LICENSE).
