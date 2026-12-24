# Plan

> **In short:** [CONTRACT.md](CONTRACT.md) is a target contract and nothing is implemented. The faults and open reconciliation below must be settled, or the affected operations refused.

## Contract faults corrected

Found by reading the published provider contracts against the first version of this contract, and corrected on 24 December 2026.

- [x] Time assurance was expected from Clock, which reports none; the host now supplies it.
- [x] Setting declaration was modelled as a run-time call, and setting keys did not meet Configuration's key format.
- [x] Permission names did not meet the `resource:action` form that Authorisation registers.
- [x] Search was modelled as accepting pushes; it pulls from a source.
- [x] Privacy, Policy and Workflow calls lacked identifiers those providers require.
- [x] Provider bindings did not say which published operation fills each host port.

## Open faults and reconciliation

Each needs a change or agreement, mostly in the owning artefact's repository. An affected operation is refused until its item closes.

- [ ] IAM Integration: the shared resource shape requires a tenant and owning group, so installation-scoped actions (discovery sources, connector trust, installation settings) are denied.
- [ ] IAM Integration: no `capability.json` is published.
- [ ] Payment Gateway: its contract reports no adapter registration facet or payment observation schema. This contract takes both through `contributions`; confirm that this satisfies it.
- [ ] Asset: its port has an `authenticate` operation with no counterpart here.
- [ ] Accounting, Inventory, Reviews, Location, Workflow, Billing and other consumers: each binds its own port to this contract in its own package.
- [ ] API Gateway: the callback ingress contract is outstanding.
- [ ] Audit and Configuration: they can optionally use Integrations, which requires them. The architecture rule on optional cycles is open.
- [ ] Infrastructure: the catalogue does not list every resource in [infrastructure requirements](infrastructure-requirements.json), including secret custody and restricted egress.

## Not yet verified

- [ ] The TypeScript in the contract has not been compiled.
- [ ] No provider binding has been proven against working code.
- [ ] No independent reader has reviewed the contract.
