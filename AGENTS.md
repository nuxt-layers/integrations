# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

`@nuxt-layers/integrations` owns connector registration and trust, scoped enablement, connections, mappings, provider operations, callbacks, synchronisation, evidence delivery and technical reconciliation. [CONTRACT.md](CONTRACT.md) is the public contract; the design record is entry *Integrations conceptual design* in [RESOURCES.md](RESOURCES.md). This repository is enough to start from; no earlier conversation is needed.

It never decides a business outcome, holds domain records, stores secret values, evaluates access or policy itself, or runs arbitrary code. Nothing is implemented yet: never describe the contract as working.

### Implementation responsibilities

- Build contract and failing tests first. Keep the facet types byte-compatible: consumers depend on them.
- Provide every entry point, the provider bindings and the substitutes in the contract, so that a host writes no adapter, store or relay.
- A change to public behaviour updates the contract, the declarations and the changelog together. A change to ownership or design is made in the architecture repository first.
- No releases or tags while the platform is in development; the package is `0.0.0`.

### Contract obligations and conventions

- Required ports fail closed. No provider fallback, default secret or in-memory production store.
- Never report success for an unevidenced outcome; a possible effect is `outcome-unknown` and is reconciled, not retried blindly.
- Persist intent and outbox before dispatch; provider calls stay outside database transactions.
- Caller and scope come from the server; every query is scoped before counting and paging.
- Results, events, logs and exports contain no secret, token, raw payload or cursor.
- No consumer or vendor is named in the core; reference connectors are replaceable adapters. Import no other artefact's private code.
- Never edit a released migration; add one.
- Add `STORAGE-REGISTER.md` with the first storage code. External links appear only in `RESOURCES.md`; `CHANGELOG.md` holds none. British English everywhere, including code.

### Verification

Run tests and builds only with authorisation. The toolchain is [toolchain.json](toolchain.json); there is no package manifest or test command yet, and the first implementation change adds them and records them here. Acceptance requires the contract's substitute cases and acceptance section.
