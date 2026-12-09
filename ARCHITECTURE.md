# TPTP Architecture — Draft 0.1

## 1. System boundary

TPTP is an application/protocol-layer research concept. It does not replace the consensus or transaction-validation logic of a blockchain.

```text
Participant A wallet                         Participant B wallet
       |                                               |
       v                                               v
+---------------------+                       +---------------------+
| Request / Intent    |<---- authenticated -->| Request / Intent    |
| Builder             |       messages        | Validator            |
+---------------------+                       +---------------------+
       |                                               |
       +------------------+----------------------------+
                          |
                          v
                 +------------------+
                 | Session Manager  |
                 | ID / state / TTL |
                 +------------------+
                          |
                          v
                 +------------------+
                 | Secure Channel   |
                 | ephemeral keys  |
                 +------------------+
                          |
                          v
                 +------------------+
                 | Authorization    |
                 | exact intent     |
                 +------------------+
                          |
                          v
                 +------------------+
                 | Ledger Adapter   |
                 +------------------+
                          |
                          v
                 +------------------+
                 | Underlying       |
                 | Blockchain       |
                 +------------------+
```

This is conceptual, not an implementation diagram. The session manager may be distributed or local; introducing a central coordinator adds trust and availability assumptions.

## 2. Separation of concerns

| Concern | TPTP responsibility | Not solved by |
|---|---|---|
| Session expiry | Expire incomplete workflow state | Blockchain consensus |
| Message confidentiality | Secure channel | Hiding a public key |
| Participant authorization | Bind approval to intent | IP address reputation |
| On-chain signature security | Requires ledger-supported cryptography | Off-chain timeout |
| Public metadata | Minimize avoidable disclosure | Deleting local logs |
| Transaction cancellation | Ledger-specific mechanism | Session deletion |

## 3. Candidate state machine

```text
CREATED
  |
  v
PENDING_COUNTERPARTY
  |             \
  v              v
ACCEPTED       REJECTED
  |
  v
SESSION_ESTABLISHED
  |
  v
AWAITING_APPROVAL
  |          \
  v           v
AUTHORIZED   EXPIRED
  |
  v
SUBMITTED
  |
  v
CLOSED
```

Additional terminal states may include CANCELLED and FAILED. A submitted transaction is no longer controlled solely by the TPTP session.

## 4. Initial session policy

- Proposed default lifetime: 30 minutes.
- Expiry is measured from a clearly defined session creation event.
- Expired requests must not be revived or replayed.
- Any renewal creates a new, explicitly authorized session.
- The final specification must define clock-skew tolerance and trusted time assumptions.
- Session expiry does not erase blockchain data, remote copies, backups, or information previously observed by another party.

## 5. Authorization binding

A participant's approval should cover a canonical transaction-intent structure. At minimum, the structure should identify:

- protocol version;
- chain/network identifier;
- unique request identifier;
- asset identifier;
- amount;
- recipient;
- fee constraints where relevant;
- expiry;
- cryptographic suite identifier.

Canonical encoding and signature domain separation are mandatory design topics. The exact schema is not yet standardized.

## 6. Cryptographic suite policy

TPTP should use established cryptographic standards and secure protocol constructions. It must not define a home-grown cipher, key exchange, hash function, or signature algorithm.

Potential candidates for study:
- NIST ML-KEM for key establishment;
- NIST ML-DSA and SLH-DSA for digital signatures;
- established authenticated secure-channel protocols;
- carefully specified hybrid migration strategies.

Candidate selection is not a claim of completed integration or suitability for every blockchain.

## 7. Deployment models to evaluate

1. **Wallet-to-wallet:** direct authenticated communication between participants.
2. **Relay-assisted:** an untrusted or partially trusted message relay transports encrypted messages.
3. **Application service:** a service coordinates workflow state but cannot forge participant authorization.
4. **Ledger adapter:** a wallet or application translates an approved intent into the target ledger's transaction format.

Each model needs a separate trust analysis.
