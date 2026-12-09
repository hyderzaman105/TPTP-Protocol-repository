# TPTP: Time-bound Protected Transaction Protocol
## Founding Research Proposal and Technical Whitepaper

**Version:** 0.1.0-draft  
**Status:** Initial proposal for public technical review  
**Original concept initiator:** Hyder Zaman  
**Date:** 9 December 2026

---

## Abstract

Quantum computing may eventually threaten some widely deployed public-key cryptographic systems. Separately, public ledgers can expose transaction data and cryptographic material for long periods, while transaction workflows often involve temporary requests, approvals, and communication sessions.

The Time-bound Protected Transaction Protocol (TPTP) is an open research initiative exploring a layered architecture for digital transaction workflows. Its initial concept combines authenticated participant approval, short-lived sessions, expiration of incomplete requests, minimization of unnecessary information exposure, and integration with standardized post-quantum cryptography where supported by the underlying system.

The initial design uses a 30-minute default session lifetime as a configurable policy example. It does not assume that expiration can erase public blockchain data, revoke information already copied by observers, or make an exposed public key safe. Nor does it claim that a session layer alone can protect an underlying blockchain signature scheme from a cryptographically relevant quantum computer.

This document defines the motivation, goals, non-goals, design principles, candidate architecture, threat model, open questions, and research plan. It is a proposal, not a finished or audited protocol.

## 1. Motivation

Digital asset systems rely on cryptographic mechanisms for authentication, authorization, key establishment, and transaction verification. The prospect of future quantum computers capable of running relevant algorithms at scale has motivated migration planning toward post-quantum cryptography.

A second, distinct design opportunity concerns transaction workflows. Many applications create requests that should be valid only for a limited time. Temporary session credentials and incomplete approvals need not remain valid indefinitely. Better lifecycle management may reduce some operational risks, even though it does not change the mathematical security of the ledger's signature scheme.

TPTP investigates these ideas together while keeping their security properties separate.

## 2. Problem statement

TPTP studies four related problems:

1. **Long-lived authorization state:** transaction requests and temporary credentials may remain valid longer than necessary.
2. **Unnecessary exposure:** systems may reveal more transaction-related information than a workflow requires.
3. **Cryptographic transition:** systems need a path to adopt established post-quantum algorithms without inventing unreviewed primitives.
4. **Interoperability:** any additional transaction workflow must preserve the validation and consensus rules of the underlying ledger unless a separate network-specific upgrade is proposed and accepted.

## 3. Goals

TPTP aims to investigate whether a modular architecture can:

- authenticate participants and bind approvals to exact transaction details;
- create short-lived sessions for transaction preparation and approval;
- expire incomplete requests and erase locally held ephemeral session secrets where feasible;
- reduce avoidable disclosure of identifiers and metadata;
- support standardized, replaceable cryptographic suites;
- prevent replay, substitution, downgrade, and unauthorized session reuse;
- interoperate with different ledgers through explicit adapters;
- preserve the underlying ledger's independent transaction verification.

## 4. Non-goals

TPTP does not claim to:

- erase public blockchain history or information copied by third parties;
- hide all public keys or transaction metadata on transparent ledgers;
- prevent quantum attacks against a ledger that continues to accept vulnerable signatures;
- replace consensus, mining, validation, or wallet key management;
- guarantee transaction confirmation within 30 minutes;
- cancel an already broadcast transaction merely by expiring a session;
- provide anonymity or regulatory compliance by itself;
- introduce a new cryptographic algorithm.

## 5. Design principles

### 5.1 Security properties must be explicit

Each component must have a stated security objective and threat model. A session timeout is a lifecycle control, not a cryptographic primitive.

### 5.2 Minimize data, not merely its lifetime

Do not transmit or store information unless the workflow requires it. Expiration is useful but cannot reverse disclosure.

### 5.3 Bind authorization to transaction intent

Approvals must be cryptographically bound to a canonical representation of the transaction: network or chain identifier, asset, amount, recipient, fee policy where relevant, nonce or unique request identifier, and expiry. The exact fields depend on the target ledger.

### 5.4 Prefer standardized cryptography

The design should evaluate published standards such as NIST ML-KEM for key establishment and ML-DSA or SLH-DSA for signatures, where suitable. Algorithm selection, parameter sets, hybrid composition, encoding, and deployment constraints require expert review. TPTP must not create proprietary cryptographic primitives.

### 5.5 Fail safely

Expired, malformed, replayed, downgraded, or ambiguously authorized requests must be rejected. Failure must not silently fall back to weaker cryptography.

### 5.6 Preserve ledger guarantees

A TPTP session cannot override the rules of a blockchain. A ledger adapter must clearly state what is enforced off-chain and what is enforced on-chain.

## 6. Conceptual architecture

TPTP is divided into logical components:

1. **Participant authentication:** establishes the identity or key control required by the application. It must avoid assuming that a real-world identity is always needed.
2. **Request coordinator:** creates a unique request identifier and records the intended transaction parameters.
3. **Session manager:** tracks creation time, expiry, state transitions, and cancellation before broadcast.
4. **Secure channel:** protects messages in transit using an authenticated and appropriately selected cryptographic protocol.
5. **Authorization module:** obtains participant approval over the exact transaction intent.
6. **Ledger adapter:** converts the approved intent into a transaction supported by the target ledger.
7. **Audit and privacy module:** retains only necessary evidence and avoids logging secrets.

A future implementation may distribute these components among wallets, services, or participants. A centralized coordinator is not required by the concept and would introduce trust and availability risks if used.

## 7. Proposed lifecycle

A high-level workflow is:

1. Initiator creates a request with a unique identifier, transaction intent, and expiry.
2. Counterparty receives and validates the request.
3. Counterparty accepts, rejects, or requests changes.
4. Participants establish an authenticated session.
5. The transaction is constructed from canonical, agreed parameters.
6. Each required participant authorizes the same transaction intent.
7. The ledger adapter submits the signed transaction.
8. The session is closed; ephemeral session secrets are erased where feasible.
9. If the request expires before authorization and submission, it is marked expired and cannot be reused.

**Initial policy:** 30 minutes from session creation. The final specification must define clock source, maximum permitted clock skew, refresh rules, and whether the timer applies to the request, session, or both.

An already broadcast transaction is governed by the ledger. Expiring a TPTP session does not invalidate or revoke it.

## 8. Cryptographic considerations

TPTP must separate at least three cryptographic functions:

- **Transport/key establishment:** protects communication sessions. Candidate standards include ML-KEM and standardized secure-channel constructions.
- **Digital signatures:** authorize transaction intent and, where supported, ledger transactions. Candidate post-quantum standards include ML-DSA and SLH-DSA.
- **Underlying ledger signatures:** determine whether the blockchain itself is resistant to the relevant quantum attack. An off-chain TPTP session cannot repair a vulnerable on-chain signature scheme.

Hybrid cryptography may be evaluated during migration, but the composition must be formally specified. A hybrid design is not automatically secure simply because it combines two algorithms.

Public-key hiding is not a complete solution. If a key or signature is ultimately exposed and the underlying algorithm is quantum-vulnerable, an attacker may retain the information and attack it later. TPTP should therefore prioritize cryptographic migration and data minimization over claims of temporary secrecy.

## 9. Threat model

The initial threat model includes:

- passive network observation;
- active man-in-the-middle attacks;
- replay of requests or approvals;
- transaction parameter substitution;
- compromised or malicious participants;
- stolen session credentials;
- compromised endpoint or wallet software;
- malicious or unavailable session coordinators;
- metadata correlation;
- downgrade to weaker algorithms;
- future quantum attacks against vulnerable public-key cryptography.

The design must document attacker capabilities, trust assumptions, security objectives, and residual risks for each threat.

## 10. Security requirements for a future specification

A conforming implementation should be required to demonstrate:

- unique request identifiers and replay protection;
- cryptographic binding of approvals to canonical transaction data;
- explicit expiry semantics and rejection of expired requests;
- authenticated key establishment;
- secure secret generation, storage, rotation, and erasure practices;
- downgrade resistance and algorithm agility;
- clear separation between off-chain session state and on-chain transaction state;
- privacy-conscious logging;
- interoperable message encoding and error handling;
- documented recovery and failure behavior.

These are proposed requirements and need refinement before conformance can be assessed.

## 11. Open research questions

1. What exact transaction workflows benefit from a separate time-bound authorization layer?
2. Which information can be minimized without impairing ledger verification?
3. How should the protocol work when participants are offline?
4. How can transaction intent be represented canonically across different ledgers?
5. What is the appropriate timeout model under network delay and clock skew?
6. How should multi-signature, smart-contract, and custodial workflows be represented?
7. Which standardized PQC constructions are suitable for each target environment?
8. What are the bandwidth, storage, latency, and fee implications?
9. How can the system avoid creating a centralized point of failure?
10. Which components require on-chain changes, and which can remain application-layer features?

## 12. Evaluation plan

Before production use, a reference implementation should be evaluated for:

- protocol state-machine correctness;
- replay and substitution resistance;
- expiry and clock-skew edge cases;
- secure-channel configuration;
- cryptographic implementation correctness;
- denial-of-service and coordinator failure;
- privacy and metadata leakage;
- interoperability across independent implementations;
- performance and resource overhead;
- safe handling of cancellation and partially completed workflows.

Independent cryptographic review and security audits are prerequisites for any claim of security.

## 13. Relationship to existing standards and projects

TPTP should build on, not duplicate, existing work. Relevant research includes NIST post-quantum cryptography standards, IETF secure-channel and key-establishment standards, and ledger-specific proposal processes such as Bitcoin Improvement Proposals.

The project must identify precisely which gap it addresses and acknowledge prior art. It must not claim novelty merely because it combines known techniques.

## 14. Governance and licensing

The project is intended to be open and community-driven.

- Documentation: Creative Commons Attribution 4.0 International (CC BY 4.0).
- Reference implementation code: Apache License 2.0.
- Contributions: public review and documented authorship.
- Decisions: transparent technical discussion, with no single contributor claiming unilateral standards authority.
- Security reports: coordinated through the repository's private reporting process.

These licenses apply to project materials contributed under them and do not imply ownership of third-party standards or technologies.

## 15. Conclusion

TPTP proposes research into time-bound transaction workflows, reduced unnecessary information exposure, authenticated authorization, and integration with post-quantum cryptography.

Its central contribution at this stage is a research direction, not a proven security solution. The project invites cryptographers, blockchain engineers, privacy researchers, wallet developers, and standards communities to examine the assumptions, identify prior art, challenge the design, and help determine whether a useful interoperable protocol can be built.

**Protect the transaction. Minimize exposure. Authenticate every authorization. Prepare for the quantum future.**

---

## Founding attribution

**Hyder Zaman — Original Concept Initiator**

This attribution recognizes the initial concept and initiation of the TPTP research project. It does not imply that the initiator authored all technical content, independently invented the cryptographic primitives discussed, or has received endorsement from any standards body or blockchain community.
