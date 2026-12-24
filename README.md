# @nuxt-layers/integrations

Connects an application to external systems through approved, replaceable connectors: connector registry and trust, scoped connections, provider operations, callbacks, synchronisation, evidence delivery and technical reconciliation. It never decides a business outcome.

This repository contains the public contract and declarations only, without implementation or release.

## Integration

A host will extend the layer and compose it in one server call with a PostgreSQL pool, a caller resolver, an access decision and its providers. [CONTRACT.md](CONTRACT.md) gives the call, the ports, the dependencies and the substitute behaviour that consumers can build against now.

## Documents

[Contract](CONTRACT.md), [agent instructions](AGENTS.md), [contributing](CONTRIBUTING.md), [changelog](CHANGELOG.md), [plan](PLAN.md) and [resources](RESOURCES.md). Declarations: [capability](capability.json), [infrastructure](infrastructure-requirements.json) and [toolchain](toolchain.json).
