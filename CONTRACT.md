# Integrations public contract — Booking-facing target facet

| Status | Value |
|---|---|
| Version | 1.0.0-target (proposed) |
| Scope | Only the approved Integrations interfaces consumed by Booking |
| Implementation / release / verification | Not established; this is a target proposal, not an accepted operational dependency |

The approved [conceptual record](https://github.com/nuxt-layers/architecture/blob/de36c73ea30f89d5e925d991cdfc10e8079408be/docs/services/integrations/services-record.md) governs all other owner functionality. This is a bounded owner-side reconciliation, not the complete contract of unrelated owner operations. Proposed TypeScript signatures specify the directly composed server facet; no new browser routes or private imports. The owner provides the compatible service from its composition; the host selects the provider and verified scoped authority. No caller may substitute a body assertion for trusted request context. Target package: `@nuxt-layers/integrations`.

## Common boundary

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

## Qualified provider operation facet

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


## Privacy approved release transfer binding (target, additive)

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
