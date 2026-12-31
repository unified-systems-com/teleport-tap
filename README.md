# teleport-tap

Teleport infrastructure access as grid vocabulary: a cluster's HA deployment, certificate authorities, roles, identities, join paths, access governance and protected resources, with a reusable `/teleport` operator page.

## What this plugin owns

- **18 node types** (`teleport__*`) across five planes (`teleport.plane`): the cluster and its FedRAMP posture columns; auth servers, proxy servers and agents; certificate authorities; roles, join tokens, access lists and access requests; users, SSO connectors, Machine ID bots and trusted devices; SSH nodes, Kubernetes clusters, databases, applications and Windows desktops.
- **26 edge types**, including the grant paths (connector → role → resource, role → requestable role, token → joining identity). Every edge that reaches another platform (compute, storage, KMS keys, the IdP, fronted targets) leaves that end open, so the plugin depends on nothing.
- **`/teleport`** — a deployment graph (layout module `static/teleport/js/projections/teleport-deployment.js`) over seven board sections: posture, roles, identity, resources, requests, machines, trust. `?cluster=<cluster name>` picks the cluster by its name (for example `/teleport?cluster=teleport.staging`); with no `?cluster` every cluster is in scope, and one cluster on the grid is chosen automatically.
- A domain article for every type, edge and dimension under `tap_plugin/teleport/domain/`.

Nothing here names a deployment: a specific cluster's design nodes belong in the instance plugin that seeds it.

## Read first

`specs/spec-teleport-v0.md` — the requirements, the corpus (scope, rejected candidates, source register) and the prior-art survey.

## Requires

tap v0.10.0-rc.1 or later (`requires_tap = ">=0.10.0-rc.1"`) and identity_core v0.3.0 or later. tap 0.10 is a breaking release that boots fresh grids only. The schema is `0001_baseline`, generated against v0.6.4, plus `0002_history_subject_index` for tap 0.10; the pre-0.6 migration chain is gone, so an install from before the 0.6 reset is reloaded rather than migrated.

## Stand it up

From a TAP core checkout:

```bash
scripts/spawn-session.sh <label> cli --from 'git+https://github.com/unified-systems-com/teleport-tap@<rev>#ci' --dev-plugins teleport
```
