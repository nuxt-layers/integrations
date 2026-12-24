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


## Subscription consumption facet v1

Scope: provider-operation, callback-intake, synchronisation. Normative source: [Integrations conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/integrations/services-record.md). This bounded, server-side target projection defines the independently mockable contract for Subscription consumption, not a replacement for the owner's full contract or a claim of implementation. The owner may adapt its complete public service into this facet; Subscription must not implement owner decisions. No runtime dependency on Subscription, new public HTTP route, or new permission is introduced. The named operations map to the conceptual design's corresponding operations and permissions. The projection returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing/representation authority.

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

## Content Security external detector facet (compatibility 1, additive target)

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

## Domain evidence delivery facet (compatibility 1, additive target)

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
