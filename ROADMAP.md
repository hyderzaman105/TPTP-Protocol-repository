# TPTP Roadmap

The roadmap is exploratory. Dates and milestones are targets, not commitments.

## Phase 0 — Research foundation (current)
- [x] Establish project name and initial public documentation package.
- [x] Credit Hyder Zaman as original concept initiator.
- [ ] Review prior art and related standards.
- [ ] Collect public technical feedback.
- [ ] Refine scope and terminology.

## Phase 1 — Protocol requirements
- [ ] Define use cases and explicit non-goals.
- [ ] Define threat model and trust assumptions.
- [ ] Specify canonical transaction-intent representation.
- [ ] Specify session state machine and expiry semantics.
- [ ] Define replay protection and idempotency requirements.
- [ ] Specify error handling and downgrade policy.

## Phase 2 — Cryptographic design
- [ ] Select standards-based cryptographic building blocks.
- [ ] Review secure-channel and hybrid composition requirements.
- [ ] Define algorithm identifiers and version negotiation.
- [ ] Review key storage, rotation, revocation, and erasure.
- [ ] Obtain external cryptographic review.

## Phase 3 — Experimental prototype
- [ ] Implement a test-only state machine.
- [ ] Add deterministic test vectors.
- [ ] Add replay, substitution, expiry, and clock-skew tests.
- [ ] Demonstrate two independent participants.
- [ ] Do not connect to real funds.

## Phase 4 — Independent evaluation
- [ ] Publish design review responses.
- [ ] Conduct independent security audit.
- [ ] Conduct privacy and metadata analysis.
- [ ] Measure performance and interoperability.
- [ ] Address findings before any testnet integration.

## Phase 5 — Network-specific exploration
- [ ] Identify whether an application-layer integration is sufficient.
- [ ] If a ledger change is required, document it separately.
- [ ] Follow the target ecosystem's standards process.
- [ ] Seek community review and consensus.

## Release principles

No production-ready or quantum-safe claim should be made until the relevant implementation and underlying ledger protections have been independently evaluated.
