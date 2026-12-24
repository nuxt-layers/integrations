# Integrations public contract

| Status | Value |
|---|---|
| Version | 1.0.0-target (compatibility version 1) |
| Contract | Target contract for `@nuxt-layers/integrations`, capability `IntegrationsService` |
| Implementation, release, verification | None. Nothing here can yet be installed, relied on in production or claimed as verified |

**Summary.** Integrations connects an application to external systems through approved, replaceable connectors. It owns connector registration, scoped enablement, remote connections, technical mappings, provider operations, callbacks, synchronisation, evidence delivery and technical reconciliation. It never decides a business outcome.

This document is sufficient to install, compose, consume, implement or substitute Integrations. The approved conceptual design (entry *Integrations conceptual design* in [RESOURCES.md](RESOURCES.md)) governs intended behaviour; where this contract and the design disagree, correct one of them before implementing.

## Purpose, ownership and boundaries

| Integrations owns | Owned elsewhere; never done here |
|---|---|
| Connector registry, discovery, compatibility and trust state | Provisioning, deployment, networking and secret custody (host and infrastructure) |
| Enablement, connections, grant references, mappings and external identifiers | Principals, sessions, assurance and access decisions (IAM) |
| Attempts, authenticated external evidence, sync checkpoints and reconciliation items | Domain records, admissibility, business outcomes and the choice of authoritative writer (domain owner) |
| Its own durable work, events, evidence definitions and lifecycle | Setting values (Configuration), policy (Policy), procedures (Workflow), legal and privacy constraints (their owners), audit custody (Audit) |

Rules that hold for every operation:

- A connector is a trusted server-side adapter, not a business authority and not an arbitrary code or command execution service.
- A provider acknowledgement, HTTP success or callback is never proof of a business outcome. `verified` and `remote-confirmed` state only the evidenced technical or remote outcome.
- No provider fallback, account change or authority change happens automatically.
- No vendor SDK type, secret, token, raw provider body or private store crosses the public boundary.
- With no provider configured, registry, management and status functions work and provider operations answer `unavailable`.

## Install

Intended package and entry points. None is published yet.

| Entry point | Content | Framework |
|---|---|---|
| `@nuxt-layers/integrations` | Nuxt layer: HTTP routes, `useIntegrations()` and the optional workspace | Nuxt 4 |
| `@nuxt-layers/integrations/core` | `composeIntegrations` and the server service | None |
| `@nuxt-layers/integrations/contracts` | All public types, the facet namespaces and JSON Schemas (`integrationsSchemas`, Draft 2020-12) | None; browser safe |
| `@nuxt-layers/integrations/contracts/booking` | The Booking-facing names `BookingIntegrationsFacet` and its supporting types | None |
| `@nuxt-layers/integrations/client` | `createIntegrationsClient`, the typed HTTP client | None; browser safe |
| `@nuxt-layers/integrations/adapter` | The connector adapter protocol and `serveAdapter` for separately deployed connectors | None |
| `@nuxt-layers/integrations/bindings` | Reusable bindings from published provider services to the ports in *Host passes* | None |
| `@nuxt-layers/integrations/testing` | `createTestIntegrations` and `createTestAdapter`; refused outside test configuration | None |

```json
{ "dependencies": { "@nuxt-layers/integrations": "github:nuxt-layers/integrations" } }
```

Consumers follow `master` under ADR-0008; there are no releases or tags while the platform is in development.

A Nuxt host adds `extends: ['@nuxt-layers/integrations']` and composes once, server side:

```ts
// server/plugins/integrations.ts (target example; `host.*` are services the host already owns)
import { composeIntegrations } from '@nuxt-layers/integrations/core'
import { bindProviders } from '@nuxt-layers/integrations/bindings'

export default defineNitroPlugin((nitro) => {
  const runtime = composeIntegrations({
    installationId: host.installationId,
    pool: host.pool('integrations'),
    migrationPool: host.migrationPool('integrations'),
    ...bindProviders(host.providers),
    timeAssurance: host.timeAssurance,
    cryptography: host.cryptography('integrations'),
    vault: host.vault('integrations'),
    network: host.egress('integrations'),
    contributions: host.contributions.integrations,
    http: true,
    presentation: false,
  })
  host.register(nitro, runtime)
})
```

`host.register` stands for the host's existing composition tooling: it mounts `runtime`, runs `runtime.tasks` on the one scheduler and calls `runtime.shutdown()` on close. A framework-independent consumer calls `composeIntegrations` from `./core` with the same inputs and needs no Nitro plugin. The whole capability-specific integration MUST fit the 50-line ceiling.

### Dependencies

Integrations imports no other artefact's private code or store. UUID Generator, Error Normalisation and Cryptographic are direct package dependencies on their public exports; every other provider is reached through a port. A required provider that is missing, incompatible or unhealthy refuses the affected operation; nothing is silently substituted.

| Provider and contract | Required | Used for | When unavailable |
|---|---|---|---|
| PostgreSQL 18 (host `pool`) | Yes | Owned schema `integrations`, outbox, work, deduplication | Refuse; report not ready |
| IAM Integration `caller-resolution`, `access-decision-port` (compatibility 1) | Yes | Trusted caller, scope, assurance and decision | Deny |
| Clock `^1`, with time assurance from the host | Yes | Deadlines, grants, leases, retention | Untrusted time blocks freshness-dependent dispatch, expiry extension and activation (`clock-untrusted`) |
| UUID Generator `^1`, Error Normalisation `^1`, Cryptographic `^1` | Yes | Identifiers, safe errors, digests, signatures, protected cursors | Refuse dependent work; static generic error if normalisation fails |
| Configuration `^2` | Yes | Setting declaration, effective values, changes | Refuse affected feature |
| Audit `^1` | Yes | Accountable evidence | `audit-unavailable`; see [Accountability](#accountability-and-diagnostics) |
| Privacy `^1`, Legal Compliance `^1` | Live external processing | Disclosure and retention constraints; legal qualification | Refuse affected transfer |
| Policy `^1`, Workflow `^1` | Where a policy or procedure governs | Decision and completed-procedure evidence | `procedure-required` or `dependency-unavailable` |
| Scheduler `^1` | Unattended mode | Recurrence and dispatch | Manual mode; due state stays visible |
| Message Queue `^1` | Distributed delivery mode | Event and evidence handoff | Outbox retains; no delivery claim |
| Logging `^1`, Observability `^1` | No | Redacted diagnostics and signals | Degraded sink reported; work continues |
| Reporting `^1`, Search `^1`, Caching `^1` | No | Report source, descriptor index, bounded projections | Native queries remain; no stale access grant |
| Secret custody, restricted egress, HTTPS ingress | Connected mode | Grants, provider calls, callbacks and grant return | `dependency-unavailable` for connected operations |
| Isolated adapter runtime | Separately deployed connectors | Sandboxed adapter processes | Those connectors stay `validated` and unusable |

Bindings are chosen so that no required provider call routes back through the same Integrations invocation. A selected external audit sink, identity federation or notification channel that itself uses Integrations MUST NOT be Integrations' own prerequisite.

## Settings

Declared to Configuration as `integrationsDeclarations.settings`. Keys are the lower-case hyphenated form, which Configuration requires, of the design's setting names. Installation values are ceilings; tenant, organisation and personal scopes may only narrow them. The effective revision is read per operation and recorded on the attempt. A restrictive change fences new work immediately. An invalid value refuses the affected feature.

| Key | Type and default | Scope and bounds | Effect |
|---|---|---|---|
| `integrations.enabled` | boolean, `true` | Installation | `false` fences dispatch; reconciliation continues |
| `integrations.allowed-regions`, `.allowed-data-classes`, `.allowed-egress` | string sets, empty | Installation maximum; scopes narrow | Must be set and approved before live use |
| `integrations.allowed-environments` | set, `['sandbox']` | Installation | `live` needs explicit operator approval |
| `integrations.provider-selection` | connector version and connection references, absent | Tenant, organisation or personal purpose | Selects the provider; applied in stages |
| `integrations.max-pending` | integer, 10000 installation, 1000 tenant | 1 to those ceilings | Refuse `capacity-exceeded` |
| `integrations.max-concurrent` | integer, 20 installation, 5 tenant, 2 connection | 1 to those ceilings | Fair queueing |
| `integrations.max-payload-bytes` | integer, 1048576 | 1 to 1048576 | Refuse `payload-too-large` |
| `integrations.batch-size` | integer, 100 | 1–100 | Sync page size |
| `integrations.timeout-seconds` | integer, 15 | 1–60 | Per provider call |
| `integrations.deadline-seconds` | integer, 900 | 1–86400; up to 2592000 where the approved operation schema declares it | Operation deadline |
| `integrations.retry-attempts` | integer, 8 | 0–8 | Proven-safe retries only |
| `integrations.health-interval-seconds` | integer, 300 | 60–900 | Stale after 900 seconds |
| `integrations.discovery-interval-seconds` | integer, 86400 | 3600–86400 | Registry discovery |
| `integrations.reconciliation-interval-seconds` | integer, 60 | 30–300 | Reconciliation scan |
| `integrations.payload-retention-days` | integer, 7 | 0–7, longer only under qualified legal need | Raw valid evidence and payloads |
| `integrations.metadata-retention-days` | integer, 90 | 1–90, never below the provider replay window | Attempt and deduplication metadata |
| `integrations.history-retention-days` | integer, 365 | 1–365 | Registry, approval and connection history after retirement |
| `integrations.high-risk-recency-seconds` | integer, 300 | 1–300 | Fresh assurance for high-risk actions |
| `integrations.projection-ttl-seconds` | integer, 60 | 0–60 | Descriptor and status cache |
| `integrations.cost-limit` | decimal and currency, absent | Scope, provider and period | Required where policy requires a cap; unknown cost never satisfies it |
| `integrations.secret-binding`, `.trust-binding` | opaque host reference, absent | Mandatory for the respective authentication or trust mode | Never a secret value |

Composition options `http` and `presentation` (both default `false`) are deployment choices, not settings.

## Host passes

```ts
import type { Scope, Ref, Instant, Context } from '@nuxt-layers/integrations/contracts'

export interface Caller {
  installationId: string
  scope: Scope                        // established by the server, never by the request body
  subjectId: string | null            // null is anonymous
  kind: 'person' | 'workload'
  serviceIdentity?: string            // required for a workload
  groupIds?: readonly string[]
  assurance: { level: 'none' | 'aal1' | 'aal2' | 'aal3'; phishingResistant: boolean; authenticatedAt?: Instant }
}
export interface AccessResource { type: string; id?: string; scope: Scope; attributes?: Readonly<Record<string, string | number | boolean>> }
export interface AccessDecision {
  allowed: boolean; reason: string
  requirement?: { phishingResistant: boolean; maxAuthenticationAgeSeconds: number; approval?: boolean }
  decisionRef?: Ref; validUntil?: Instant
}

export interface IntegrationsOptions<E = unknown> {
  installationId: string
  pool: PgPool                        // runtime role, no definition rights
  migrationPool: PgPool               // owner role, used only for migrations
  resolveCaller(event: E): Promise<Caller | null>
  decide(caller: Caller, action: IntegrationsAction | string, resource: AccessResource): Promise<AccessDecision>
  clock: ClockPort                    // Clock 1
  timeAssurance(): Promise<TimeAssurance>   // host time infrastructure; Clock reports none
  cryptography: CryptographyBinding
  configuration: ConfigurationPort
  audit: AuditPort
  vault?: VaultPort                   // connected mode
  network?: NetworkPort               // connected mode
  privacy?: PrivacyPort               // live processing
  legalCompliance?: LegalPort
  policy?: PolicyPort
  workflow?: ProcedurePort
  scheduler?: SchedulePort
  messageQueue?: HandoffPort
  logging?: DiagnosticPort
  observability?: SignalPort
  cache?: CachePort
  contributions?: Contributions       // trusted, declarative, composition only
  adapterTrust?: AdapterTrustBinding  // workload identity for separately deployed connectors
  http?: boolean
  presentation?: boolean | { routeBase?: string }
}

export interface Contributions {
  operations?: readonly OperationDefinition[]       // published by the domain owner
  destinations?: readonly DestinationRegistration[] // evidence intake of the domain owner
  adapters?: readonly StaticAdapterRegistration[]
  protectedReads?: readonly ProtectedReadRegistration[] // byte sources for protected transfer
}
export interface DestinationRegistration {
  operation: string; schemaVersion: string; serviceIdentity: string
  destination: EvidenceDeliveryV1.Destination
}
export interface ProtectedReadRegistration { owner: string; read: ContentSecurityDetectorV1.ProtectedRead }
export interface StaticAdapterRegistration { manifest: ConnectorManifest; adapter: Adapter }
```

`PgPool` is the `pg` pool type. The remaining ports are owned by this contract. Every port call honours the deadline and cancellation signal. A throw, timeout or malformed answer is a refusal or an unknown effect, never permission or success.

```ts
export interface PortCall { deadline: Instant; signal: AbortSignal; correlationId: string }
export interface ClockPort { now(): Instant }
export interface TimeAssurance { status: 'qualified' | 'degraded' | 'unknown'; validUntil: Instant }
export interface ConfigurationPort {          // declarations are registered with Configuration at its own composition
  effective(scope: Scope, keys: readonly string[], call: PortCall): Promise<QueryResult<{ values: Readonly<Record<string, unknown>>; revision: string }>>
  requestChange(c: Context, input: { values: Readonly<Record<string, unknown>>; expectedRevision: string; operationKey: string }, call: PortCall): Promise<CommandResult<{ receipt: Ref }>>
}
export interface AuditPort { submit(evidence: AccountableEvidence, call: PortCall): Promise<{ status: 'received'; receipt: Ref } | { status: 'pending' | 'refused' | 'unknown' | 'unavailable' }> }
export interface VaultPort {
  store(purpose: string, material: Uint8Array, scope: Scope, call: PortCall): Promise<{ handle: string; version: string }>
  use<T>(handle: string, purpose: string, work: (material: Uint8Array) => Promise<T>, call: PortCall): Promise<T>
  revoke(handle: string, call: PortCall): Promise<'confirmed' | 'unknown'>
}
export interface NetworkPort {
  // Enforces HTTPS, allowed origins, resolved-address checks on every connection and redirect,
  // and blocks loopback, link-local, private and metadata addresses.
  request(input: { url: string; method: string; headers: Readonly<Record<string, string>>; body?: Uint8Array | AsyncIterable<Uint8Array>; allowedOrigins: readonly string[]; maxResponseBytes: number }, call: PortCall):
    Promise<{ status: number; headers: Readonly<Record<string, string>>; body: Uint8Array }>
}
export interface PrivacyPort {
  disclosure(input: { scope: Scope; activity: Ref; purpose: string; operation: string; categories: readonly string[]; recipient: Ref; at: Instant }, call: PortCall):
    Promise<QueryResult<{ effect: 'allow' | 'deny'; evidence: Ref }>>
}
export interface LegalPort {
  constraints(input: { scope: Scope; subject: Ref; action: Code; resource?: Ref; at: Instant }, call: PortCall):
    Promise<QueryResult<{ effect: 'allow' | 'deny'; holds: readonly Ref[]; evidence: Ref }>>
}
export interface PolicyPort {
  evaluate(input: { scope: Scope; definitionId: Code; facts: OperationRiskFacts; operation: Ref; operationKey: string; proposalDigest: string }, call: PortCall):
    Promise<QueryResult<{ outcome: 'permit' | 'refuse' | 'procedure-required'; policyRevision: string; requirements: readonly Ref[] }>>
}
export interface ProcedurePort {
  verify(input: { scope: Scope; evidence: ProcedureEvidence }, call: PortCall): Promise<QueryResult<{ outcome: 'approved' | 'rejected' | 'pending'; validUntil?: Instant }>>
}
export interface ProcedureEvidence { case: Ref; expected: CaseBinding }     // CaseBinding is Workflow's published type
export interface OperationRiskFacts { dataClasses: readonly string[]; external: boolean; reversible: boolean; region: string; cost?: { amount: string; currency: string }; scopeKind: Scope['kind'] }
export interface SchedulePort { register(tasks: readonly IntegrationsTask[], call: PortCall): Promise<void> }
export interface HandoffPort {
  handoff(event: IntegrationsEvent, source: OutboxSource, call: PortCall): Promise<{ status: 'accepted' | 'refused' | 'unknown'; receipt?: Ref }>
}
export interface OutboxSource { verifyCommitted(eventId: Id): Promise<boolean>; checkpoint(eventId: Id, receipt: Ref): Promise<'confirmed' | 'unknown'> }
export interface DiagnosticPort { emit(record: Diagnostic): void }
export interface SignalPort { record(name: string, value: number, labels: Readonly<Record<string, string>>): void }
export interface CachePort { read(scope: Scope, key: string): Promise<unknown>; write(scope: Scope, key: string, value: unknown, ttlSeconds: number): Promise<void>; invalidate(scope: Scope): Promise<void> }
export interface AccountableEvidence { code: string; eventId: string; actor: Ref; scope: Scope; resource: Ref; occurredAt: Instant; policyRevision?: string; phase: 'intent' | 'result'; outcome: string; correlationId: string }
export interface Diagnostic { code: string; severity: 'info' | 'warning' | 'error' | 'critical'; at: Instant; correlationId?: string; operation?: string; connectorVersionId?: string; outcome: string; latencyMs?: number; retryCount?: number }
```

`CryptographyBinding` supplies what Cryptographic 1 requires from a caller: `{ policy, authority, provider, ownership, profiles: { digest, encryption, signature? } }`, using Cryptographic's published `Policy`, `Authority`, `KeyProvider`, ownership and profile types; Integrations builds each request context. `AdapterTrustBinding` is `{ identity: string; mutualTls: { certificateHandle: string; trustedIssuers: readonly string[] } }`.

### Provider bindings

```ts
export function bindProviders(providers: {
  iam: SharedIAM<unknown>                                  // IAM Integration
  workload(scope: Scope, purpose: Code, correlationId: Id): unknown   // trusted server context for provider calls
  clock: { now(): Instant }
  configuration: { resolveQualifiedScopeSnapshot: typeof resolveQualifiedScopeSnapshot; getConfigurationChanges: typeof getConfigurationChanges }
  audit: Audit<unknown>
  privacy?: PrivacyService<unknown>; legalCompliance?: LegalCompliance<unknown>
  policy?: PolicyService<unknown>; workflow?: WorkflowService<unknown>; scheduler?: SchedulerService
  messageQueue?: MqService<unknown>
  logging?: { service: LoggingService; retention: PolicyReference; disclosure: PolicyReference; preservation: PolicyReference }
  observability?: Recorder; cache?: CachingService
}): Pick<IntegrationsOptions, 'resolveCaller' | 'decide' | 'clock' | 'configuration' | 'audit' | 'privacy' | 'legalCompliance'
  | 'policy' | 'workflow' | 'scheduler' | 'messageQueue' | 'logging' | 'observability' | 'cache'>
export const integrationsDeclarations: {
  settings: readonly ConfigurationSettingDeclaration[]     // Configuration composition `catalogue`
  permissions: readonly PermissionDefinition[]             // Authorisation registration
  audit: readonly AuditEventDefinition[]
  policies: readonly Definition[]                          // Policy registration
  diagnostics: readonly DiagnosticDefinition[]
  instruments: readonly InstrumentDefinition[]
  cacheNamespaces: readonly NamespaceDeclaration[]
}
export function integrationsReportSource(runtime: IntegrationsRuntime): ReportSource                 // Reporting
export function integrationsSearchSource(runtime: IntegrationsRuntime): SearchSourceProvider         // Search
```

Each provider type above is the provider's own published type. Integrations owns every mapping; a host writes no adapter. The host passes `integrationsDeclarations` to each provider when composing it, composes providers, then Integrations, then gives the search and report sources to their consumers.

| Port | Published provider operation | Mapping |
|---|---|---|
| `resolveCaller`, `decide` | IAM Integration `resolveCaller`, `decide` | `service` becomes `workload`; a guest is refused; a missing level is `none`; actions use the canonical names in *Permissions* |
| `clock` | Clock `now` | Time assurance comes from the host, not from Clock |
| `configuration` | Configuration qualified scope snapshot; `getConfigurationChanges().request` | Installation is `platform`; organisation and personal owners are `group`. A change is a governed request and normally answers `pending` |
| `audit` | Audit `submit` | `accepted` is `received`; `rejected` is `refused`; `uncertain` is `unknown`. Actor and scope come from Audit's producer resolution of the workload |
| `privacy` | Privacy `resolveDisclosure` | `allow` only when `allowed` and every category is allowed; `restricted`, `consent-required` and `denied` are `deny`; `unknown` stays unknown |
| `privacyCustodian` (inbound) | Privacy retention instructions and holds | Privacy instructs; Integrations returns receipts |
| `legalCompliance` | Legal Compliance `getQualifiedConstraints` | `permitted` and `not-applicable` are `allow`; `restricted` is `deny`; `unknown` stays unknown |
| `policy` | Policy `evaluatePolicy` | Integrations registers its definitions; a non-`resolved` status refuses; required procedures answer `procedure-required` |
| `workflow` | Workflow `getOutcome` | `approved` only for a current outcome whose binding equals `expected` |
| `scheduler` | Scheduler `registerContribution` | Each task becomes a source task under the workload context |
| `messageQueue` | Message Queue `handoff` | The claim references the event's resource; `accepted` and `duplicate` are `accepted` |
| `logging` | Logging `submit` | Host supplies the three policy references |
| `observability` | Observability recorder for source `integrations` | Registered instruments only |
| `cache` | Caching namespace `lookup`, `store`, `invalidate` | Scope-partitioned; a failure is a miss |

A provider whose published interface cannot satisfy its row is not eligible for that mode, and the affected operations refuse. One limit is known: IAM Integration's shared resource shape requires a tenant and an owning group, so installation-scoped actions (source management, connector trust, settings) need an installation-capable decision from IAM Integration and are denied until it offers one.

### Composed runtime

```ts
export interface IntegrationsRuntime {
  service: IntegrationsService
  facets: {
    booking: BookingIntegrationsFacet
    privacy: PrivacyBinding.PrivacyTransferPort
    subscription: SubscriptionIntegrationsFacetV1.Service
    contentSecurity: ContentSecurityDetectorV1.Service
    evidence: EvidenceDeliveryV1.Service
  }
  tasks: readonly IntegrationsTask[]
  relay(limit?: number): Promise<{ delivered: number; pending: number }>
  ingress: {
    callback(input: { binding: string; headers: Readonly<Record<string, string>>; body: Uint8Array }): Promise<{ status: 'accepted' | 'duplicate' | 'refused' | 'unavailable' }>
    grantReturn(input: { binding: string; query: Readonly<Record<string, string>> }): Promise<{ redirectTo: string }>
  }
  privacyCustodian: {
    inventory(c: Context, input: { subject?: Ref }): Promise<QueryResult<readonly { category: string; count: number; retention: string }[]>>
    restrict(c: Context, input: { instruction: Ref; subject?: Ref }, cmd: Command): Promise<CommandResult<{ receipt: Ref }>>
    retain(c: Context, input: { instruction: Ref; hold: boolean; until?: Instant }, cmd: Command): Promise<CommandResult<{ receipt: Ref }>>
  }
  reportSource: ReportSourceReader
  descriptorSource: DescriptorSourceReader
  ready(): Promise<{ state: 'ready' | 'degraded' | 'unavailable'; features: Readonly<Record<string, 'ready' | 'unavailable'>>; reasons: readonly string[] }>
  migrate(): Promise<void>            // append-only migrations; never an endpoint
  shutdown(): Promise<void>           // stop admission, fence, drain or mark unknown, flush, release
}
export interface IntegrationsTask { name: `integrations.${string}`; every: number; run(signal: AbortSignal): Promise<void> } // milliseconds
export interface ReportSourceReader { query(c: Context, input: { measure: ReportMeasure; from: Instant; to: Instant; groupBy?: readonly string[]; cursor?: string }): Promise<QueryResult<Page<{ group: Readonly<Record<string, string>>; value: string; currency?: string; classification: 'known' | 'unknown' | 'missing' }>>> }
export interface DescriptorSourceReader {
  snapshot(c: Context, input: { cursor?: string }): Promise<QueryResult<Page<Descriptor>>>
  changes(c: Context, input: { after: string }): Promise<QueryResult<Page<Descriptor>>>
}
export interface Descriptor { resource: Ref; label: string; status: string; revision: string; deleted: boolean }
export type ReportMeasure = 'versions' | 'readiness' | 'grant-expiry' | 'attempts' | 'latency' | 'quota' | 'usage-cost' | 'sync-lag' | 'unresolved-items' | 'backlog-age' | 'delivery-lag'
```

Tasks: `integrations.relay` and `integrations.delivery` (5 s), `integrations.reconcile` (the reconciliation interval), `integrations.health`, `integrations.discovery` (their intervals), `integrations.expiry`, `integrations.sync` (60 s) and `integrations.retention` (86400 s). A missed health or discovery interval runs once on recovery; sync resumes its cursor. Expiry and withdrawal are also enforced on access.

## Client and server functions

### Common types

```ts
export type Id = string                 // UUID unless stated as an external opaque value
export type Instant = string            // canonical UTC, e.g. 2026-11-05T14:30:00.000Z
export type Decimal = string            // exact decimal string
export type Code = string               // ASCII, at most 96 characters
export type RemoteId = string           // opaque, at most 256 characters
export type Scope =
  | { installationId: Id; kind: 'installation' }
  | { installationId: Id; kind: 'tenant'; tenantId: Id }
  | { installationId: Id; kind: 'organisation'; tenantId: Id; ownerGroupId: Id }
  | { installationId: Id; kind: 'personal'; tenantId?: Id; ownerGroupId: Id }
export interface Ref { owner: string; type: string; id: Id; scope: Scope; revision?: string }
export interface Context { scope: Scope; actor: Ref; authority?: Ref; purpose: Code; correlationId: Id; deadline: Instant }
export interface Command { operationKey: string; expectedRevision?: string; evidence?: readonly Ref[] } // key: 1–128 ASCII characters
export type QueryResult<T> =
  | { status: 'verified'; value: T; observedAt: Instant; validUntil: Instant; revision: string }
  | { status: 'refused' | 'unknown' | 'unavailable'; code: ErrorCode; retryAfterSeconds?: number }
export type CommandResult<T> =
  | { status: 'committed'; value: T; receipt: Ref; revision: string }
  | { status: 'rejected'; code: ErrorCode; fields?: readonly string[]; retryAfterSeconds?: number }
  | { status: 'pending' | 'unknown'; operation: Ref; code?: ErrorCode }
export interface Page<T> { items: readonly T[]; nextCursor?: string; complete: boolean }
export interface ListQuery {
  status?: string; provider?: Code; purpose?: Code; connector?: Code; connection?: Ref
  from?: Instant; to?: Instant; search?: string            // case-insensitive label search, at most 256 characters
  cursor?: string; limit?: number                          // 1–100, default 25
  sort?: 'updatedAt' | 'id'; order?: 'asc' | 'desc'
}
export interface Versioned { ref: Ref; revision: string; createdAt: Instant; updatedAt: Instant }
```

`Context` is built by trusted server code from a resolved `Caller`; nothing in it is a credential, and the service re-establishes authority on every call. Lists are filtered to the authorised scope **before** counting, sorting and paging. An unknown, foreign or concealed resource answers `not-found`. Cursors are opaque, bound to scope, filter and sort, and a changed or invalid cursor answers `invalid-input`.

**Guarantees common to every operation.** Inputs are parsed strictly against the published schema; unknown members are refused. Labels are at most 256 characters, descriptions 2048, collections 100 entries unless stated, JSON nesting 32, request and response bodies 1 MiB. Queries are side-effect free except required accountable observation. Commands are bounded local work or return `pending` with a work reference; none waits on a provider beyond its declared timeout.

### Service

`(c, x)` queries return `Promise<QueryResult<T>>`; `(c, x, cmd)` commands return `Promise<CommandResult<T>>`. The interface below shows `T`.

```ts
type Q<I, T> = (c: Context, input: I) => Promise<QueryResult<T>>
type C<I, T> = (c: Context, input: I, cmd: Command) => Promise<CommandResult<T>>
type ById = { id: Id }
type Reason = { id: Id; reason: string }

export interface IntegrationsService {
  // Discovery and registry
  registerDiscoverySource: C<SourceDeclaration, DiscoverySourceView>
  updateDiscoverySource: C<ById & Partial<SourceDeclaration>, DiscoverySourceView>
  listDiscoverySources: Q<ListQuery, Page<DiscoverySourceView>>
  getDiscoverySource: Q<ById, DiscoverySourceView>
  discoverPlugins: C<ById, WorkView>
  submitPluginManifest: C<{ manifest: ConnectorManifest; integrity: Ref }, ConnectorVersionView>
  registerAdapter: C<StaticAdapterRegistration, ConnectorVersionView>          // composition only
  validatePluginCompatibility: C<ById, CompatibilityAssessment>
  approvePluginVersion: C<ById, ConnectorVersionView>
  listDiscoveredPlugins: Q<ListQuery, Page<ConnectorVersionView>>
  listApprovedVersions: Q<ListQuery, Page<ConnectorVersionView>>
  getPluginManifest: Q<ById, ConnectorManifest>
  getPluginCompatibility: Q<ById, CompatibilityAssessment>
  getPluginStatus: Q<ById, ConnectorVersionView>
  // Enablement and rollout
  enablePluginForScope: C<EnablementDeclaration, EnablementView>
  disablePlugin: C<Reason, EnablementView>
  suspendPlugin: C<Reason, EnablementView>
  upgradePlugin: C<RolloutRequest, WorkView>
  rollbackPlugin: C<RolloutRequest, WorkView>
  retirePlugin: C<Reason, WorkView>
  quarantinePlugin: C<Reason, ConnectorVersionView>
  getPluginRolloutStatus: Q<ById, RolloutView>
  listCompatibleAdapters: Q<{ operation: Code; version: number } & ListQuery, Page<PluginDescriptor>>
  listVisiblePlugins: Q<ListQuery, Page<PluginDescriptor>>
  getPermittedPluginActions: Q<ById, readonly PermittedAction[]>
  // Connections and grants
  requestConnection: C<ConnectionRequest, ConnectionView>
  completeGrant: C<ById & { grant: GrantInput }, { connection: ConnectionView; challenge?: GrantChallenge; work?: WorkView }>
  verifyConnection: C<ById, WorkView>
  rotateCredentialReference: C<ById & { secretHandle: string }, WorkView>
  reconnectConnection: C<ById & { grant: GrantInput }, WorkView>
  suspendConnection: C<Reason, ConnectionView>
  resumeConnection: C<Reason, ConnectionView>
  revokeConnection: C<Reason, WorkView>
  decommissionConnection: C<Reason, WorkView>
  getVisibleConnections: Q<ListQuery, Page<ConnectionView>>
  getConnectionStatus: Q<ById, ConnectionView>
  getOperationCapabilities: Q<ById, readonly CapabilityView[]>
  // Mappings
  configureMapping: C<MappingDraft, MappingView>
  previewMapping: Q<ById & { sample: unknown }, MappingPreview>                 // never writes remotely
  activateMapping: C<ById, MappingView>
  retireMapping: C<ById, MappingView>
  listMappings: Q<ListQuery, Page<MappingView>>
  getMappingVersion: Q<ById, MappingView>
  // Provider operations, callbacks and evidence
  submitProviderOperation: C<OperationIntent, OperationResult>
  getAttempt: Q<ById, AttemptView>
  getReceipt: Q<ById, EvidenceDeliveryV1.Evidence>
  listAttempts: Q<ListQuery, Page<AttemptView>>
  cancelAttempt: C<Reason, AttemptView>
  reconcileAttempt: C<Reason, AttemptView>
  registerCallback: C<CallbackDeclaration, CallbackBindingView>                 // typed only
  retireCallback: C<Reason, CallbackBindingView>                                // typed only
  deliverEvidence: C<ById, EvidenceDeliveryV1.DeliveryReceipt>                  // typed only; redelivers one item
  acknowledgeEvidence: C<ById & { disposition: EvidenceDeliveryV1.Disposition }, { receipt: Ref }> // typed only
  // Synchronisation and reconciliation
  createSync: C<SyncDeclaration, SyncPlanView>
  updateSync: C<ById & Partial<SyncDeclaration>, SyncPlanView>
  startSync: C<ById, SyncPlanView>
  pauseSync: C<Reason, SyncPlanView>
  resumeSync: C<ById, SyncPlanView>
  cancelSync: C<Reason, SyncPlanView>
  retireSync: C<Reason, SyncPlanView>
  getSyncStatus: Q<ById, SyncStatus>
  listSyncPlans: Q<ListQuery, Page<SyncPlanView>>
  listSyncRuns: Q<ById & ListQuery, Page<SyncRunView>>
  listReconciliationItems: Q<ListQuery, Page<ReconciliationItemView>>
  getReconciliationItem: Q<ById, ReconciliationItemView>
  resolveReconciliationItem: C<ById & { disposition: 'retry' | 'replay' | 'resolved' | 'closed-uncertain'; reason: string }, ReconciliationItemView>
  // Cutover (typed only; the domain owner decides the authoritative writer)
  validateCutover: Q<CutoverRequest, CutoverReadiness>
  recordCutover: C<CutoverRequest & { authorityEvidence: Ref }, CutoverReceipt>
  // Exchange, work, operations and settings
  previewImport: Q<{ bundle: ExportBundle }, ImportReport>
  importMetadata: C<{ bundle: ExportBundle }, ImportReport>
  exportMetadata: C<ExportRequest, ExportResult>
  getWorkStatus: Q<ById, WorkView>
  cancelWork: C<Reason, WorkView>
  getOperationalStatus: Q<{ connection?: Ref }, OperationalStatus>
  getReportSource: Q<{ measure: ReportMeasure; from: Instant; to: Instant }, Page<Readonly<Record<string, string>>>>
  getSettings: Q<Record<string, never>, { values: Readonly<Record<string, unknown>>; revision: string }>
  requestSettingsChange: C<{ values: Readonly<Record<string, unknown>> }, { receipt: Ref }>
  runDueWork: C<{ task: IntegrationsTask['name']; occurrence: Ref }, { processed: number; unknown: number }> // typed only
  receiveAuthorityChange: C<{ source: Ref; change: 'membership' | 'permission' | 'policy' | 'configuration' | 'restriction' | 'hold' | 'trust' }, { fenced: number }> // typed only
  reconcileRecovery: C<{ recovery: Ref }, WorkView>                             // typed only, operator
  // Presentation resources (typed only)
  getHelpResources(input: { locale: string }): Promise<readonly HelpTopic[]>
  getMessageResources(input: { locale: string }): Promise<Readonly<Record<string, string>>>
}
```

The design's `getPrivacyInventory`, `applyRestriction` and `applyRetention` are `runtime.privacyCustodian`; `receiveGrantReturn` and `receiveCallback` are `runtime.ingress`; `mountWorkspace` is the Nuxt layer's `presentation` option.

### Information types

Views never contain secret handles, private endpoints, fingerprints, raw cursors, nonces or raw provider content. Optional members are absent, never fabricated.

```ts
export interface SourceDeclaration { uri: string; publisherTrust: Ref; enabled: boolean }  // HTTPS, operator approved, unique
export interface DiscoverySourceView extends Versioned, SourceDeclaration { status: 'current' | 'stale' | 'unavailable' | 'quarantined'; lastCheckedAt?: Instant }

export interface ConnectorManifest {
  connectorId: Code; publisherId: Code; version: string; digest: string; protocolVersion: 1
  providerId: Code; environment: 'sandbox' | 'live'
  operations: readonly OperationSpec[]
  authMethods: readonly ('oauth-code-pkce' | 'service-credential' | 'provider-specific' | 'none')[]
  regions: readonly Code[]; dataClasses: readonly Code[]; egressHosts: readonly string[]
  callbackProfile?: CallbackProfile
  quotas: readonly { name: Code; limit: number; perSeconds: number }[]
  licence: { identifier: string; termsUri: string }; supportUntil?: Instant; locales: readonly string[]
  endpoint?: string                  // separately deployed connectors; protected, never returned in views
}
export interface OperationSpec {
  operation: Code; version: number; contract: { id: Code; version: number }
  actionClass: 'read' | 'write' | 'destructive'; effect: 'none' | 'idempotent' | 'non-idempotent'
  idempotency?: { scope: Code; expiresAfterSeconds: number }
  readBack?: { provesNonExecution: boolean }
  callbackKinds?: readonly Code[]; remoteScopes: readonly string[]; timeoutSeconds: number
  rateLimit?: { limit: number; perSeconds: number }; costLimit?: { amount: Decimal; currency: string }
  dataClasses: readonly Code[]; restrictions?: readonly Code[]
}
export interface OperationDefinition {   // published by the domain owner; Integrations defines none
  contract: { id: Code; version: number }; owner: string; domainPermission?: string
  requestSchema: JsonSchema; resultSchema: JsonSchema; evidenceSchema?: JsonSchema; mappingSchema?: JsonSchema
  maxDeadlineSeconds?: number
}
export type JsonSchema = Readonly<Record<string, unknown>>   // Draft 2020-12, closed objects, no remote $ref
export interface CallbackProfile { scheme: 'signature' | 'mutual-tls' | 'authenticated-channel'; algorithms: readonly Code[]; timestampToleranceSeconds: number; deliveryIdentity: Code }

export type ConnectorStatus = 'discovered' | 'validated' | 'approved' | 'available' | 'quarantined' | 'suspended' | 'retired'
export interface ConnectorVersionView extends Versioned { connectorId: Code; publisherId: Code; version: string; digest: string; status: ConnectorStatus; stale: boolean; checkedAt: Instant; approval?: Ref }
export interface CompatibilityAssessment { connector: Ref; compatible: boolean; checks: readonly { code: Code; passed: boolean; detail?: Code }[]; assessedAt: Instant; validUntil: Instant }
export interface PluginDescriptor { connector: Ref; label: string; providerId: Code; environment: 'sandbox' | 'live'; operations: readonly { operation: Code; version: number }[] }
export interface PermittedAction { action: Code; allowed: boolean; prerequisites: readonly Code[] }

export interface EnablementDeclaration {
  connector: Ref; scope: Scope; purpose: Code; operations: readonly Code[]; dataClasses: readonly Code[]
  region: Code; remoteAccountClass: Code; restrictions?: readonly Code[]; approval: Ref
  processingActivity?: Ref            // Privacy activity; required for live processing
}
export interface EnablementView extends Versioned, EnablementDeclaration { status: 'enabled' | 'disabled' | 'suspended' }
export interface RolloutRequest { from: Ref; to: Ref; scope?: Scope; approval: Ref; outstandingWork: 'pin' | 'drain' | 'reconcile' }
export interface RolloutView { work: WorkView; affected: number; pinned: number; drained: number; unresolved: number }

export interface ConnectionRequest { enablement: Ref; purpose: Code; remoteAccountHint?: string; scopes: readonly string[]; redirect?: Code } // registered redirect name, never a URL
export type GrantInput =
  | { method: 'oauth-code-pkce' }
  | { method: 'service-credential'; secretHandle: string }
  | { method: 'provider-specific'; secretHandle?: string; parameters: Readonly<Record<string, string>> }
  | { method: 'none' }
export interface GrantChallenge { challengeId: Id; authorisationUrl: string; expiresAt: Instant }  // single use, at most 10 minutes
export type ConnectionStatus = 'requested' | 'authorisation-pending' | 'verifying' | 'active' | 'degraded'
  | 'reauthorisation-required' | 'suspended' | 'revoking' | 'revoked' | 'revocation-uncertain'
  | 'decommissioned' | 'rejected' | 'failed'
export interface ConnectionView extends Versioned {
  enablement: Ref; purpose: Code; providerId: Code; environment: 'sandbox' | 'live'; label: string
  status: ConnectionStatus; remoteAccount?: RemoteId; requestedScopes: readonly string[]; verifiedScopes?: readonly string[]
  expiresAt?: Instant; verifiedAt?: Instant; health: 'healthy' | 'unhealthy' | 'stale' | 'unknown'; healthObservedAt?: Instant
  authorityEpoch: string             // changes whenever the account, grant authority or writer binding changes
}
export interface CapabilityView {
  connection: Ref; operation: Code; version: number; schemaVersion: string; mappingRevision: string
  actionClass: 'read' | 'write' | 'destructive'; idempotent: boolean; readBack: boolean; supported: boolean
  authority: Ref; providerVersion: string; region: Code; maxBytes: number; validUntil: Instant
}

export type FieldRule =
  | { kind: 'select'; from: string; to: string }
  | { kind: 'convert'; from: string; to: string; conversion: 'string' | 'integer' | 'decimal' | 'instant' | 'enumeration' | 'unit'; parameters?: Readonly<Record<string, string>> }
  | { kind: 'omit'; from: string; approval: Ref }
export interface MappingDraft {
  connection: Ref; operation: Code; direction: 'outbound' | 'inbound'
  source: { id: Code; version: number }; target: { id: Code; version: number }
  rules: readonly FieldRule[]; lossPolicy: 'reject' | 'approved-omission'
}
export interface MappingView extends Versioned, MappingDraft { state: 'draft' | 'active' | 'superseded' | 'retired'; approval?: Ref }
export interface MappingPreview { valid: boolean; output?: unknown; losses: readonly { path: string; code: Code }[] }

export interface OperationIntent {
  connection: Ref; operation: Code; version: number
  target: Ref                          // the domain resource and its revision
  mapping?: Ref; mappingRevision?: string
  payload: Readonly<Record<string, unknown>>   // validated against the registered request schema
  procedure?: ProcedureEvidence; deadline: Instant
}
export type AttemptState = 'queued' | 'dispatching' | 'submitted' | 'remote-confirmed' | 'remote-rejected' | 'not-submitted' | 'outcome-unknown'
export interface OperationResult {
  attempt?: Ref                        // absent only for a stateless read with no evidence obligation
  state: AttemptState
  evidence?: Ref; providerRevision?: string
  data?: Readonly<Record<string, unknown>>     // validated against the result schema; reads only
  items?: readonly { key: string; state: AttemptState; evidence?: Ref }[]  // partial batches
}
export interface AttemptView extends Versioned, OperationResult {
  connection: Ref; operation: Code; version: number; target: Ref; operationKey: string
  deadline: Instant; dispatchedAt?: Instant; retryCount: number; nextAttemptAt?: Instant; code?: ErrorCode
}
export interface CallbackDeclaration { connection: Ref; kinds: readonly Code[]; destination: { operation: Code; schemaVersion: string }; expiresAt?: Instant }
export interface CallbackBindingView extends Versioned { connection: Ref; status: 'active' | 'retiring' | 'retired' | 'expired'; path: string; expiresAt?: Instant }

export interface SyncDeclaration {
  connection: Ref; operation: Code; version: number; mapping?: Ref
  direction: 'pull' | 'push'; source: Ref; recordType: Code
  mode: 'full' | 'incremental'; everySeconds?: number; batchLimit: number
}
export type SyncState = 'draft' | 'enabled' | 'running' | 'idle' | 'completed' | 'paused' | 'degraded' | 'reconciliation-required' | 'retired'
export interface SyncPlanView extends Versioned, SyncDeclaration { state: SyncState }
export interface SyncStatus { sync: Ref; state: SyncState; checkpoint: string | null; freshnessUntil: Instant | null }  // checkpoint is opaque
export interface SyncRunView { run: Ref; startedAt: Instant; endedAt?: Instant; counts: { accepted: number; rejected: number; unknown: number }; state: 'running' | 'completed' | 'failed' | 'cancelled' }
export interface ReconciliationItemView extends Versioned {
  origin: Ref; reason: 'conflict' | 'gap' | 'invalid-mapping' | 'delivery-failure' | 'outcome-unknown' | 'revocation-uncertain'
  status: 'open' | 'in-review' | 'resolved' | 'closed-uncertain'; evidence: readonly Ref[]
  assignee?: Ref; nextReviewAt?: Instant; disposition?: string; resolvedAt?: Instant
}
export interface CutoverRequest { from: Ref; to: Ref; mappings: readonly Ref[]; checkpoints: readonly Ref[]; effectiveAt: Instant }
export interface CutoverReadiness { ready: boolean; blockers: readonly { code: Code; resource: Ref }[] }
export interface CutoverReceipt { receipt: Ref; fencedAt: Instant; authorityEpoch: string }

export interface ExportRequest { projections: readonly ('registry' | 'connections' | 'mappings' | 'attempts' | 'sync' | 'reconciliation')[]; format: 'json' | 'csv'; filter?: ListQuery }
export interface ExportBundle { format: 'integrations-metadata'; schemaVersion: 1; exportedAt: Instant; scope: Scope; records: readonly Readonly<Record<string, unknown>>[]; complete: boolean; nextCursor?: string }
export interface ExportResult { mediaType: 'application/json' | 'text/csv'; bytes: Uint8Array; records: number; observedAt: Instant; complete: boolean; nextCursor?: string }
export interface ImportReport { applied: boolean; records: readonly { key: string; disposition: 'create' | 'skip' | 'collision' | 'invalid'; code?: ErrorCode }[] }
export interface WorkView extends Versioned { kind: Code; state: 'accepted' | 'leased' | 'retry' | 'completed' | 'dead' | 'cancelled'; progress?: { done: number; total?: number }; code?: ErrorCode }
export interface OperationalStatus { core: 'ready' | 'degraded' | 'unavailable'; connectors: number; connections: Readonly<Partial<Record<ConnectionStatus, number>>>; backlog: number; oldestPendingSeconds: number; observedAt: Instant }
export interface HelpTopic { id: `integrations.${string}`; locale: string; title: string; body: string; audience: 'user' | 'operator' | 'developer' }
```

Import is metadata only: dry run first, atomic per scope, new identifiers where needed, explicit collisions, and it never imports secrets, active grants or approval authority. CSV export neutralises formula injection. Exports state scope, filters, observation time and completeness, and are never silently truncated.

### Connector adapter protocol

Static and separately deployed connectors implement the same interface. A connector returns typed values, never arbitrary errors or executable data; a capability it lacks answers `unsupported`.

```ts
export interface AdapterRequest {
  connectorVersion: Ref; operation?: Code; schemaVersion?: string; connection?: Ref
  account?: RemoteId; correlationId: Id; deadline: Instant; identity: string
  credential?: { handle: string }      // resolved by the vault or broker inside the isolated adapter
}
export type AdapterResult<T> = { ok: true; value: T } | { ok: false; code: 'unsupported' | 'refused' | 'unavailable' | 'unknown'; retryAfterSeconds?: number }
export interface Adapter {
  describe(r: AdapterRequest): Promise<AdapterResult<ConnectorManifest>>
  health(r: AdapterRequest): Promise<AdapterResult<{ healthy: boolean; observedAt: Instant }>>
  beginGrant?(r: AdapterRequest, x: { redirectUri: string; state: string; codeChallenge?: string; scopes: readonly string[] }): Promise<AdapterResult<{ authorisationUrl: string }>>
  completeGrant?(r: AdapterRequest, x: { response: Readonly<Record<string, string>>; codeVerifier?: string }): Promise<AdapterResult<AdapterGrant>>
  verifyGrant?(r: AdapterRequest): Promise<AdapterResult<AdapterGrant>>
  refreshGrant?(r: AdapterRequest): Promise<AdapterResult<AdapterGrant>>
  revokeGrant?(r: AdapterRequest): Promise<AdapterResult<{ disposition: 'confirmed' | 'unsupported' | 'unknown' }>>
  invoke(r: AdapterRequest, x: { operationKey: string; payload: unknown }): Promise<AdapterResult<AdapterObservation>>
  readBack?(r: AdapterRequest, x: { operationKey: string; remoteRef?: RemoteId }): Promise<AdapterResult<AdapterObservation>>
  fetchPage?(r: AdapterRequest, x: { cursor: string | null; limit: number }): Promise<AdapterResult<{ items: readonly AdapterObservation[]; cursor: string; complete: boolean }>>
  subscribe?(r: AdapterRequest, x: { callbackUrl: string; kinds: readonly Code[] }): Promise<AdapterResult<{ subscription: RemoteId; expiresAt?: Instant }>>
  unsubscribe?(r: AdapterRequest, x: { subscription: RemoteId }): Promise<AdapterResult<{ disposition: 'confirmed' | 'unknown' }>>
  verifyCallback?(r: AdapterRequest, x: { headers: Readonly<Record<string, string>>; body: Uint8Array }): Promise<AdapterResult<{ deliveryId: RemoteId; subscription: RemoteId; observations: readonly AdapterObservation[] }>>
}
export interface AdapterGrant { account: RemoteId; scopes: readonly string[]; issuer: string; audience: string; secretHandle: string; expiresAt?: Instant }
export interface AdapterObservation {
  disposition: 'confirmed' | 'rejected' | 'accepted' | 'absent' | 'unknown'
  remoteRef?: RemoteId; remoteRevision?: string; sourceTime?: Instant; observedAt: Instant
  data?: Readonly<Record<string, unknown>>; cost?: { amount: Decimal; currency: string }
}
```

Separately deployed connectors serve this protocol with `serveAdapter(adapter, options)`: `POST {endpoint}/integrations-adapter/v1/{method}` with `{ request, input }` as JSON, mutual TLS service identity, the same size limits and deadline, and an `AdapterResult` body. They run in an isolated process or container with restricted egress, no host database access and short-lived credentials. Registration is at runtime without rebuilding the host. Discovery retrieves metadata only; it never installs or runs code.

### HTTP API

Mounted when `http: true`, under `/api/integrations/v1`. The host resolves caller and scope; no request member selects identity or scope. Query inputs are the operation's input members as query parameters, including those of `ListQuery`. Command bodies are `{ input, operationKey, expectedRevision?, evidence? }`; a path `:id` supplies `input.id`. Browser commands require the host's CSRF protection and `content-type: application/json`. `traceparent` is honoured.

| Method and path | Service operation | Permission |
|---|---|---|
| `POST /sources`, `PATCH /sources/:id` | `registerDiscoverySource`, `updateDiscoverySource` | `source.manage` |
| `GET /sources`, `GET /sources/:id` | `listDiscoverySources`, `getDiscoverySource` | `source.manage` |
| `POST /sources/:id/discover`, `POST /plugins` | `discoverPlugins`, `submitPluginManifest` | `plugin.trust` |
| `POST /plugins/:id/validate`, `POST /plugins/:id/approve` | `validatePluginCompatibility`, `approvePluginVersion` | `plugin.trust` |
| `GET /plugins/discovered`, `GET /plugins/approved` | `listDiscoveredPlugins`, `listApprovedVersions` | `plugin.trust` |
| `GET /plugins/:id`, `/:id/compatibility`, `/:id/status` | `getPluginManifest`, `getPluginCompatibility`, `getPluginStatus` | `plugin.trust` |
| `POST /enablements`, `POST /enablements/:id/disable`, `/:id/suspend` | `enablePluginForScope`, `disablePlugin`, `suspendPlugin` | `plugin.manage` |
| `POST /plugins/:id/upgrade`, `/:id/rollback`, `/:id/retire`, `/:id/quarantine` | `upgradePlugin`, `rollbackPlugin`, `retirePlugin`, `quarantinePlugin` | `plugin.trust`, and `plugin.manage` for the affected scope |
| `GET /rollouts/:id` | `getPluginRolloutStatus` | `plugin.trust` or `plugin.manage` |
| `GET /adapters`, `GET /visible-plugins`, `GET /visible-plugins/:id/actions` | `listCompatibleAdapters`, `listVisiblePlugins`, `getPermittedPluginActions` | `plugin.discover` |
| `POST /connections`, `POST /connections/:id/grant` | `requestConnection`, `completeGrant` | `connection.manage` |
| `GET /grant-return/:binding` | `ingress.grantReturn` | Single-use grant protocol |
| `POST /connections/:id/verify`, `/:id/rotate`, `/:id/reconnect` | `verifyConnection`, `rotateCredentialReference`, `reconnectConnection` | `connection.manage` |
| `POST /connections/:id/suspend`, `/:id/resume`, `/:id/revoke`, `/:id/decommission` | the matching operations | `connection.manage` |
| `GET /connections`, `GET /connections/:id`, `GET /connections/:id/operations` | `getVisibleConnections`, `getConnectionStatus`, `getOperationCapabilities` | `connection.view` |
| `POST /mappings`, `POST /mappings/:id/preview`, `/:id/activate`, `/:id/retire` | `configureMapping`, `previewMapping`, `activateMapping`, `retireMapping` | `mapping.manage` |
| `GET /mappings`, `GET /mappings/:id` | `listMappings`, `getMappingVersion` | `mapping.view` |
| `POST /operations` | `submitProviderOperation` | `integration.use` and the domain permission |
| `GET /attempts`, `GET /attempts/:id`, `GET /receipts/:id` | `listAttempts`, `getAttempt`, `getReceipt` | `attempt.view` |
| `POST /attempts/:id/cancel`, `/:id/reconcile` | `cancelAttempt`, `reconcileAttempt` | `attempt.manage` and the domain permission |
| `POST /callbacks/:binding` | `ingress.callback` | Authenticated provider binding |
| `POST /sync`, `PATCH /sync/:id`, `POST /sync/:id/start`, `/pause`, `/resume`, `/cancel`, `/retire` | the matching operations | `sync.manage` and the domain permission |
| `GET /sync`, `GET /sync/:id`, `GET /sync/:id/runs` | `listSyncPlans`, `getSyncStatus`, `listSyncRuns` | `sync.view` |
| `GET /reconciliation`, `GET /reconciliation/:id`, `POST /reconciliation/:id/resolve` | `listReconciliationItems`, `getReconciliationItem`, `resolveReconciliationItem` | `attempt.view`, `attempt.manage` |
| `POST /imports/preview`, `POST /imports`, `POST /exports` | `previewImport`, `importMetadata`, `exportMetadata` | `metadata.manage`, `metadata.export` |
| `GET /work/:id`, `POST /work/:id/cancel` | `getWorkStatus`, `cancelWork` | View or manage of the originating resource |
| `GET /status`, `GET /report-source` | `getOperationalStatus`, `getReportSource` | `operations.view`, `report.view` |
| `GET /settings`, `POST /settings` | `getSettings`, `requestSettingsChange` | `settings.view`, `settings.manage` |

Responses carry the `QueryResult` or `CommandResult` value for `verified`, `committed`, `pending` and `unknown`: `200` for reads and commands, `201` for a created resource, `202` with `Location` for accepted work, `204` for an acknowledgement with no body. A refusal is Problem Details (`application/problem+json`: `type`, `title`, `status`, `code`, `messageKey`, `correlationId`, `fields?`): `400` malformed, `401` unauthenticated, `403` known denial, `404` absent or concealed, `409` revision, idempotency or authority conflict, `410` expired challenge shown to its owner, `413` limits, `422` schema or unsupported, `429` quota, `503` missing prerequisite. `Retry-After` appears only where retry is safe. An uncertain remote outcome is a result, never inferred from a status code. A callback is acknowledged with a generic `2xx` only after durable receipt; invalid proof is refused without detail; a transient persistence failure returns `503` so the provider may retry.

`createIntegrationsClient({ fetch, baseUrl? })` exposes the same operation names as the HTTP rows, each `(input, command?) => Promise<result>`. In Nuxt, `useIntegrations()` returns that client. There are no other client exports.

### Lifecycle and behaviour

| Resource | Transitions | Invariants |
|---|---|---|
| Connector version | discovered → validated → approved → available; any → quarantined or suspended; approved or available → retired | Manifest immutable per connector, publisher, version and digest; `available` needs an authenticated compatible endpoint and readiness; referenced versions are never hard-deleted |
| Enablement | enabled ↔ suspended; enabled or suspended → disabled | Only an approved, available version; one effective selection per connector, scope and purpose |
| Connection | requested → authorisation-pending → verifying → active; active ↔ degraded; active → reauthorisation-required → verifying; active ↔ suspended; active, degraded or suspended → revoking → revoked or revocation-uncertain; revoked → decommissioned; requested or verifying → rejected or failed | One scope, remote account, environment and purpose; active only on a verified account and scopes; a different account needs a new connection |
| Mapping | draft → active → superseded or retired | Exactly one active per direction and operation; revisions immutable; no executable expressions |
| Attempt | queued → dispatching → submitted → remote-confirmed or remote-rejected; queued → not-submitted; dispatching or submitted → outcome-unknown → remote-confirmed or remote-rejected by evidence | Intent, fingerprint, pinned versions and outbox obligation persisted before dispatch |
| Sync plan | draft → enabled → running → idle or completed; paused, degraded, reconciliation-required, retired | One fenced execution per plan and stream; checkpoint advances only when every record of the page has a durable disposition |
| Reconciliation item | open → in-review → resolved or closed-uncertain | Closure records provenance and never overrides provider evidence |

**Activation and withdrawal.** Withdrawn approval, revoked trust, incompatibility, disablement, suspension or revocation fences new dispatch before the command returns. Upgrades validate, approve, stage and then atomically select the new version for new operations; old work stays pinned. Rollback is an explicit version change, not reversal of remote effects. Revocation disables locally first, then calls the provider.

**Idempotency.** The scope, consumer, operation and `operationKey` identify a command. The same key with identical canonical input returns the original durable result under current authority; different input answers `idempotency-conflict`. A change to an existing resource requires `expectedRevision`; a mismatch answers `revision-conflict` and changes nothing.

**Outcomes and reconciliation.** A crash, timeout or interrupted response after possible dispatch gives `outcome-unknown`. Reconcile by authenticated callback, read-back and the stable request identity. Reissue a side-effecting operation only while the same provider idempotency protection applies, or read-back proves non-execution and current authority permits it. Cancellation after possible dispatch yields `unknown` or provider-confirmed cancellation, never assumed rollback. Provider silence is not proof of non-execution unless its declared protocol says so.

**Retry.** Only transient, proven-safe work: jittered exponential back-off from 2 seconds to 5 minutes, at most 8 attempts within the deadline, honouring a longer `Retry-After`. Invalid, denied, incompatible and uncertain writes are never retried blindly.

**Transactions and consistency.** Each state change, its history entry and its outbox record commit together. Provider calls are outside database transactions; there is no distributed atomicity and no exactly-once promise. Delivery is at least once. Caller cancellation or timeout does not imply rollback. Status projections are at most 60 seconds behind.

**Callbacks.** Raw bytes are authenticated before decoding (signature or channel, key, audience, timestamp, account and binding), with replay, size and rate limits; routing uses the opaque binding, never a supplied tenant. Accepted input is stored durably before acknowledgement. An identical replay returns the original acknowledgement; a conflicting one is quarantined. A callback confers no human privilege and starts no domain action.

**Recovery.** After restore, verify integrity and scope, rotate or validate secret references, fence workers, restore outbox and deduplication, and reconcile with providers before dispatch resumes. An attempt with an uncertain prior result is never dispatched automatically.

**Limits.** Local query and command acceptance p95 at most 300 ms and p99 at most 1 s at 50 requests a second, 100 users, 10000 connections and 100000 retained attempts, excluding remote calls and consent. Callback body 1 MiB, import and export 10 MiB and 1000 records, sync page 100. Availability target 99.5 per cent monthly for the local service; recovery time 4 hours and recovery point 15 minutes under an accepted host profile. No provider uptime is guaranteed.

### Errors

```ts
export type ErrorCode =
  | 'invalid-input' | 'invalid-mapping' | 'invalid-manifest' | 'denied' | 'procedure-required'
  | 'scope-invalid' | 'not-found' | 'revision-conflict' | 'idempotency-conflict' | 'authority-conflict'
  | 'unsupported' | 'incompatible' | 'untrusted-plugin' | 'disabled' | 'grant-invalid'
  | 'grant-expired' | 'reauthorisation-required' | 'callback-invalid' | 'replay-conflict' | 'quota-exceeded'
  | 'capacity-exceeded' | 'payload-too-large' | 'provider-unavailable' | 'dependency-unavailable' | 'clock-untrusted'
  | 'audit-unavailable' | 'provider-rejected' | 'outcome-unknown' | 'reconciliation-required' | 'revocation-uncertain'
  | 'cancelled' | 'deadline-exceeded' | 'retention-restricted' | 'import-incompatible' | 'internal-error'
```

Source `integrations`; message key `integrations.error.<code>`, normalised through Error Normalisation. No raw exception, provider body, URL query, token, stack or secret is returned. If normalisation fails, return the generic unclassified view with no invented outcome. Retry advice follows the attempt state, not the code alone.

| Codes | Meaning | Effect and retry |
|---|---|---|
| `invalid-input`, `invalid-mapping`, `invalid-manifest` | Malformed or unsupported shape or conversion | Not submitted; correct the input |
| `denied`, `procedure-required`, `scope-invalid` | Missing authority or prerequisite | Not submitted; obtain it |
| `not-found` | Absent or concealed | Not submitted |
| `revision-conflict`, `idempotency-conflict`, `authority-conflict` | Stale change, changed input or incompatible cutover | Not submitted; refresh or reconcile |
| `unsupported`, `incompatible`, `untrusted-plugin`, `disabled` | Operation, schema, trust or enablement | Not submitted; choose an approved compatible version |
| `grant-invalid`, `grant-expired`, `reauthorisation-required` | Remote grant | Not submitted unless a prior dispatch is unknown; renew |
| `callback-invalid`, `replay-conflict` | Authenticity or conflicting duplicate | Refused or quarantined |
| `quota-exceeded`, `capacity-exceeded`, `payload-too-large` | Limits | Not submitted; bounded retry only if safe |
| `provider-unavailable`, `dependency-unavailable`, `clock-untrusted`, `audit-unavailable` | Required service or trust | Not submitted, or pending or unknown if dispatched |
| `provider-rejected` | Verified remote refusal | Remote-rejected; correct or authorise a new intent |
| `outcome-unknown`, `reconciliation-required`, `revocation-uncertain` | Possible effect or unresolved mismatch | Reconcile; never blind retry |
| `cancelled`, `deadline-exceeded` | Stopped or elapsed | Not submitted only if proven; otherwise unknown |
| `retention-restricted`, `import-incompatible` | Restriction or incompatible import | Refused |
| `internal-error` | Unexpected | Keep any established outcome, otherwise unknown |

### Events

Committed owner facts, written to the outbox with the change and delivered at least once, ordered by resource revision. Consumers deduplicate by `eventId` and re-query on a gap. Events carry no payload, secret or personal content.

```ts
export interface IntegrationsEvent {
  eventId: Id; source: 'integrations'; schemaVersion: 1; type: IntegrationsEventType
  resource: Ref; resourceRevision: string; recipient: Scope; occurredAt: Instant
  correlationId: Id; causationId?: Id; previousStatus?: string; status?: string; evidence?: Ref
}
export type IntegrationsEventType =
  | 'PluginVersionDiscovered' | 'PluginVersionApproved' | 'PluginVersionQuarantined' | 'PluginVersionRetired'
  | 'PluginEnablementChanged'
  | 'ConnectionRequested' | 'ConnectionActivated' | 'ConnectionDegraded' | 'ConnectionSuspended' | 'ConnectionDecommissioned'
  | 'GrantRevocationRequested' | 'GrantRevocationConfirmed' | 'GrantRevocationUncertain' | 'GrantRotated'
  | 'MappingActivated'
  | 'ProviderAttemptAccepted' | 'ProviderAttemptOutcomeChanged' | 'ProviderAttemptReconciliationRequired'
  | 'CallbackEvidenceAccepted' | 'SyncCheckpointAdvanced' | 'SyncStateChanged'
  | 'ReconciliationClosed' | 'EvidenceDeliveryChanged' | 'CutoverFenced' | 'RestrictionApplied'
```

Integrations re-validates current membership, permission, policy, configuration, restriction, hold and provider trust at dispatch, whether or not the change notification has arrived.

### Accountability and diagnostics

Audit codes (prefix `integrations.`): `plugin.trust`, `plugin.enablement`, `plugin.rollout`, `plugin.quarantine`, `connection.lifecycle`, `grant.consent`, `grant.rotation`, `grant.revocation`, `mapping.activation`, `operation.sensitive`, `operation.denied`, `callback.quarantine`, `reconciliation.disposition`, `cutover.fence`, `metadata.export`, `privacy.restriction`, `settings.change`, `recovery.control`. Durable source evidence commits before a sensitive dispatch; where an independent receipt is mandatory, wait for it before the effect. If mandatory recording fails after an effect, keep the pending obligation, stop further affected privileged work and report it; never erase or relabel the outcome.

Diagnostic codes (prefix `integrations.`): `discovery`, `compatibility`, `health`, `grant`, `dispatch`, `callback`, `sync`, `reconcile`, `quota`, `dependency`, `recovery`, `outbox`. A sink failure increments a local health counter; it never suppresses audit or invents an outcome.

Telemetry labels carry no personal, secret or high-cardinality value.

### Security and privacy obligations

- Separate sandbox and live credentials and environments; only reviewed HTTPS origins and registered redirect destinations; no credential forwarding across origins.
- OAuth follows RFC 9700: PKCE S256, single-use state, issuer and audience checks, exact redirect URI, no implicit or password grant. A provider's OIDC is not platform identity.
- Provider consent is not local authorisation; it may narrow but never widen local rights. No group or tenant inherits a grant; sharing is an explicit scoped binding, never secret sharing.
- Webhook signatures are verified in constant time with a default tolerance of 300 seconds.
- Every output is validated; third-party raw HTML is never shown.
- Live use requires recorded purpose, data classification, transfer region, provider terms, processor and applicable certification evidence. An unknown mandatory condition refuses the transfer. Training or secondary use by a provider is never assumed.
- Owner-local row isolation, separate runtime and migration roles, encryption in transit and at rest, and approved cryptography apply. OWASP ASVS 5 level 2 (level 3 for security-critical parts) and OWASP API Security Top 10 are the verification baselines.
- Retention follows *Settings*; a hold suspends deletion, not disclosure restrictions. Privacy requests return completed, partial, unknown or refused evidence and state external uncertainty. Restored data reapplies restrictions before serving.

### Registered domain facets and consumer bindings

The facets below are part of compatibility version 1. Each is a projection of the service: it changes no rule above, and every provider mapping preserves refusals and uncertainty. `ID`, `Scope`, `Ref` and `Context` inside a facet are that facet's own local types.

| Attempt state | Booking `disposition` | Subscription and detector `state` | Privacy `state` |
|---|---|---|---|
| queued, dispatching, submitted | `pending` | `pending` | `pending` |
| remote-confirmed | `verified` (technical evidence only) | `confirmed` | `accepted` only with qualified destination acceptance, otherwise `pending` |
| remote-rejected, not-submitted | `refused` | `rejected` (Subscription), `refused` (detector) | `refused` |
| outcome-unknown | `unknown` | `unknown` | `unknown` |

| Facet scope | Common `Scope` |
|---|---|
| `{ installationId, tenantId, ownerGroupId }` | `organisation` |
| Installation forms | `installation` |
| Tenant only | `tenant` |
| Tenant with `organisationId` or `groupId` | `organisation`; two different values refuse `scope-invalid` |
| Subscription `group` | `organisation` |
| Subscription `personal-tenant`, `personal-installation` | `personal`, with and without `tenantId` |
| Tenant with `accountId` | `personal` using the account's verified personal group, otherwise `scope-invalid` |

A scope is never widened in either direction. Subscription's `authorityDomain` is retained with the attempt and returned unchanged.

| Common sync state | Subscription `getSyncStatus` state |
|---|---|
| enabled, running | `pending` |
| idle or completed within `freshnessUntil` | `current` |
| idle or completed past `freshnessUntil`; paused, degraded | `stale` |
| draft, reconciliation-required, retired | `unknown` |

A consuming artefact whose own port is shaped differently adapts it **in its own package** onto these operations. Integrations does not implement consumer ports and imports none of them.

| Consumer port | Bound to | Note |
|---|---|---|
| Booking `AuthorityPort` | `facets.booking` | Booking publishes the operation schemas |
| Privacy `PrivacyTransferPort` | `facets.privacy` | |
| Subscription `integrations` | `facets.subscription` | |
| Content Security `ExternalDetectorBinding`, `ExternalProtectedRead` | `facets.contentSecurity`, `contributions.protectedReads` | |
| Metadata evidence destination | `contributions.destinations`, `EvidenceDeliveryV1` | |
| Inventory `ExternalStockPort` | `getOperationCapabilities`, `submitProviderOperation`, `getAttempt`, `reconcileAttempt` | Guarantees beyond idempotency and read-back come from Inventory's operation schema |
| Accounting `ExternalAccountingPort` | Operations above and `createSync` | `synchronise` maps to a pull sync delivering to an Accounting destination |
| Reviews `ProviderPort` | `submitProviderOperation`, `getAttempt` | Reviews publishes its operation schema |
| Location `IntegrationsPort` | `submitProviderOperation` with read operations | Results in `OperationResult.data`, attributed external evidence |
| Workflow `externalEvidence` | `getReceipt` and an evidence destination | A callback never casts a vote |
| Publisher `recordDeliveryEvidence` | Evidence destination | Publisher adapts the delivered evidence to its operation |
| Asset `integrations` | `submitProviderOperation`; inbound observations by evidence destination | `authenticate` has no counterpart: provider authentication completes before delivery |
| Billing qualification ports | Provider operations, callbacks and sync | Billing maps qualified evidence |

### Contract-conformant substitutes

A substitute is a test-only composition of this contract, never an alternative interface or a production fallback. `@nuxt-layers/integrations/testing` is intended to provide:

```ts
export function createTestIntegrations(options: {
  clock: ClockPort; decide: IntegrationsOptions['decide']; contributions?: Contributions
  adapters?: readonly TestAdapter[]
}): IntegrationsRuntime & { control: TestControl }
export interface TestAdapter { manifest: ConnectorManifest; adapter: Adapter }
export function createTestAdapter(script: Readonly<Record<string, readonly AdapterScriptStep[]>>): TestAdapter
export type AdapterScriptStep = { result: AdapterResult<unknown> } | { timeout: true } | { crashAfterDispatch: true }
export interface TestControl {
  deliverCallback(input: { binding: string; deliveryId: string; body: unknown; valid: boolean }): Promise<void>
  advance(seconds: number): void
  fail(dependency: 'database' | 'decide' | 'clock' | 'audit' | 'vault' | 'network' | 'privacy', on: boolean): void
}
```

Test composition is refused when the process is configured as operational. A substitute, and the eventual implementation, MUST pass these observable cases:

| Case | Observable behaviour |
|---|---|
| C01 | No provider configured: registry and status work; operations answer `unavailable` |
| C02 | Foreign or unknown resource is `not-found`; lists and counts never include it |
| C03 | `decide` denies or fails: nothing changes and nothing is disclosed |
| C04 | Same key and input returns the same result; changed input answers `idempotency-conflict` |
| C05 | Stale `expectedRevision` answers `revision-conflict` without effect |
| C06 | Timeout or crash after dispatch gives `outcome-unknown`; no blind redispatch |
| C07 | Provider acceptance is `submitted`, not `remote-confirmed` |
| C08 | Partial batch reports per item; unresolved items stay unknown |
| C09 | Duplicate callback has one effect; conflicting payload is quarantined; invalid proof is refused |
| C10 | Revocation or disablement fences queued work before returning; an unconfirmed remote revocation is `revocation-uncertain` |
| C11 | Expired, replayed or wrong-issuer grant challenge, escalated scopes or a changed account never activate |
| C12 | Unregistered operation schema or destination is refused; invalid payload is `invalid-input` |
| C13 | Approval of one tenant, purpose, version or input is not accepted for another |
| C14 | Untrusted time blocks activation, expiry extension and freshness-dependent dispatch |
| C15 | Required audit, privacy or legal provider unavailable refuses the affected effect |
| C16 | Sync never advances a checkpoint past an undisposed record; concurrent starts coalesce |
| C17 | No result, view, event, log or export contains a secret, token, raw payload or cursor |
| C18 | Every facet maps states and scopes exactly as tabulated above |

### Booking facet

`BookingIntegrationsFacet`, exported from `./contracts/booking`. Its local shapes follow.

```ts
type ID = string
type Instant = string // canonical UTC
type Scope = { installationId: ID; tenantId: ID; ownerGroupId: ID }
type Ref = { owner: string; type: string; id: ID; scope: Scope; revision?: string }
type Context = { scope: Scope; actor: Ref; purpose: string; correlationId?: ID; deadline: Instant }
type Interval = { start: Instant; end: Instant }
type QueryResult<T> = { status: 'verified'; value: T; observedAt: Instant; validUntil: Instant; revision: string }
  | { status: 'refused'|'unknown'|'unavailable'; code: string }
type CommandResult<T> = { status: 'committed'; value: T; receipt: Ref; revision: string }
  | { status: 'rejected'; code: string }
  | { status: 'pending'|'unknown'; operation: Ref; code?: string }
type Command = { operationKey: string; expectedRevision?: string; evidence: readonly Ref[] }
```

These are local public projection shapes, not new shared runtime dependencies. Adapters map the provider's source-owned result and vocabulary losslessly; no positive projection from a partial, unauthorised, stale, contradictory or pending result. Request context is established from server authority, verified for exact installation, tenant, group, target, purpose and operation; no cross-scope disclosure by identifier. Caller deadline is a bounded upper limit, never evidence of cancellation. Source revisions are opaque. Reads are side-effect-free except required accountable observation; verify currentness on each consequential invocation. Commands bind operation key (1–128 ASCII characters), scope, actor, immutable content and target revision; where existing target is mutated, expectedRevision mandatory. Same key/content reconciles under current authority, changed content conflicts; unknown effect is reconciled by exact stable operation identity, never blind new mutation. Existing commitments survive provider failure and remain recoverable. No owner-specific rules are implemented in the host or Booking. Independent substitutes must enforce these conditions and refusal/unknown/expiry paths in test-only composition; production activation requires accepted compatibility and real-provider evidence.

### Qualified provider operation facet

```ts
type OperationCapability = { operation: string; version: number; idempotent: boolean; readBack: boolean }
type OperationIntent = { connection: Ref; operation: string; version: number; target: Ref; command: Command;
  input: Readonly<Record<string, string|number|boolean|Ref>> }
type OperationResult = { attempt: Ref; disposition: 'verified'|'refused'|'pending'|'unknown'; evidence?: Ref; providerRevision?: string }
interface BookingIntegrationsFacet {
  getOperationCapabilities(c: Context, input: { connection: Ref }): Promise<QueryResult<readonly OperationCapability[]>>
  submitProviderOperation(c: Context, intent: OperationIntent): Promise<CommandResult<OperationResult>>
  getAttempt(c: Context, input: { attempt: Ref }): Promise<QueryResult<OperationResult>>
  getReceipt(c: Context, input: { receipt: Ref }): Promise<QueryResult<OperationResult>>
  reconcileAttempt(c: Context, input: { attempt: Ref; command: Command }): Promise<CommandResult<OperationResult>>
}
type EvidenceEnvelope = { source: Ref; eventId: ID; schemaVersion: number; operationKey?: string; revision: string; occurredAt: Instant; evidence: Ref }
```

connection.view for capabilities, integration.use and domain-specific action for operation, attempt.view/attempt.manage for evidence/reconciliation. Only active scoped approved connection/operation versions; secrets and raw callback bytes stay in Integrations. Booking's declared adapter contract supplies authority-specific availability/hold/confirm/change/release/read-back input and qualified result schemas; do not invent universal external provider support. Match exact resource, interval, quantity and operation identity; verified technical attempt alone is not business commitment. Authenticated callbacks are durable intake only, deliverEvidence through registered domain port; independently read back before mutation, deduplicate, quarantine contradictory source revision. Booking owns reservation and authority mapping; Integrations owns external connection/transport. Decline activation if necessary operation cannot be idempotently reconciled; no blind compensation.

### Privacy approved release transfer binding (additive)

Bind provider-operation to getOperationCapabilities, submitProviderOperation, getAttempt/getReceipt and reconcileAttempt; selected connection, operation and immutable operation version must be authorised for that destination and scope. Privacy owns release manifest, legal/recipient eligibility and content; Integrations owns approved external transport, execution attempt and source receipt. The registered adapter receives only the protected release reference and digest/manifest, uses an authorised source byte-delivery binding, never accepts an arbitrary URL, plaintext credentials, raw result in generic events or unreviewed operation schema. Stable key binds exact destination, release revision, operation version and manifest digest; differing input conflicts. Only matching independently qualified destination acceptance (actual transfer acceptance not merely invocation or HTTP success) projects accepted with receipt. Pending/uncertain/refused remain distinct, re-read exact attempt and reconcile instead of retrying under a new key. Use current scope/authority and expiry through the effect; revocation blocks future disclosure, never claims recall. This is an additive scope-capable projection; existing BookingFacet remains unchanged.

The following structural types are owned by this provider's public contract and need no reverse dependency on Privacy. Bind the declared facet to Privacy's matching consumer port. No context field is a credential: re-establish and check registered caller/workload, precise purpose, scope, resource, revision and expiry at the provider boundary. Reference revision is source-owned and opaque; UTC time is canonical. A verified result establishes only the observed provider fact (including verified negative states); expired, incomplete or contradictory results cannot support positive downstream use. All proposed exports are target specifications and do not claim implementation, operational acceptance or release. Existing signatures and compatibility versions remain unchanged; no alternate production fallback.

```ts
export namespace PrivacyBinding {
  export type Identifier = string
  export type Instant = string
  export type Scope = { installationId: Identifier; kind: 'installation' }
    | { installationId: Identifier; kind: 'tenant'; tenantId: Identifier; ownerGroupId: Identifier }
  export type SourceRef = { owner: string; type: string; id: Identifier; scope: Scope; revision?: string }
  export type Authority = { scope: Scope; controller: SourceRef; actor: SourceRef;
    purpose: string; assurance?: SourceRef; correlationId: Identifier; deadline: Instant;
    kind: 'person'|'representative'|'guest'|'workload'|'public-intake'; proof?: SourceRef }
  export type ExternalResult<T> = { status:'verified'; value:T; source:SourceRef;
    observedAt:Instant; validUntil:Instant; revision:string } |
    { status:'refused'|'unknown'|'unavailable'; code:string }
  export type CopyKind = 'live'|'replica'|'index'|'cache'|'backup'|'processor'
  export type CoverageState = 'verified'|'declared'|'missing'|'stale'
  export type Coverage = { owner: SourceRef; activityRef: SourceRef; categories: readonly string[];
    copyKinds: readonly CopyKind[]; state: CoverageState; observedAt: Instant;
    sourceRevision?: string; omissions: readonly string[] }
  export type Format = 'json'|'csv'|'human-readable'
  export type Manifest = { sources: readonly SourceRef[]; categories: readonly string[];
    format: Format; digest: string; version: 1; coverage: readonly Coverage[] }
  export type TransferIntent = {key:string; release:SourceRef; destination:SourceRef; manifest:Manifest;
    connection:SourceRef; operation:string; operationVersion:string; expiresAt:Instant}
  export type TransferStatus = {attempt:SourceRef; state:'accepted'|'pending'|'refused'|'unknown'; receipt?:SourceRef}
  export interface PrivacyTransferPort {
    transfer(c:Authority, x:TransferIntent):Promise<ExternalResult<TransferStatus>>
    status(c:Authority, attempt:SourceRef):Promise<ExternalResult<TransferStatus>>
  }
}
```

The composed provider exposes the matching PrivacyBinding interface via its server-only `privacy` facet (or typed binding adapter for direct-source composition). Only authorised registered owner operations are admitted. Provider-specific data and receipts remain provider-owned; mapping must preserve all negative and uncertain outcomes. Independent substitutes assert exact reference/scope/identity, refusal, stale/unknown evidence and idempotency where applicable; production activation requires accepted compatible implementation and evidence.

### Subscription consumption facet v1

Scope: provider-operation, callback-intake, synchronisation. Normative source: entry *Integrations conceptual design* in [RESOURCES.md](RESOURCES.md). This bounded, server-side target projection defines the independently mockable contract for Subscription consumption, not a replacement for the owner's full contract or a claim of implementation. The owner may adapt its complete public service into this facet; Subscription must not implement owner decisions. No runtime dependency on Subscription, new public HTTP route, or new permission is introduced. The named operations map to the conceptual design's corresponding operations and permissions. The projection returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing/representation authority.

```ts
export namespace SubscriptionIntegrationsFacetV1 {
export type Instant = string
export type Decimal = string
export type Scope = {installationId:string;authorityDomain:'installation'|'application'} & (
 {scopeKind:'installation-system';tenantId?:never;ownerGroupId?:never} |
 {scopeKind:'tenant';tenantId:string;ownerGroupId?:never} |
 {scopeKind:'group'|'personal-tenant';tenantId:string;ownerGroupId:string} |
 {scopeKind:'personal-installation';tenantId?:never;ownerGroupId:string})
export interface Ref {owner:string;type:string;id:string;scope:Scope;revision?:string}
export interface Context {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:string;deadline:Instant}
export type Result<T> = {status:'verified';value:T;revision:string;observedAt:Instant;validUntil:Instant} | {status:'refused'|'unknown'|'unavailable';code:string}
export type CommandResult<T> = {status:'committed';value:T;receipt:Ref;revision:string} | {status:'pending'|'unknown';operation:Ref;code:string} | {status:'rejected';code:string}
export interface Capability { operation:string; schemaVersion:string; mappingRevision:string; authority:Ref; supported:boolean }
export interface Intent { connection:Ref; operation:string; schemaVersion:string; mappingRevision:string; authority:Ref; domainResource:Ref; operationKey:string; payload:Readonly<Record<string,unknown>> }
export interface Evidence { evidence:Ref; connection:Ref; remoteRef:string; remoteRevision:string; authority:Ref; schemaVersion:string; mappingRevision:string; observedAt:Instant; freshnessUntil:Instant; assurance:'provider-asserted'|'verified'|'unknown'; data:Readonly<Record<string,unknown>> }
export interface Attempt { attempt:Ref; state:'pending'|'confirmed'|'rejected'|'unknown'; evidence:Evidence|null }
export interface Destination { deliverEvidence(ctx:Context,input:Evidence):Promise<CommandResult<{receipt:Ref;disposition:'accepted'|'rejected'|'conflict'}>> }
export interface Service {
 getOperationCapabilities(ctx:Context,input:{connection:Ref}):Promise<Result<readonly Capability[]>>
 submitProviderOperation(ctx:Context,input:Intent):Promise<CommandResult<Attempt>>
 getAttempt(ctx:Context,input:{attempt:Ref}):Promise<Result<Attempt>>
 getReceipt(ctx:Context,input:{receipt:Ref}):Promise<Result<Evidence>>
 reconcileAttempt(ctx:Context,input:{attempt:Ref;expectedRevision:string;reason:string;operationKey:string}):Promise<CommandResult<Attempt>>
 getSyncStatus(ctx:Context,input:{sync:Ref}):Promise<Result<{sync:Ref;checkpoint:string|null;freshnessUntil:Instant|null;state:'current'|'pending'|'stale'|'unknown'}>>
 acknowledgeEvidence(ctx:Context,input:{evidence:Ref;disposition:'accepted'|'rejected'|'conflict'}):Promise<CommandResult<{receipt:Ref}>>
}
}
```

Times are UTC instants; decimal values are exact decimal strings with explicit currency or unit. Verify input authority, scope, reference type, current revision, permitted purpose and deadline at execution, not caller assertion. A verified result is only valid for its exact subject, authority, purpose, action, revision and validity interval; expiration, changed authority or conflicting evidence requires requalification. A verified negative is not unavailable. Use owner error codes normalised without revealing inaccessible existence; refused means no authorised effect, unavailable means no verified result, unknown means insufficient evidence. A command commitment confirms only the named owner operation, not any later external effect. Identical authorised key and canonical input return the original durable result; conflicting reuse is refused; pending/unknown must be reconciled by original identity before any new dispatch. Cancellation or timeout does not imply rollback. The owner applies its conceptual limits and permission vocabulary; no cross-tenant access, privileged browser caller or private data bypass.

connection.view, integration.use plus domain action, attempt.view/manage, sync.view and bound evidence.receive respectively. Only registered schema, selected authority epoch, permitted remote account and explicit operation capability; payload and evidence data must conform to that independently published operation schema, never arbitrary SDK invocation. Verified callbacks or read-back are durable scoped evidence, not local agreement decisions. Unknown authority/outcome, stale observation or mapping conflict blocks affected effect; no second writer. Reconcile existing attempts, then acknowledgement; bounded sync checkpoint and authenticated owner origin.

The consumer implements Destination.deliverEvidence through its own applySourceEvidence operation, not by mutating an Integrations store. Verify bound recipient and origin, exact schema and authority epoch, source/effective/observed times and remote revision. Authenticate delivery and perform authoritative read-back where necessary; callback alone is a hint, no locally fabricated renewal. Acknowledge only after durable source-owned processing or durable refusal/conflict disposition; replay uses original evidence identity, changed content conflicts.

Conformance: verify authorised and denied scope, stale revision/expiry, missing/unknown facts, dependency outage, operation replay and conflicting key (where commands apply), minimised output, and independent mock behaviour. Production availability requires implementation and separate acceptance.

### Content Security external detector facet (compatibility 1, additive)

The server-only composed Integrations provider exposes this protected-material profile over its existing provider-operation, receipt, reconciliation and registered deletion capabilities. This is a target contract, not a live vendor or existing implementation. Scope and fields below are exact v1 shapes.

~~~ts
export namespace ContentSecurityDetectorV1 {
 export type Id = string
 export type Scope = {installationId:Id;kind:'installation'} |
  {installationId:Id;kind:'tenant';tenantId:Id;organisationId?:Id;groupId?:Id;accountId?:Id}
 export type Ref = {owner:Id;type:string;id:Id;scope:Scope;revision?:Id}
 export type Digest = {algorithm:'sha-256';hex:string}
 export type Material = {revision:Id;digest:Digest;format:string;bytes:number;language?:string;
  parts:readonly {id:Id;format:string;digest:Digest;bytes:number}[]}
 export type Grant = {reference:Ref;expiresAt:string;purpose:string;recipient:Ref;transferConstraints:Ref}
 export type Context = {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:Id;deadline:string}
 export type Result<T> = {status:'verified';value:T;observedAt:string;validUntil:string;revision:Id} |
  {status:'refused'|'unknown'|'unavailable';code:string}
 export type Capability = {operation:string;schemaVersion:1;mappingRevision:Id;providerVersion:Id;
  categories:readonly string[];formats:readonly string[];dispositionOperation:string;
  recipient:Ref;region:string;maxBytes:number;validUntil:string}
 export type Submit = {connection:Ref;operation:string;schemaVersion:1;mappingRevision:Id;
  operationKey:Id;resource:Ref;material:Material;grant:Grant;qualification:Ref;
  checkId:string;checkVersion:Id;purpose:string;disclosureRef:Ref;deadline:string}
 export type Observation = {checkId:string;checkVersion:Id;providerVersion:Id;observedAt:string;
  material:Material;classification:'no-match'|'indicator'|'inconclusive'|'unsupported'|'error';
  categories:readonly string[];coverage:readonly string[];limitations:readonly string[];
  score?:{value:number;scale:string;calibrationRef:Ref}}
 export type Attempt = {attempt:Ref;state:'pending'|'confirmed'|'refused'|'unknown';
  material:Material;operationKey:Id;observation?:Observation;receipt?:Ref}
 export type Disposition = {state:'confirmed'|'pending'|'unknown';attempt:Ref;
  operationKey:Id;receipt?:Ref}
 export interface Service {
  capabilities(c:Context,connection:Ref):Promise<Result<readonly Capability[]>>
  submit(c:Context,x:Submit):Promise<Result<Attempt>>
  reconcile(c:Context,x:{attempt:Ref;operationKey:Id}):Promise<Result<Attempt>>
  dispose(c:Context,x:{attempt:Ref;instruction:Ref;operationKey:Id}):Promise<Result<Disposition>>
 }
 export interface ProtectedRead {
  open(c:Context,x:{resource:Ref;material:Material;grant:Grant;deadline:string}):
    Promise<Result<{body:AsyncIterable<Uint8Array>;expiresAt:string}>>
  release(c:Context,grant:Grant):Promise<Result<{disposition:'confirmed'|'unknown';receipt?:Ref}>>
 }
}
~~~

The source/Content Security supplies a registered exact scoped ProtectedRead contribution, not an arbitrary callback from a browser. Revalidate origin, qualified recipient/region, purpose, exact immutable size/digest, lawful disclosure and grant before material access and again before transfer; no arbitrary URL or raw credentials. Verify complete bytes in bounded isolated temporary custody before any external dispatch; no normal storage. Discard temporary bytes within grant deadline even on failure, recording qualified disposition and independently reconciling uncertainty. No raw content or raw provider response in durable attempt/evidence/log; minimise observation to declared safe category and coverage tokens, finite calibrated score only when authorised. Capability must positively establish required profile, mapping, limits and deletion operation; no unregistered payload or capability inference.

Map capability to getOperationCapabilities; submit binds stable operationKey, resource/material, qualification, exact schema/mapping and check, recipient and disclosure evidence; commit intent before dispatch. A verified confirmed attempt requires authenticated provider observation/receipt, complete matching evidence plus current qualified connection; a technical observation is not a verdict. Pending not confirmed; refused only verified no effect, unknown if uncertain. Reconcile by original attempt/key through getAttempt/getReceipt/reconcileAttempt and authenticated callback/read-back. Same key exact fingerprint returns same effect; conflicting request refused. Deletion is separately registered provider operation with current instruction and original attempt/receipt binding; stable independent key, confirmed only verified actual remote disposition, never infer from local release or expiry. Revocation fences new transfers, cannot recall prior transfer. Provider unqualified or unsupported means required external coverage unavailable; no weaker fallback. Content Security maps qualified evidence to its own check findings and independently checks applicability.

### Domain evidence delivery facet (compatibility 1, additive)

The server-only composed Integrations provider delivers scoped external evidence to the domain owner bound as its recipient, and records that owner's disposition. It publishes the approved design's `deliverEvidence` and `acknowledgeEvidence` typed service ports for any authorised domain consumer; it adds no browser route or generic payload relay, and leaves the facets above unchanged. This is a target contract, not an implementation or operational acceptance.

~~~ts
export namespace EvidenceDeliveryV1 {
 export type Id = string
 export type Instant = string
 export type Scope = {installationId:Id;kind:'installation'} |
  {installationId:Id;kind:'tenant';tenantId:Id;organisationId?:Id;groupId?:Id;accountId?:Id}
 export type Ref = {owner:Id;type:string;id:Id;scope:Scope;revision?:Id}
 export type Context = {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:Id;deadline:Instant}
 export type Result<T> = {status:'verified';value:T;observedAt:Instant;validUntil:Instant;revision:Id} |
  {status:'refused'|'unknown'|'unavailable';code:string}
 export type CommandResult<T> = {status:'committed';value:T;receipt:Ref;revision:Id} |
  {status:'rejected';code:string} | {status:'pending'|'unknown';operation:Ref;code:string}
 export type Evidence = {evidence:Ref;connection:Ref;operation:string;schemaVersion:Id;mappingRevision:Id;
  authority:Ref;remoteRef:string;remoteRevision:string;sourceTime?:Instant;observedAt:Instant;
  freshnessUntil:Instant;assurance:'provider-asserted'|'verified'|'unknown';
  data:Readonly<Record<string,unknown>>}
 export type Disposition = 'accepted'|'rejected'|'conflict'
 export type DeliveryReceipt = {receipt:Ref;evidence:Ref;disposition:Disposition}
 export interface Destination {
  deliverEvidence(c:Context,x:Evidence):Promise<CommandResult<DeliveryReceipt>>
 }
 export interface Service {
  acknowledgeEvidence(c:Context,x:{evidence:Ref;disposition:Disposition;operationKey:Id}):Promise<CommandResult<{receipt:Ref}>>
  getReceipt(c:Context,x:{receipt:Ref}):Promise<Result<Evidence>>
 }
}
~~~

The domain consumer implements `Destination` through its own intake operation; it never mutates an Integrations store. It publishes the operation schema that `data` must conform to, identified by `operation` and `schemaVersion`; unknown schemas are refused. Delivery and acknowledgement require `evidence.receive` held by the authorised domain service bound to that connection and scope. Verify recipient, origin, schema, authority epoch, observed and source times and remote revision. Acknowledge only after durable consumer processing or a durable refusal or conflict disposition. Replay keeps the original evidence identity; the same identity with different content is a conflict. Provider-asserted or callback evidence alone is not verified fact: read back where the consumer requires it.

## Permissions

Permissions have these design names, prefixed `integrations.`; IAM owns their registration, roles and grants. Every read permission also protects fields and existence.

```ts
export type IntegrationsPermission = `integrations.${
  'source.manage' | 'plugin.trust' | 'plugin.discover' | 'plugin.manage' | 'connection.view' | 'connection.manage'
  | 'mapping.view' | 'mapping.manage' | 'integration.use' | 'attempt.view' | 'attempt.manage'
  | 'sync.view' | 'sync.manage' | 'evidence.receive' | 'metadata.manage' | 'metadata.export'
  | 'operations.view' | 'operations.manage' | 'report.view' | 'settings.view' | 'settings.manage'}`
```

Authorisation registers `resource:action` names, so `decide` is asked for exactly these, one for each design name above:

```ts
export type IntegrationsAction =
  | 'integrations.source:manage' | 'integrations.plugin:trust' | 'integrations.plugin:discover'
  | 'integrations.plugin:manage' | 'integrations.connection:view' | 'integrations.connection:manage'
  | 'integrations.mapping:view' | 'integrations.mapping:manage' | 'integrations.integration:use'
  | 'integrations.attempt:view' | 'integrations.attempt:manage' | 'integrations.sync:view'
  | 'integrations.sync:manage' | 'integrations.evidence:receive' | 'integrations.metadata:manage'
  | 'integrations.metadata:export' | 'integrations.operations:view' | 'integrations.operations:manage'
  | 'integrations.report:view' | 'integrations.settings:view' | 'integrations.settings:manage'
```

| Permission | Risk | Effect | Resource and constraints |
|---|---|---|---|
| `source.manage` | High | Manage discovery sources | Installation; explicit operator evidence |
| `plugin.trust` | Critical | Review manifests, approve, quarantine and roll out versions | Installation registry; application administration cannot forge operator approval |
| `plugin.discover` | Low | See permitted connectors and actions | Scope; restricted connectors are omitted entirely |
| `plugin.manage` | High | Enable, disable and roll out in a scope | Connector and scoped enablement; grants no user access |
| `connection.view` | Medium | See safe connection state and capabilities | Specific connection and purpose |
| `connection.manage` | Critical | Grant, rotate, suspend, revoke, decommission | Specific connection; secret references are never shown |
| `mapping.view` | Low | See mappings | Connection and operation |
| `mapping.manage` | High | Change and activate mappings | Domain approval of meaning where required |
| `integration.use` | Varies by action class | Invoke a declared operation | Connection, operation and domain resource; also requires the domain permission and any procedure |
| `attempt.view` | Medium | See attempts and evidence | Own or explicitly delegated work |
| `attempt.manage` | High | Cancel and reconcile | Cannot assert a remote outcome |
| `sync.view` | Low | See sync plans and runs | Plan and domain scope |
| `sync.manage` | High | Operate sync | Also requires the domain permission |
| `evidence.receive` | High | Receive and acknowledge evidence | Bound domain service and recipient only; workload identity |
| `metadata.manage` | High | Preview and apply import | Explicit context |
| `metadata.export` | High | Export metadata | Separate from view; fresh authority |
| `operations.view` | Low | Technical status | Authorised scope |
| `operations.manage` | Critical | Recovery actions | Bound service or authorised operator; no infrastructure access |
| `report.view` | Medium | Report measures | No hidden counts |
| `settings.view`, `settings.manage` | Medium, High | See settings and request changes | Configuration owns values and approval |

Typed-only operations need: `registerAdapter`, `plugin.trust` with the trusted installation binding; `registerCallback` and `retireCallback`, `connection.manage` with the authorised domain service; `deliverEvidence` and `acknowledgeEvidence`, `evidence.receive`; `validateCutover` and `recordCutover`, `integration.use` with the domain's cutover authority; `runDueWork`, `receiveAuthorityChange` and `reconcileRecovery`, `operations.manage` with a bound service identity; help and message resources, their audience.

Effective authority is the intersection of the IAM decision, domain intent, installation trust, enablement, connection grant, policy, entitlement where applicable and procedural evidence; a missing, stale or indeterminate input denies. High-risk financial writes, destructive batches, remote account transfer, sensitive exports and credential changes need phishing-resistant authentication no older than `integrations.high-risk-recency-seconds`, and independent approval where policy or law requires. Authority is checked again immediately before egress, including for queued work. A service principal acts only for its bound purpose and resources. Direct typed calls, HTTP, adapters, jobs, callbacks, reports and caches apply the same checks.

## Screens

Optional, enabled by `presentation`; base route `/integrations` under host navigation *Capabilities → Integrations*. Disabled, every operation remains available headlessly.

| Route | Purpose and actions | Permission | Help topic |
|---|---|---|---|
| `/integrations` | Visible providers, readiness, pending work, alerts | `plugin.discover`, `operations.view` | `integrations.dashboard` |
| `/integrations/plugins` | Catalogue, manifest review, validate, approve, quarantine, enable, disable, upgrade, roll back, retire; no action bypasses the operator | `plugin.discover`, `plugin.trust`, `plugin.manage` | `integrations.plugins` |
| `/integrations/sources` | Sources: create, edit, enable, discover | `source.manage` | `integrations.sources` |
| `/integrations/connections`, `/:id` | Request, consent, verify, reconnect, rotate, suspend, resume, revoke, decommission, cancel consent | `connection.view`, `connection.manage` | `integrations.connections` |
| `/integrations/mappings` | Fields, rules, loss warnings, preview, activate, retire | `mapping.view`, `mapping.manage` | `integrations.mappings` |
| `/integrations/attempts`, `/:id` | Outcome, timeline, evidence, deadline, cancel, reconcile; no provider command console | `attempt.view`, `attempt.manage` | `integrations.attempts` |
| `/integrations/sync`, `/:id` | Plans, progress, freshness, counts and controls | `sync.view`, `sync.manage` | `integrations.sync` |
| `/integrations/reconciliation` | Conflicts, evidence, age, assignment, disposition | `attempt.view`, `attempt.manage` | `integrations.reconciliation` |
| `/integrations/settings` | Effective values, bounds and change requests | `settings.view`, `settings.manage` | `integrations.settings` |
| `/integrations/portability` | Selection, redaction, dry run, import and export receipts | `metadata.manage`, `metadata.export` | `integrations.portability` |
| `/integrations/operations` | Health, backlog, rates, cost, quarantine, recovery | `operations.view`, `operations.manage`, `report.view` | `integrations.operations` |

Further help topics: `integrations.consent`, `.uncertainty`, `.security-incident`, `.cutover`, `.errors`, `.developer`. Screens use shared UI and Theme Manager, are responsive and meet WCAG 2.2 AA with status in text as well as colour. Message namespace `integrations`, complete in `en-GB`: `screen.<context>.*`, `state.<model>.<state>`, `action.<operation>.*`, `error.<code>`, `help.<context>`, `evidence.<disposition>`. Parameters are limited to safe labels and field codes, counts, durations, instants, amounts with currency and qualified statuses. Hosts override messages after defaults; missing keys are detected. Provider content is attributed, not translated into authority.

## Headless surface

Any screen, the supplied workspace or a host's own, MUST:

- show loading, empty, stale, restricted, failed and successful states with the current scope and last observed time;
- present `submitted`, `outcome-unknown`, `revocation-uncertain` and `closed-uncertain` as uncertain, never as success or failure;
- keep provider outcome and business outcome visibly separate;
- clear restricted view state and re-query on a context or permission change;
- confirm destructive actions with exact scope and effect, and show required assurance or approval;
- offer retry only when the result says it is safe;
- never display or accept a secret except through the host's protected secret capture, which yields a `secretHandle`;
- keep essential guidance available without the Help capability.

## You will hit this

- **Register the schema first.** An operation or evidence destination that no domain owner contributed is refused.
- **Trust is not enablement.** Installation approval, scoped enablement, a verified connection and the caller's permissions are all required, and each can fence work independently.
- **`verified` is not done.** Read back and let the domain owner commit its own outcome.
- **Never retry `unknown` with a new key.** Reconcile the original attempt.
- **Changing account needs a new connection** and an explicit domain cutover; rotation keeps the account.
- **Separately deployed connectors** need an isolated runtime, mutual TLS and an allow-listed endpoint; private and metadata addresses are blocked.
- **Live mode** needs allowed regions, data classes and egress, constraint providers and operator approval. The default is sandbox.
- **High-risk actions need step-up**, and some need a second person.
- **Personal and organisation scopes** are identified by IAM group IDs, never by account or e-mail.
- **A connector cannot be Integrations' own prerequisite**, for example an external audit sink or identity federation.

## Compatibility, versioning and acceptance

Compatibility version 1 covers the entry points, types, facet names, operations, HTTP paths, error codes, events, permissions, setting keys, help topic IDs and message key families here. Within it, changes are additive: new optional members, operations, settings, codes and event types. Consumers ignore unknown response members and treat an unknown code or state as not successful. Removing, renaming, narrowing or changing meaning is breaking and raises the compatibility version with a migration and deprecation period under the governing compatibility standard. Stored attempts and evidence are never re-mapped silently; upgrades support the previous compatible schema versions until a documented migration.

Acceptance follows the four gates of the development protocol. It requires the cases above and independent consumption from this document alone with one composition call within 50 lines; both a static and a separately deployed connector; a real zero-cost Stripe Sandbox reference connector with authenticated callbacks and no live credential; real PostgreSQL persistence, restart and restore; isolation and step-up journeys; security rejection cases; the capacity measurements; and, when presentation is enabled, accessibility and visual approval. Substitute-only evidence does not satisfy real-provider acceptance.

## Pricing external tariff, tax and currency operation contribution (additive target v1)

Pricing owns the request, result and evidence schemas published as PricingExternalFacetV1 in its root CONTRACT.md, and the qualification of facts and imported prices. Integrations' existing v1 Contributions.operations accepts operation definitions `pricing.tariff.read`, `pricing.tax.read`, `pricing.rate.read` (version 1) and destination registrations for the matching schema version 1. No new transport, provider callback endpoint or business domain API. Register the exact closed request/result/evidence schemas supplied by Pricing, and only selected connection/operation/mapping versions with qualified source authority, permission and workload. submitProviderOperation uses the same OperationIntent, CommandResult and stable operationKey; map remote-confirmed read data or getReceipt through verified evidence envelope, never merely queued/submitted or ambiguous outcome. DeliverEvidence/acknowledgeEvidence matches the same evidence identity, remote revision, mapping revision, authority, scope, freshness and schema. Pricing validates exact canonical source fact or tariff delivery and returns accepted only on durable intake, duplicate on same digest (transport accepted), quarantined/conflicting on invalid/changed identity; acknowledge after durable disposition and never claim price publication based on receipt custody. Unavailable, unknown, stale, wrong source or unsupported schema stops the selected mode, not native Pricing. Integrations owns connector, dispatch, evidence custody and mapping, does not calculate prices, adjudicate tax or publish books. Existing envelopes and all other registered operations remain compatible.
