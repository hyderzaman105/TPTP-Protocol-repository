# TPTP — Time-bound Protected Transaction Protocol

**An open research initiative exploring time-bound transaction sessions and post-quantum-ready digital transaction security.**

- **Project status:** Research proposal — not a deployed protocol
- **Version:** 0.1.0-draft
- **Original concept initiator:** Hyder Zaman
- **Development model:** Public, open-source research
- **Documentation license:** [CC BY 4.0](LICENSE-DOCS)
- **Code license:** [Apache License 2.0](LICENSE)

> **Important:** TPTP is an early research proposal. It has not been independently reviewed, formally specified, implemented, audited, or adopted by Bitcoin or any other blockchain. It is not currently a proven defence against quantum attacks. Do not use it to protect real funds.

## What is TPTP?

TPTP investigates whether a reusable security architecture can combine:

1. Authenticated buyer/seller or participant authorization.
2. Short-lived transaction sessions and ephemeral communication credentials.
3. Expiration of incomplete requests and temporary session state.
4. Reduced unnecessary exposure of transaction-related information.
5. Integration with established post-quantum cryptography (PQC).
6. Compatibility with the security and consensus rules of the underlying ledger.

The initial concept proposes a **30-minute default session lifetime**. This is a policy starting point for research, not a security guarantee and not a blockchain-wide transaction timeout.

## The key distinction

A session timeout can delete local temporary state, but it cannot erase information already published to a public blockchain or from copies made by observers. A session timeout also does not make a classical signature scheme quantum-resistant.

TPTP therefore treats time-bounding, privacy, transaction authorization, and post-quantum cryptography as separate security concerns that must be designed and tested independently.

## Current scope

The first research phase focuses on:
- a technology-neutral protocol model;
- threat modelling and security properties;
- lifecycle and message-flow design;
- evaluation of standardized cryptographic building blocks;
- a future test-only reference implementation.

TPTP does **not** currently define a Bitcoin consensus change, a new signature algorithm, a wallet standard, or a production transaction relay network.

## Repository map

```text
.
├── README.md
├── WHITEPAPER.md
├── ARCHITECTURE.md
├── THREAT-MODEL.md
├── ROADMAP.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── CONTRIBUTORS.md
├── LICENSE
├── LICENSE-DOCS
├── docs/
│   └── REFERENCES.md
└── spec/
    └── PROTOCOL-DRAFT.md
```

## How to participate

Please read the [whitepaper](WHITEPAPER.md), [architecture](ARCHITECTURE.md), and [threat model](THREAT-MODEL.md) before proposing changes.

We welcome:
- cryptographic analysis;
- protocol design criticism;
- privacy and metadata analysis;
- usability and wallet integration research;
- test vectors and prototype implementations;
- independent security reviews.

Open an issue for substantive design proposals. Do not post private keys, seed phrases, credentials, personal financial information, or exploitable details about live systems.

## Founding attribution

**Hyder Zaman is credited as the original concept initiator of TPTP.** This attribution recognizes the initial concept and project initiation; it does not imply that he authored every subsequent technical contribution or that the proposal has been validated by independent experts.

## Disclaimer

This repository is for research and educational discussion only. It is not financial, legal, or security advice. No production deployment or real-funds use is recommended. Cryptographic design requires expert review and careful implementation.
