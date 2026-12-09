# TPTP Threat Model — Draft 0.1

## Purpose

This document identifies initial threats and security assumptions for research. It is not a completed formal analysis.

## Assets to protect

- participant signing keys;
- ephemeral session secrets;
- transaction intent and approval data;
- session identifiers and state;
- secure-channel integrity and confidentiality;
- wallet and ledger-adapter integrity;
- privacy-sensitive metadata.

## Adversaries

| Adversary | Capability | Initial mitigation direction |
|---|---|---|
| Passive observer | Records network traffic | Authenticated encryption; minimize metadata |
| Active network attacker | Alters, injects, delays messages | Authentication, integrity, nonces, replay protection |
| Replay attacker | Resends old requests or approvals | Unique identifiers, expiry, one-time state transitions |
| Malicious counterparty | Changes amount or recipient | Bind approval to canonical transaction intent |
| Stolen session token | Attempts session takeover | Bind session to authenticated keys; short lifetime |
| Malicious relay | Drops, reorders, or observes traffic | End-to-end authentication; no relay authority to approve |
| Compromised endpoint | Reads secrets or alters intent | Endpoint hardening; explicit confirmation; hardware-backed keys where available |
| Quantum-capable attacker | Attacks vulnerable public-key cryptography | Migrate relevant cryptographic functions to standardized PQC |
| Metadata analyst | Correlates timing, amounts, and participants | Minimize data; acknowledge residual leakage |

## Security objectives

1. Only authorized participants can approve a transaction.
2. Approval is bound to the exact transaction intent.
3. Old requests and approvals cannot be replayed successfully.
4. Expired incomplete sessions cannot proceed.
5. Session secrets are protected and erased from controlled memory/storage where feasible.
6. Algorithm negotiation cannot silently downgrade to an unacceptable suite.
7. A relay cannot forge participant authorization.
8. The ledger remains responsible for its own transaction validation and consensus.

## Out of scope for the session layer

- Erasing public blockchain history.
- Preventing observers from retaining copied public keys or signatures.
- Making a vulnerable on-chain signature quantum-resistant.
- Guaranteeing transaction inclusion or confirmation time.
- Protecting a fully compromised wallet endpoint.
- Reversing a transaction already accepted by the ledger.

## Key risks requiring research

### Public-key disclosure
If a public key is exposed, an attacker can retain it. Expiring a session does not make that key secret again.

### Time-of-check/time-of-use
Transaction details might change between review and signing. The signature must bind all material transaction fields.

### Clock manipulation
Participants may disagree about time or have incorrect clocks. Expiry rules must specify authoritative timestamps, skew tolerance, and fail-closed behavior.

### Replay and duplicate processing
Every request needs unique identifiers and strictly defined state transitions. Retries must not accidentally authorize a second payment.

### Denial of service
Attackers may create many requests or keep sessions open. Rate limits and resource controls may be needed, but IP blocking alone is insufficient in a decentralized system.

### PQC migration errors
Hybrid schemes and algorithm negotiation can introduce downgrade or composition vulnerabilities. Use reviewed standards and expert analysis.

## Required review

Before implementation is used with real assets, obtain independent review of:
- protocol state machine;
- message canonicalization;
- cryptographic composition;
- expiry semantics;
- key lifecycle;
- wallet UX and transaction confirmation;
- privacy leakage;
- denial-of-service resistance.
