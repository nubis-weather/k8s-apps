# Nubis Weather apps

The Flux configuration of two tenants: `nubis`, the Nubis Weather services and
their cache, and `loadtest`, the clients that send them traffic. Each cluster
runs the tenants in the `nubis` and `loadtest` namespaces.

Delivery is Git -> OCI -> Flux: a service merge or release publishes its
image, and the cluster picks it up through `versions.yaml` (see
[Environments](#environments)); a change to `apps/` reaches a cluster
through the `dev`, `staging` and `production` tags of the `k8s-apps`
artifact (see [Promotion](#promotion)).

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
│   ├── dev/              # versions.yaml: main; chart.yaml: the chart from k8s-charts main; cache.yaml: a Valkey version range
│   ├── staging/          # versions.yaml: the latest release; chart.yaml: the latest release in a major version; cache.yaml: a Valkey version
│   └── production/       # versions.yaml: a release per service; chart.yaml: a version; cache.yaml: a Valkey version; two nubis replicas
└── loadtest/
    ├── base/             # ResourceSets: the background clients, the runs; the run trigger
    ├── dev/              # image.yaml: a podinfo range; load.yaml: light background load, run limits
    ├── staging/          # image.yaml: a podinfo version; load.yaml: background load, the highest run limits
    └── production/       # image.yaml: a podinfo version; load.yaml: no background load, run limits
```

Each service is built from its own repository, with the same name:
[nubis](https://github.com/nubis-weather/nubis),
[nowcast](https://github.com/nubis-weather/nowcast),
[forecast](https://github.com/nubis-weather/forecast),
[climate](https://github.com/nubis-weather/climate),
[station](https://github.com/nubis-weather/station),
[satellite](https://github.com/nubis-weather/satellite) and
[radar](https://github.com/nubis-weather/radar). Its AGENTS.md says how it
is published and released.

Every service is a HelmRelease of the `microservice` chart, named after the
service: staging and production take the signed chart from
`oci://ghcr.io/nubis-weather/charts/microservice`, dev builds it from
k8s-charts `main` (see [Promotion](#promotion)). So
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
- `nubis` attaches a GRPCRoute for `echo.v1.EchoService` to the Gateway's
  `grpc` listener on port 9999, which `mobile-client` calls at
  `envoy.envoy-gateway-system:9999` (`echo.v1.EchoService/Echo`).

Over HTTP and over gRPC alike, `nubis` calls `nowcast`, `forecast` and
`climate`, and `nowcast` calls `station`, `satellite` and `radar`; the other
backends use the cache at `redis://cache:6379`.

The `loadtest` tenant sends traffic to the Gateway: see [Load test](#load-test).

The cache is a single [Valkey](https://valkey.io) instance, installed by the
`cache` HelmRelease from the Valkey project's chart
`oci://ghcr.io/valkey-io/valkey-helm/valkey`, with the image the chart ships. It keeps
at most 64 MB, evicts the least recently used keys, persists nothing and
requires no auth: a restart empties it. The chart is not signed, so Flux pulls
it without verifying a signature.

Each environment sets the chart version in its `cache.yaml`. dev follows a
range within the chart's current major version, so it runs each new upstream
release first; staging and production each pin a version. A new release moves
one environment at a time: once the `cache` HelmRelease is Ready in dev, a pull
request sets it in `apps/nubis/staging/cache.yaml` and the change is promoted to
staging; once it is Ready in staging, a pull request sets it in
`apps/nubis/production/cache.yaml` and the change is promoted to production.

## Load test

The `loadtest` tenant sends traffic through the Envoy Gateway, as users
outside the cluster would. It attaches no routes and runs `podcli` from the
upstream podinfo image, in two ways:

- **Background load**, always on in dev and staging: `web-client` calls the
  HTTP listener and `mobile-client` the gRPC listener, each at the rate the
  environment sets. production runs none.
- **Runs on demand**, in every environment: one Job per protocol,
  `loadtest-<run>-web` (HTTP) and `loadtest-<run>-mobile` (gRPC), each with a
  requested number of pods that send a requested rate for a requested time,
  then stop.

Everything is generated by ResourceSets from three ResourceSetInputProviders:

| Provider | Kind | Set by | Holds |
|---|---|---|---|
| `podinfo` | OCIArtifactTag | `<env>/image.yaml` | the tag and digest of the podinfo image: a semver range in dev, an exact version in staging and production |
| `load` | Static | `<env>/load.yaml` | `webRate` and `mobileRate` of the background clients, `0` for none; `maxRunClients`, `maxRunRate` and `maxRunSeconds`, the most a run may ask for |
| `loadtest-run` | Static | the cluster | the run to start: `run`, `protocols`, `clients`, `rate` and `seconds` |

The `podinfo` provider resolves the version to a digest in the cluster, and
every client runs `podinfo:<tag>@<digest>`.

### Start a run

Flux creates `loadtest-run` with `run: none` and then leaves it to the
cluster, so a patch to it is not reverted. A new `run` name, 1 to 40
lowercase letters, digits and dashes, with `rate` and `seconds` set, starts a
run:

```sh
kubectl -n loadtest patch resourcesetinputprovider loadtest-run --type merge \
  -p '{"spec":{"defaultValues":{"run":"20261214-1532","protocols":"web,mobile","clients":"2","rate":"50","seconds":"300"}}}'
```

| Field | Meaning | Default |
|---|---|---|
| `run` | the run's name; a new name starts a new run, `none` runs nothing | `none` |
| `protocols` | `web`, `mobile` or `web,mobile` | `web,mobile` |
| `clients` | pods per protocol, capped at `maxRunClients` | `1` |
| `rate` | requests per second per pod, at least 1, capped at `maxRunRate` | required |
| `seconds` | how long the run lasts, at least 1, capped at `maxRunSeconds` | required |

An invalid name, or a run without `rate` or `seconds`, creates no Job: the
`runs` ResourceSet fails and its Ready condition gives the reason.

The `runs` ResourceSet creates `loadtest-20261214-1532-web` and
`loadtest-20261214-1532-mobile`, labelled
`loadtest.nubis.weather/run=20261214-1532`. Each Job ends when its time is
up, and is stopped if it runs a minute over. Each pod logs its stats every ten seconds and a total when it
stops: requests sent, response codes, errors and latency percentiles.

```sh
kubectl -n loadtest get jobs -l loadtest.nubis.weather/run=20261214-1532
kubectl -n loadtest logs job/loadtest-20261214-1532-web
```

A new podinfo image or new limits during a run replace its Jobs, which start
again. The limits are in Git: raising them in production is a pull request,
then a promotion to production.

### Clean up a run

The Jobs of a finished run stay, so their logs can still be read. Set `run`
back to `none` once the results are read: the `runs` ResourceSet deletes the
Jobs and their pods.

```sh
kubectl -n loadtest patch resourcesetinputprovider loadtest-run --type merge \
  -p '{"spec":{"defaultValues":{"run":"none"}}}'
```

A new `run` name also replaces the Jobs of the previous run. Do not delete the
Jobs directly: the ResourceSet recreates them, and the run starts again.

### Run through the Flux MCP server

A run takes three steps with the Flux MCP server. Starting and cleaning up
patch `loadtest-run` with `patch_kubernetes_resource` and `overwrite: true`,
because Flux created the provider:

1. Patch a new `run` name, with `protocols`, `clients`, `rate` and `seconds`.
2. Wait for the Jobs labelled `loadtest.nubis.weather/run=<run>` to finish, and
   read each pod's `total stats` line with `get_kubernetes_logs`.
3. Patch `run: none` to delete the Jobs.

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
| dev | `channel: main` | k8s-charts `main` | what each service publishes from `main`, a minute after its image is published |
| staging | a semver range | the latest release in the chart's major version | the latest release of each service, a minute after its `Release` workflow publishes it |
| production | a version per service | the version in `apps/nubis/production/chart.yaml` | the releases named in `versions.yaml` |

Naming a service in staging's `versions.yaml` holds it at that release while
the others follow the channel. production also runs `nubis` from a minimum of
two replicas, with a PodDisruptionBudget; dev and staging from one.

Find what a cluster runs, and the releases of a service:

```sh
kubectl -n nubis get configmap <service>-image -o jsonpath='{.data}'
git ls-remote --tags https://github.com/nubis-weather/<service> 'v*'
```

## Promotion

Every cluster follows its own tag of the `ghcr.io/nubis-weather/k8s-apps`
artifact: dev follows `dev`, staging `staging` and production `production`.

The same signed digest moves through the environments. The digests of
staging and production are pinned in `promotions/staging.yaml` and
`promotions/production.yaml`, one line each:

```yaml
artifact: ghcr.io/nubis-weather/k8s-apps@sha256:<digest>
```

| Tag | Moved, and its digest signed, by | When |
|---|---|---|
| `dev` | `push-dev.yaml` | a merge to `main` changes `apps/` |
| `staging` | `promote-staging.yaml` | a pull request that changes the staging pin merges |
| `production` | `promote-production.yaml` | a pull request that changes the production pin merges |

Each cluster accepts only a digest signed by the workflow of its tag, on
`main`.

The workflows keep at most one promotion request open per environment, a pull
request titled `Promote <short digest> to <environment>`. The staging request
proposes the digest of `dev`, the production request the digest of `staging`.
A change that merges while a request is open joins it: the request moves to
the new digest and loses its approval. Do not push to its branch,
`promote-<environment>`, and open no promotion yourself, except to roll back
or to promote a digest again.

- **Report:** once its cluster has rolled out the digest, the agent of the
  cluster comments on the request: the digest the cluster runs, what it
  verified and what it did not. It reports again when the request moves to
  another digest. The agent of `nubis-dev` reports on the staging request,
  the agent of `nubis-staging` on the production request, and the agent of
  `nubis-prod` on the merged production request. A person judges the report on
  an open request and approves it.
- **Roll back** staging or production with a pull request from your own
  branch, titled `Roll back <environment> to <short digest>`, that sets the
  pin to the digest the environment ran before and changes nothing else. Find
  that digest with `git log -p promotions/<environment>.yaml`. dev is not
  rolled back: fix or revert the change on `main`. The digest rolled back
  from is not proposed again; to promote it after all, open the pull request
  by hand.
- **Repair:** when a run failed or never started, start the workflow by hand
  on `main`, for example
  `gh workflow run promote-staging.yaml --repo nubis-weather/k8s-apps`. It
  changes nothing when nothing is outstanding.

What a change goes through:

| Change | How |
|---|---|
| A service release | Staging runs it once the service's `Release` workflow publishes it. A pull request sets its version in `apps/nubis/production/versions.yaml`; the promotions then carry it to production. |
| A chart change | Dev runs it once it is on k8s-charts `main`, as the chart version `<Chart.yaml version>+<commit>`; staging runs it once k8s-charts tags a release. A pull request sets the version in `apps/nubis/production/chart.yaml`; the promotions then carry it to production. |
| Anything else in `apps/` | A pull request to `main` reaches dev, then staging and production as their requests merge. |

A promotion takes everything merged up to its commit: to hold a change back,
revert it on `main` first.

Each cluster splits the artifact it pulls with an ArtifactGenerator in each
tenant's namespace, which keeps the tenant's `base` and its own environment's
overlay. A change that does not touch what a tenant keeps leaves its artifact
as it was, so nothing in that tenant reconciles.

Show what each environment runs:

```sh
flux list artifacts oci://ghcr.io/nubis-weather/k8s-apps
```

Read the promotions of a digest. Each signature names the environment, the
pull request, who approved it and the digest it replaced. A digest promoted
twice to an environment has two: the current one is the pull request that
last changed the pin. For production, use the tag `production` and
`promote-production.yaml`:

```sh
cosign verify ghcr.io/nubis-weather/k8s-apps:staging \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity https://github.com/nubis-weather/k8s-apps/.github/workflows/promote-staging.yaml@refs/heads/main \
  | jq '.[].optional'
```


Pull requests are checked by the `Validate` workflow: `lint / validate`
builds every overlay and the `loadtest` tenant, validates them against the
Flux schemas and lints the workflows, and `promotion / validate` checks a
changed pin and its signature and comments what the promotion changes.
