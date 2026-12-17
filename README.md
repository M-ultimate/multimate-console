# multimate-console

Web console of **M-Ultimate Eye of God** — milestone M4 (not started).

Planned stack: TypeScript, React, Vite; API client generated from
`multimate-contracts/openapi/multimate.v1.yaml`; topology in 2D first (3D in v0.4).

Planned modules, each loadable on its own so Enterprise screens plug in without forking:

```
console-core       inventory, agents, audit, users and roles
console-topology   2D graph from /v1/topology
console-security   alerts, incidents, revocations
console-3d         v0.4
```

Rules: the console uses only the public REST API, never stores secrets in the browser, and stays
fully usable without an Enterprise subscription. Licence: AGPL-3.0-or-later.
