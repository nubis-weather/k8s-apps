# Nubis Weather apps

The Flux configuration of the Nubis Weather tenants: `nubis`, the services and
their cache, and `loadtest`, the clients that send them traffic.

How to work in this repository is in [AGENTS.md](AGENTS.md).

## License

The services and their chart are derived from
[podinfo](https://github.com/stefanprodan/podinfo), licensed under Apache-2.0.
The cache runs [Valkey](https://github.com/valkey-io/valkey) from the
[valkey-helm](https://github.com/valkey-io/valkey-helm) chart, both licensed
under BSD-3-Clause.
This repository is licensed under the [Apache License 2.0](LICENSE).

