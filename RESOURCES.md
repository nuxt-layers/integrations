# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Integrations conceptual design | Ownership, operations, rules and acceptance | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/integrations/services-record.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0002 | Host-supplied pool and owned schema | [ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) |
| ADR-0006 | Data stores and their security | [ADR-0006-polyglot-persistence-and-data-store-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0006-polyglot-persistence-and-data-store-security.md) |
| ADR-0008 | Delivery and dependencies | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0012 | Composition and contract | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| Capability Standard | Declarations, contract and compatibility | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Nuxt Layer Standard | Repository layout and testing | [nuxt-layer-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/nuxt-layer-standard.md) |
| Engineering Standard | Quality and verification | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Security Standard | Security controls | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Privacy Standard | Personal data and storage register | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Identity and Access Standard | Callers, decisions and assurance | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |

## External specifications

Normative where the contract names them.

| Entry | Used for | Verified reference |
|---|---|---|
| RFC 9700 | OAuth security | [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) |
| RFC 7636 | PKCE | [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) |
| RFC 9457 | Problem Details | [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) |
| JSON Schema | Operation schemas, Draft 2020-12 | [specification](https://json-schema.org/draft/2020-12) |
| Trace Context | `traceparent` | [W3C](https://www.w3.org/TR/trace-context/) |
| WCAG 2.2 | Workspace accessibility | [W3C](https://www.w3.org/TR/WCAG22/) |
| OWASP ASVS | Verification baseline, version 5 | [OWASP](https://owasp.org/www-project-application-security-verification-standard/) |
| OWASP API Security | API risks | [OWASP](https://owasp.org/www-project-api-security/) |

## Shared repository resources

Normative for the shared part of each copied file.

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Related artefacts

Informative: the public contracts consulted. Each artefact's own current contract governs its interface.

| Entry | Used for | Verified reference |
|---|---|---|
| iam-integration contract | Caller and access decision ports | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) |
| clock contract | Trusted time | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| uuid-generator contract | Identifiers | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| error-normalisation contract | Errors | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| cryptographic contract | Digests, encryption and signatures | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| configuration contract | Settings | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| audit contract | Evidence custody | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| privacy contract | Disclosure, retention and the transfer consumer | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| legal-compliance contract | Legal constraints | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| policy contract | Policy decisions | [CONTRACT.md](https://github.com/nuxt-layers/policy/blob/master/CONTRACT.md) |
| workflow contract | Procedure evidence | [CONTRACT.md](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md) |
| scheduler contract | Schedules | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| message-queue contract | Event handoff | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| logging contract | Diagnostics | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| observability contract | Signals | [CONTRACT.md](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md) |
| reporting contract | Report source | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| search contract | Index projection | [CONTRACT.md](https://github.com/nuxt-layers/search/blob/master/CONTRACT.md) |
| caching contract | Cache | [CONTRACT.md](https://github.com/nuxt-layers/caching/blob/master/CONTRACT.md) |
| booking contract | Consumer | [CONTRACT.md](https://github.com/nuxt-layers/booking/blob/master/CONTRACT.md) |
| subscription contract | Consumer | [CONTRACT.md](https://github.com/nuxt-layers/subscription/blob/master/CONTRACT.md) |
| content-security contract | Consumer | [CONTRACT.md](https://github.com/nuxt-layers/content-security/blob/master/CONTRACT.md) |
| metadata contract | Consumer | [CONTRACT.md](https://github.com/nuxt-layers/metadata/blob/master/CONTRACT.md) |
| publisher contract | Consumer | [CONTRACT.md](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md) |
| inventory contract | Consumer | [CONTRACT.md](https://github.com/nuxt-layers/inventory/blob/master/CONTRACT.md) |
| accounting contract | Consumer | [CONTRACT.md](https://github.com/nuxt-layers/accounting/blob/master/CONTRACT.md) |
| reviews contract | Consumer | [CONTRACT.md](https://github.com/nuxt-layers/reviews/blob/master/CONTRACT.md) |
| location contract | Consumer | [CONTRACT.md](https://github.com/nuxt-layers/location/blob/master/CONTRACT.md) |
| asset contract | Consumer | [CONTRACT.md](https://github.com/nuxt-layers/asset/blob/master/CONTRACT.md) |
| billing contract | Consumer | [CONTRACT.md](https://github.com/nuxt-layers/billing/blob/master/CONTRACT.md) |
| localisation contract | Consumer | [CONTRACT.md](https://github.com/nuxt-layers/localisation/blob/master/CONTRACT.md) |
| payment-gateway contract | Consumer | [CONTRACT.md](https://github.com/nuxt-layers/payment-gateway/blob/master/CONTRACT.md) |
