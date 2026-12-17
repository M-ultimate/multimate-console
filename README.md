<div align="center">

<img src=".github/assets/banner.svg" alt="M-Ultimate Eye of God — CONSOLE" width="100%">

<img alt="status planned_M4" src="https://img.shields.io/badge/status-planned_M4-00ff9c?style=for-the-badge&labelColor=0a0e14"> <img alt="licence AGPL--3.0" src="https://img.shields.io/badge/licence-AGPL--3.0-5fafff?style=for-the-badge&labelColor=0a0e14"> <img alt="lang TypeScript" src="https://img.shields.io/badge/lang-TypeScript-30363d?style=for-the-badge&labelColor=0a0e14&logo=typescript&logoColor=white"> <img alt="lang React" src="https://img.shields.io/badge/lang-React-30363d?style=for-the-badge&labelColor=0a0e14&logo=react&logoColor=white">

**`multimate-console`** · Web command center

</div>

---

```console
┌──(root㉿eog)-[~/multimate-console]
└─# npm run dev
[*] milestone M4: not started
[ ] console-core      inventory, agents, audit, users
[ ] console-topology  2D graph from /v1/topology
[ ] console-security  alerts, incidents, revocations
[ ] console-3d        v0.4
```

## ⟦ about ⟧

The web interface of M-Ultimate Eye of God, built only on the public REST API so it stays fully usable without an Enterprise subscription.

## ⟦ features ⟧

| | |
|---|---|
| **`API`** | Client generated from multimate-contracts OpenAPI |
| **`Modules`** | core, topology, security, 3D: each loadable on its own |
| **`Security`** | No secret ever stored in the browser |
| **`Topology`** | 2D first, 3D in v0.4 |

## ⟦ install ⟧

```bash
git clone https://github.com/M-ultimate/multimate-console
```

## ⟦ usage ⟧

**[+]** Status

```bash
Milestone M4. Follow multimate-docs/status.md
```

## ⟦ layout ⟧

```text
(empty until milestone M4)
```

> [!NOTE]
> Planned stack: TypeScript, React, Vite.

## ⟦ ecosystem ⟧

| repo | role | |
|---|---|---|
| 🟢 [`multimate-contracts`](https://github.com/M-ultimate/multimate-contracts) | Single source of truth for every interface |  |
| 🟢 [`multimate-core`](https://github.com/M-ultimate/multimate-core) | Control plane: PKI, mTLS, RBAC, hash-chained audit |  |
| 🟢 [`multimate-agent`](https://github.com/M-ultimate/multimate-agent) | Zero-shell Linux agent over mutual TLS |  |
| 🟢 [`multimate-collector`](https://github.com/M-ultimate/multimate-collector) | Agentless SNMPv3, Syslog and LLDP collection |  |
| 🟢 [`multimate-console`](https://github.com/M-ultimate/multimate-console) | Web command center |  ◀ you are here |
| 🟢 [`multimate-cli`](https://github.com/M-ultimate/multimate-cli) | Command line for operators |  |
| 🟢 [`multimate-plugin-sdk`](https://github.com/M-ultimate/multimate-plugin-sdk) | Build, sign and verify plugins |  |
| 🟢 [`multimate-plugins-community`](https://github.com/M-ultimate/multimate-plugins-community) | Community plugins and examples |  |
| 🟢 [`multimate-docs`](https://github.com/M-ultimate/multimate-docs) | Specification, decisions, diagrams |  |
| 🟢 [`multimate-deployment`](https://github.com/M-ultimate/multimate-deployment) | Install, lab and end-to-end test |  |

## ⟦ responsible use ⟧

> [!WARNING]
> M-Ultimate Eye of God is a **governance and administration platform for infrastructure you own or are explicitly authorised to manage**. Discovery only targets declared ranges, every action is authenticated, approved and recorded in a hash-chained audit log. Using it against systems without authorisation is illegal and outside the scope of this project.

## ⟦ contribute ⟧

```text
[1] read CONTRIBUTING.md        [2] make check must pass
[3] sign the CLA (bot asks)    [4] security issues → SECURITY.md, never public issues
```

<div align="center">

<sub><code>M-ULTIMATE // EYE OF GOD</code> · AGPL-3.0 · <a href="https://github.com/M-ultimate">github.com/M-ultimate</a></sub>

</div>
