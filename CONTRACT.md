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
