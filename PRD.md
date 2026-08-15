# Product Requirements Document
## UPI Offline Mesh — Mesh-Routed Deferred Settlement

| Field | Value |
|---|---|
| **Document version** | 1.0 |
| **Status** | Implemented (demo scope) |
| **Owner** | Karan |
| **Repository** | `upi-offline-mesh` |
| **Component** | Backend + mesh simulator |
| **Last updated** | 2026-08-15 |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Goals and Non-Goals](#3-goals-and-non-goals)
4. [Personas and Actors](#4-personas-and-actors)
5. [Product Scope](#5-product-scope)
6. [System Overview](#6-system-overview)
7. [Data Model](#7-data-model)
8. [Flows — the complete set](#8-flows--the-complete-set)
9. [Functional Requirements](#9-functional-requirements)
10. [Non-Functional Requirements](#10-non-functional-requirements)
11. [Security Requirements](#11-security-requirements)
12. [API Contract](#12-api-contract)
13. [Acceptance Criteria](#13-acceptance-criteria)
14. [Known Limitations and Open Risks](#14-known-limitations-and-open-risks)
15. [Future Roadmap](#15-future-roadmap)
16. [Glossary](#16-glossary)

---

## 1. Executive Summary

**What it is:** a backend system that accepts UPI-style payment instructions which
travelled to it *without the sender ever having internet access*. The payment is
encrypted on the sender's device, hopped phone-to-phone over a Bluetooth-style
mesh network by strangers who cannot read it, and eventually uploaded to the
backend by whichever phone in the chain first regains connectivity.

**What this repository contains:** the server side of that system, plus a
software simulator of the mesh so the entire flow is demonstrable on one laptop
with no Bluetooth hardware.

**The three engineering claims this product makes, each independently verifiable
in the running demo:**

| # | Claim | Mechanism | Verified by |
|---|---|---|---|
| 1 | An untrusted carrier cannot read or alter a payment in transit | Hybrid RSA-OAEP + AES-256-GCM | `tamperedCiphertextIsRejected` |
| 2 | A payment delivered N times settles exactly once | Atomic compare-and-set on `SHA-256(ciphertext)` | `singlePacketDeliveredByThreeBridgesSettlesExactlyOnce` |
| 3 | A stale or replayed packet never reaches the ledger | `signedAt` freshness window + idempotency cache | Freshness check in `BridgeIngestionService` |

**Honest positioning:** this is **deferred settlement**, not real-time payment.
The receiver holds an IOU until a bridge node delivers the packet. Section 14
states exactly what that does and does not guarantee.

---

## 2. Problem Statement

### 2.1 The user situation

A person is in a basement, a rural dead zone, a stadium with congested cells, a
metro tunnel, or a power-cut area. They need to pay someone standing in front of
them. UPI requires both parties — and at minimum the payer — to reach NPCI
servers. With no connectivity, the payment simply cannot be initiated.

Existing mitigations and why they fall short:

| Existing approach | Limitation |
|---|---|
| Cash | Not always carried; no digital record; change-making friction |
| UPI Lite (on-device wallet) | Requires pre-funding while online; caps balance; still needs periodic connectivity |
| `*99#` USSD | Requires cellular signal (voice/SMS band), which is exactly what's missing in a basement |
| "Pay me later" trust | No record, no enforcement, no settlement guarantee |

### 2.2 The core technical problem

If the payer has no path to the internet, some **other** device must eventually
carry the instruction there. That other device belongs to a stranger. This
creates three problems that must all be solved simultaneously:

**P1 — Confidentiality and integrity through untrusted intermediaries.**
The stranger's phone is holding the payment. They must not be able to read the
amount, the parties, or the PIN. They must not be able to change the amount from
₹500 to ₹50,000 and have the server accept it.

**P2 — The duplicate storm.**
Mesh gossip is deliberately redundant — that redundancy is what makes delivery
likely. The consequence is that the *same* packet reaches many devices. If three
of them regain connectivity at the same moment and all upload, a naive server
debits the sender three times.

**P3 — Replay.**
An attacker who captures a valid ciphertext (by being one of the carriers) can
store it and re-submit it later. Without a defence, they can force repeated
debits from the sender's account.

This PRD specifies a system that solves all three.

---

## 3. Goals and Non-Goals

### 3.1 Goals

| ID | Goal | Success measure |
|---|---|---|
| G1 | Payment travels sender → backend with zero sender connectivity | Demo completes end-to-end with all sender-side devices marked offline |
| G2 | Intermediaries cannot read the payload | Ciphertext is opaque; only the server's private key decrypts |
| G3 | Intermediaries cannot tamper undetected | Any single-bit change causes `INVALID` on ingest |
| G4 | Exactly-once settlement under concurrent duplicate delivery | 3 concurrent identical deliveries → 1 `SETTLED`, 2 `DUPLICATE_DROPPED` |
| G5 | Replayed packets rejected | Stale `signedAt` → `INVALID / stale_packet` |
| G6 | Runnable by a reviewer with only a JDK | `mvnw spring-boot:run`, no DB, no Redis, no config |
| G7 | Every mechanism visible in a UI, not just logs | Dashboard shows mesh state, balances, ledger, outcomes |

### 3.2 Non-Goals (explicitly out of scope for this version)

| ID | Non-goal | Rationale |
|---|---|---|
| NG1 | Real Bluetooth Low Energy transport | Platform-restricted background BLE is a separate, large project. Simulated instead. |
| NG2 | Android/iOS client application | Server-side proof first; the sender logic is written so it ports directly. |
| NG3 | Integration with NPCI or a real bank core | Demo owns its own ledger. |
| NG4 | Offline proof-of-funds | Requires hardware-backed secure element. See §14, Risk R1. |
| NG5 | Bridge-node authentication | No mTLS in demo; specified in §15 roadmap. |
| NG6 | Multi-instance / distributed deployment | Idempotency is JVM-local; Redis swap specified in §15. |
| NG7 | Real UPI PIN verification | PIN is hashed and carried, never verified against a bank. |

---

## 4. Personas and Actors

| Actor | Description | What they can see | What they can do |
|---|---|---|---|
| **Sender (Alice)** | Has funds, has no connectivity, wants to pay | Her own payment in cleartext | Compose and sign a payment; hand it to the mesh |
| **Receiver (Bob)** | Standing in front of the sender | Sender's screen confirmation only | Accept an IOU; receive credit when settlement completes |
| **Carrier / Stranger node** | An uninvolved phone that relays packets | Outer routing fields only: `packetId`, `ttl`, `createdAt`. **Never the payload.** | Store packets, forward packets, decrement TTL |
| **Bridge node** | A carrier that regains internet | Same as a carrier | Everything a carrier does, plus upload to the backend |
| **Backend (this system)** | Holds the RSA private key and the ledger | Everything, after decryption | Decrypt, deduplicate, validate, settle |
| **Attacker** | A malicious carrier or network observer | Ciphertext and outer fields | Attempt tamper, replay, drop, rewrite outer fields |
| **Reviewer / Evaluator** | Person assessing this project | Dashboard, logs, tests, source | Drive the demo, run tests, inspect the DB |

---

## 5. Product Scope

### 5.1 In scope — delivered in this repository

- Hybrid encryption service (RSA-2048-OAEP-SHA256 + AES-256-GCM)
- Server RSA keypair lifecycle and public key distribution endpoint
- Mesh packet wire format
- Payment instruction payload format with nonce and timestamp
- Virtual device model and gossip protocol simulator
- Bridge upload simulation, executed in parallel to genuinely exercise concurrency
- Idempotency service with atomic claim and scheduled TTL eviction
- Ingestion pipeline: hash → claim → decrypt → freshness → settle
- Transactional settlement with optimistic locking and an append-only ledger
- Database-level unique constraint as a second idempotency layer
- REST API for both demo control and the production ingest path
- Interactive dashboard
- Test suite covering crypto round-trip, tamper rejection, and concurrent duplicates

### 5.2 Out of scope — deliberately not built

Real BLE, mobile clients, bank integration, bridge authentication, rate limiting,
distributed cache, persistent key storage, offline funds proof, receiver-side
confirmation channel.

---

## 6. System Overview

### 6.1 Layered architecture

```
┌────────────────────────────────────────────────────────────────────┐
│  PRESENTATION            dashboard.html  ·  DashboardController    │
├────────────────────────────────────────────────────────────────────┤
│  HTTP                    ApiController                             │
│                          /api/demo/*  /api/mesh/*  /api/bridge/*   │
├────────────────────────────────────────────────────────────────────┤
│  SIMULATION              DemoService (acts as sender phone)        │
│                          MeshSimulatorService · VirtualDevice      │
├────────────────────────────────────────────────────────────────────┤
│  INGESTION PIPELINE      BridgeIngestionService                    │
│                          IdempotencyService                        │
├────────────────────────────────────────────────────────────────────┤
│  CRYPTO                  HybridCryptoService · ServerKeyHolder     │
├────────────────────────────────────────────────────────────────────┤
│  SETTLEMENT              SettlementService  (@Transactional)       │
├────────────────────────────────────────────────────────────────────┤
│  PERSISTENCE             Account · Transaction · H2 in-memory      │
└────────────────────────────────────────────────────────────────────┘
```

### 6.2 The trust boundary

This is the single most important diagram in this document. Everything to the
left of the boundary is hostile territory; everything to the right is trusted.

```
        UNTRUSTED ZONE                    ║        TRUSTED ZONE
  (strangers' phones, the air)            ║      (this backend)
                                          ║
  Can see:                                ║   Holds:
    · packetId    (rewritable)            ║     · RSA private key
    · ttl         (rewritable)            ║     · the ledger
    · createdAt   (rewritable)            ║     · idempotency state
    · ciphertext  (opaque, tamper-evident)║
                                          ║   Can see, after decrypt:
  Cannot see:                             ║     · senderVpa, receiverVpa
    · sender, receiver, amount            ║     · amount, pinHash
    · pinHash, nonce, signedAt            ║     · nonce, signedAt
                                          ║
  Cannot do:                              ║
    · alter the payload undetected        ║
    · forge a payload                     ║
    · learn who paid whom                 ║
                                          ║
  CAN do (accepted risk):                 ║
    · drop the packet   → non-delivery    ║
    · delay the packet  → late settlement ║
    · rewrite outer fields → harmless,    ║
      server keys on ciphertext hash      ║
    · observe that traffic exists         ║
```

**Design principle derived from this boundary:** the server must never trust a
value that lives outside the ciphertext. This is why the idempotency key is
`SHA-256(ciphertext)` and not `packetId` — `packetId` is on the untrusted side of
the line.

---

## 7. Data Model

### 7.1 `MeshPacket` — the wire format

The unit that hops between phones. Transported as JSON.

| Field | Type | Trust | Purpose |
|---|---|---|---|
| `packetId` | String (UUID) | **Untrusted** | Local gossip dedup on devices only. Never used for server-side dedup. |
| `ttl` | int | **Untrusted** | Hop budget. Decremented per hop. Prevents infinite circulation. |
| `createdAt` | Long (epoch ms) | **Untrusted** | Informational. Real freshness comes from `signedAt` inside the ciphertext. |
| `ciphertext` | String (base64) | **Authenticated** | The encrypted `PaymentInstruction`. Tamper-evident. |

**Ciphertext binary layout** (before base64):

```
byte 0                    255 256      267 268                        N
  ├──────────────────────────┼───────────┼───────────────────────────────┤
  │  RSA-OAEP encrypted      │  GCM IV   │  AES-GCM ciphertext + tag     │
  │  AES-256 session key     │  (random) │  (payload + 16-byte auth tag) │
  │  256 bytes               │  12 bytes │  variable                     │
```

Minimum valid length: 256 + 12 + 16 = **284 bytes**. Anything shorter is rejected
before any cryptographic work is attempted.

### 7.2 `PaymentInstruction` — the encrypted payload

Only ever exists in cleartext on the sender's device and inside the backend.

| Field | Type | Purpose | Security role |
|---|---|---|---|
| `senderVpa` | String | Debit account | Confidential |
| `receiverVpa` | String | Credit account | Confidential |
| `amount` | BigDecimal | Value to move | Confidential; integrity-critical |
| `pinHash` | String | SHA-256 of the UPI PIN | Placeholder for bank-side verification |
| `nonce` | String (UUID) | Uniqueness per payment intent | **Distinguishes two legitimate identical payments** |
| `signedAt` | Long (epoch ms) | When the sender signed | **Replay defence — freshness window** |

**Why the nonce is load-bearing:** Alice pays Bob ₹100 twice in the same minute.
Without a nonce the two plaintexts would be identical. With it, the plaintexts
differ, so the two ciphertexts differ, so the two hashes differ, so both settle
correctly. Meanwhile a *replay* of one specific packet is a byte-identical copy,
so its hash matches and it is dropped. The nonce is what separates "legitimately
repeated" from "maliciously replayed."

### 7.3 `Account` — persisted entity

Table `accounts`.

| Column | Type | Constraint | Purpose |
|---|---|---|---|
| `vpa` | String | **PK** | Virtual Payment Address, e.g. `alice@demo` |
| `holderName` | String | NOT NULL | Display name |
| `balance` | BigDecimal(19,2) | NOT NULL | Current balance. `BigDecimal` — never floating point for money. |
| `version` | Long | `@Version` | **Optimistic lock.** Concurrent writes to the same row fail rather than silently losing an update. |

**Seed data** (created on startup only when the table is empty):

| VPA | Holder | Opening balance |
|---|---|---|
| `alice@demo` | Alice | ₹5000.00 |
| `bob@demo` | Bob | ₹1000.00 |
| `carol@demo` | Carol | ₹2500.00 |
| `dave@demo` | Dave | ₹500.00 |

### 7.4 `Transaction` — the append-only ledger

Table `transactions`. Written once, never updated.

| Column | Type | Constraint | Purpose |
|---|---|---|---|
| `id` | Long | PK, identity | Surrogate key |
| `packetHash` | String(64) | **UNIQUE**, NOT NULL | SHA-256 hex of the ciphertext. **Second idempotency layer, enforced by the database.** |
| `senderVpa` | String | NOT NULL | Debited party |
| `receiverVpa` | String | NOT NULL | Credited party |
| `amount` | BigDecimal(19,2) | NOT NULL | Value moved |
| `signedAt` | Instant | NOT NULL | When the sender signed, offline |
| `settledAt` | Instant | NOT NULL | When the backend processed it |
| `bridgeNodeId` | String | NOT NULL | Which node delivered it — attribution and abuse tracing |
| `hopCount` | int | NOT NULL | Distance travelled through the mesh |
| `status` | enum | NOT NULL | `SETTLED` \| `REJECTED` |

**Why `REJECTED` rows are written rather than discarded:** an insufficient-funds
outcome is a real business event. The receiver is owed an explanation, and the
pattern of rejections is the primary signal for detecting attempted offline
double-spend (see §14, R2).

**The `signedAt` / `settledAt` gap** is the defining property of this product. It
is the duration for which the receiver held an unsettled IOU, and it is the
number to monitor in any real deployment.

### 7.5 In-memory state (not persisted)

| Structure | Owner | Contents | Lifecycle |
|---|---|---|---|
| `seen` map | `IdempotencyService` | `packetHash → claim Instant` | Evicted after TTL (default 24h) by a scheduled task every 60s |
| `devices` map | `MeshSimulatorService` | `deviceId → VirtualDevice` | Seeded at construction; packets cleared on reset |
| `heldPackets` map | `VirtualDevice` | `packetId → MeshPacket` | Per-device packet store |
| RSA `KeyPair` | `ServerKeyHolder` | 2048-bit keypair | **Regenerated on every startup** — see §14, R5 |

---

## 8. Flows — the complete set

Every flow in the system, specified end to end. Each includes trigger,
preconditions, numbered steps, outcomes, and failure branches.

---

### Flow 1 — System startup and initialisation

**Trigger:** `mvnw spring-boot:run`
**Actor:** operator

| Step | Component | Action |
|---|---|---|
| 1 | `UpiMeshApplication` | Spring Boot context boots |
| 2 | `ServerKeyHolder.init()` | `@PostConstruct` generates a fresh RSA-2048 keypair; logs the public key fingerprint |
| 3 | JPA / Hibernate | `ddl-auto=create-drop` creates `accounts` and `transactions` in H2, including the unique index on `packetHash` |
| 4 | `DemoService.seedAccounts()` | `@PostConstruct`; if `accounts.count() == 0`, inserts the four demo accounts |
| 5 | `MeshSimulatorService` constructor | Seeds five virtual devices: `phone-alice`, `phone-stranger1..3` (all offline), `phone-bridge` (`hasInternet = true`) |
| 6 | `AppConfig` | `@EnableScheduling` activates, arming the idempotency eviction task |
| 7 | Tomcat | Listens on `:8080` |

**Postcondition:** server ready; mesh empty; four accounts funded; idempotency
cache empty.

**Critical consequence of step 2:** because the keypair is new, any ciphertext
produced by a previous run of the server is undecryptable. Packets do not survive
a restart. Accepted for the demo; see §14, R5.

---

### Flow 2 — Public key distribution

**Trigger:** `GET /api/server-key`
**Actor:** a sender device, while it still has connectivity

| Step | Action |
|---|---|
| 1 | Client requests the server's public key |
| 2 | `ServerKeyHolder.getPublicKeyBase64()` returns the X.509-encoded public key, base64'd |
| 3 | Response includes the algorithm identifier and a description of the hybrid scheme |
| 4 | Client caches the key locally for use while offline |

**Why this flow exists:** the sender must already hold the server's public key
*before* going offline. This is the one step that genuinely requires prior
connectivity, and it is a one-time provisioning step, not a per-payment step.

**Response:**
```json
{
  "publicKey": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8A...",
  "algorithm": "RSA-2048 / OAEP-SHA256",
  "hybridScheme": "RSA-OAEP encrypts an AES-256-GCM session key"
}
```

---

### Flow 3 — Payment composition and encryption (the sender phone)

**Trigger:** `POST /api/demo/send`
**Actor:** sender, via the dashboard
**Precondition:** sender holds the server's public key

In production this entire flow runs **on the phone**, fully offline. In the demo
the server executes it on the sender's behalf via `DemoService.createPacket()`.

| Step | Component | Action |
|---|---|---|
| 1 | `ApiController.demoSend` | Accepts `senderVpa`, `receiverVpa`, `amount`, `pin`, optional `ttl` (default 5), optional `startDevice` (default `phone-alice`) |
| 2 | `DemoService` | Computes `pinHash = SHA-256(pin)` |
| 3 | `DemoService` | Generates a fresh `nonce` (UUID v4) |
| 4 | `DemoService` | Stamps `signedAt = now()` in epoch millis |
| 5 | `DemoService` | Assembles the `PaymentInstruction` |
| 6 | `HybridCryptoService.encrypt` | Serialises the instruction to JSON bytes |
| 7 | | Generates a **fresh AES-256 key for this packet only** |
| 8 | | Generates a **random 12-byte IV** from `SecureRandom` |
| 9 | | AES-256-GCM encrypts the JSON, producing ciphertext plus a 128-bit auth tag |
| 10 | | RSA-OAEP-SHA256 encrypts *only the 32-byte AES key* using the server's public key → 256 bytes |
| 11 | | Concatenates `[RSA key blob][IV][AES ciphertext+tag]` and base64-encodes |
| 12 | `DemoService` | Wraps the result in a `MeshPacket` with a new `packetId`, the requested `ttl`, and `createdAt = now()` |
| 13 | `MeshSimulatorService.inject` | Hands the packet to the start device |

**Outcome:** `phone-alice` holds 1 packet. Response returns the `packetId`, a
64-character preview of the ciphertext, the TTL, and the injection point.

**Why hybrid rather than plain RSA:** RSA-2048 with OAEP-SHA256 padding can
encrypt at most 190 bytes. The JSON payload exceeds that once VPAs and UUIDs are
included, and a production payload carrying a device certificate would exceed it
by far. The hybrid construction removes the size ceiling entirely while keeping
RSA's public-key property. This is the same construction used by TLS and PGP.

**Why GCM specifically:** GCM is *authenticated* encryption. The 128-bit tag is
computed over the ciphertext, so any modification — a single flipped bit anywhere
— causes tag verification to fail and decryption to throw. Confidentiality alone
(e.g. AES-CBC) would leave the server open to being fed altered data. Both
properties are required here; GCM provides both in one pass.

**Failure branches:**

| Condition | Result |
|---|---|
| Unknown `startDevice` | `IllegalArgumentException("Unknown device: …")` |
| Malformed request body | HTTP 400 from Spring |

---

### Flow 4 — Mesh gossip propagation

**Trigger:** `POST /api/mesh/gossip`
**Actor:** the passage of time; simulated by a button
**Precondition:** at least one device holds a packet

Models what happens organically as people move past one another.

| Step | Action |
|---|---|
| 1 | Snapshot every device's held packets **at the start of the round** |
| 2 | For each source device, for each snapshotted packet: |
| 3 | — Skip the packet if `ttl <= 0` (hop budget exhausted; it stays put but stops spreading) |
| 4 | — For every other device in range (all devices, in this simulator): |
| 5 | — — Skip if the destination already holds this `packetId` |
| 6 | — — Create a **copy** with `ttl - 1`, preserving `packetId`, `createdAt`, and the **byte-identical ciphertext** |
| 7 | — — Destination stores the copy via `putIfAbsent` keyed on `packetId` |
| 8 | Increment the transfer counter; return counts per device |

**Why the snapshot in step 1 matters:** without it, a packet injected at
`phone-alice` would propagate through all five devices within a *single* round,
because each device would immediately re-share what it just received. The
snapshot makes each round represent one genuine hop, which is what makes the TTL
decrement meaningful.

**Observed behaviour with the default 5-device seed and TTL 5:**

| Round | Devices holding the packet | TTL on newly received copies | Transfers |
|---|---|---|---|
| 0 (after inject) | 1 (`phone-alice`) | 5 | — |
| 1 | 5 (all) | 4 | 4 |
| 2 | 5 (all) | 4 | 0 — everyone already holds this `packetId` |

**This is a genuinely important property to state plainly:** the second gossip
round produces **zero transfers**, because the `holds(packetId)` guard prevents
re-delivery to devices that already have the packet. TTL on already-held copies
does not decrease further. Running gossip repeatedly is idempotent once the mesh
is saturated. The README's demo script says to click gossip twice — the second
click is pedagogically useful (it shows saturation) but changes no state.

**Failure branches:**

| Condition | Result |
|---|---|
| No packets in the mesh | 0 transfers; all counts remain 0. Not an error. |
| All packets at TTL 0 | 0 transfers. Packets are stranded and can never reach a bridge. |

**Design note — the TTL trade-off.** TTL is a hop budget that stops packets
circulating forever. Set it too low and packets die before reaching a bridge; too
high and the mesh carries stale traffic indefinitely. The default of 5 is
arbitrary and appropriate only for a 5-device mesh. Real deployments would need
this tuned against measured mesh density.

---

### Flow 5 — Bridge upload (the connectivity moment)

**Trigger:** `POST /api/mesh/flush`
**Actor:** a carrier who walks outside and regains signal
**Precondition:** at least one device with `hasInternet = true` holds a packet

| Step | Component | Action |
|---|---|---|
| 1 | `MeshSimulatorService.collectBridgeUploads()` | Scans every device; for each with `hasInternet = true`, emits one `BridgeUpload(deviceId, packet)` per held packet |
| 2 | `ApiController.meshFlush` | Executes all uploads through `parallelStream()` — **deliberately concurrent, to genuinely exercise the idempotency race rather than simulate it** |
| 3 | Each upload | Calls `BridgeIngestionService.ingest(packet, bridgeNodeId, hopCount)` where `hopCount = 5 - packet.ttl` |
| 4 | Results collected | Guarded by a `synchronized` block, since `ArrayList` is not thread-safe |
| 5 | Response | `uploadsAttempted` plus a per-upload result array |

**Outcome per upload:** one of `SETTLED`, `DUPLICATE_DROPPED`, or `INVALID`.

**Note on hop count derivation:** `hopCount = 5 - ttl` assumes the packet was
created with TTL exactly 5. A packet injected with a custom TTL reports a
misleading hop count. This is a cosmetic metric, not a correctness input.

**Default-seed caveat, stated plainly:** the seeded mesh has exactly **one**
bridge (`phone-bridge`), so a default flush performs exactly one upload and
demonstrates settlement but **not** the duplicate storm. To observe concurrent
duplicates you must either add more `hasInternet = true` devices to
`seedDefaultDevices()`, or run `IdempotencyConcurrencyTest`, which forces three
simultaneous deliveries directly.

---

### Flow 6 — Ingestion pipeline (the heart of the system)

**Trigger:** `POST /api/bridge/ingest` — the production endpoint
**Actor:** any bridge node, real or simulated
**Component:** `BridgeIngestionService.ingest()`

The ordering of these five stages is a security decision, not an implementation
convenience. Each stage is justified below.

```
   inbound MeshPacket
          │
          ▼
  ┌───────────────────────────────────────────────────┐
  │ STAGE 1 — Hash the ciphertext                     │
  │   packetHash = SHA-256(ciphertext string)         │
  └───────────────────────┬───────────────────────────┘
                          ▼
  ┌───────────────────────────────────────────────────┐
  │ STAGE 2 — Claim the hash (ATOMIC)                 │
  │   seen.putIfAbsent(hash, now) == null ?           │
  └──────────┬────────────────────────────┬───────────┘
             │ false                      │ true
             ▼                            ▼
     DUPLICATE_DROPPED         ┌──────────────────────────────┐
     (zero further work)       │ STAGE 3 — Decrypt            │
                               │   RSA-OAEP unwrap AES key    │
                               │   AES-GCM decrypt + verify   │
                               └──────┬──────────────┬────────┘
                                      │ throws       │ ok
                                      ▼              ▼
                            INVALID              ┌─────────────────────┐
                            decryption_failed    │ STAGE 4 — Freshness │
                                                 │  age > 24h ?        │
                                                 │  age < -300s ?      │
                                                 └───┬────────┬────────┘
                                                     │ fail   │ pass
                                                     ▼        ▼
                                       INVALID            ┌──────────────┐
                                       stale_packet /     │ STAGE 5      │
                                       future_dated       │ Settle       │
                                                          └──────────────┘
```

#### Stage 1 — Hash the ciphertext

```java
String packetHash = crypto.hashCiphertext(packet.getCiphertext());
```

SHA-256 over the base64 ciphertext string, rendered as 64 lowercase hex
characters.

**Why the ciphertext and not `packetId`?** `packetId` sits outside the
authenticated envelope. A malicious carrier can rewrite it freely. Two copies of
one payment carrying different `packetId`s would then bypass deduplication and
double-debit the sender. The ciphertext cannot be altered without breaking the
GCM tag, which makes it the only field on the wire that is safe to key on.

**Why the ciphertext and not the decrypted payload?** Decryption costs an RSA
private-key operation, which is orders of magnitude more expensive than SHA-256.
Deduplicating first means a duplicate storm — potentially dozens of copies —
consumes one hash each rather than one RSA operation each. This is the difference
between a redundant mesh being a feature and being a denial-of-service vector.

**Why identical deliveries produce identical hashes:** encryption itself is
*not* deterministic — every call to `encrypt()` generates a fresh AES key and a
random IV, so encrypting the same instruction twice yields different ciphertexts.
Identical hashes arise because the mesh **copies the ciphertext string
byte-for-byte** as it propagates (`gossipOnce` carries `pkt.getCiphertext()`
across unchanged). Every copy of one packet is literally the same bytes, so every
copy hashes identically. A replay is likewise a byte-identical copy. Two
*separate* payments, even with identical fields, encrypt to different bytes and
therefore hash differently — which is exactly the behaviour required.

#### Stage 2 — Idempotency claim

```java
Instant prev = seen.putIfAbsent(packetHash, now);
return prev == null;   // true = first claimer
```

`ConcurrentHashMap.putIfAbsent` is atomic. If 100 threads call it in the same
nanosecond, exactly one receives `null`. Only that thread proceeds; every other
returns `DUPLICATE_DROPPED` immediately, before any decryption or database access.

This single line is the answer to problem **P2**. It is placed first — before
decryption, before validation, before the database — precisely because a duplicate
should cost as close to nothing as possible.

**Production equivalent:** `SET <hash> 1 NX EX 86400` in Redis. Identical
semantics, distributed across replicas.

**Known trade-off, stated explicitly:** the claim is made *before* the packet is
validated. If a packet is claimed and then fails decryption or freshness, its
hash remains claimed for the full TTL. A retry of that same packet returns
`DUPLICATE_DROPPED` rather than the original `INVALID` reason. For a tampered
packet this is desirable — a retry adds nothing. For a genuine packet that failed
for a transient reason, it means no second chance within the window. Releasing the
claim on failure would be the alternative, but it reopens the race that this
ordering is designed to close. The current ordering favours safety over
retryability. See §15, F3.

#### Stage 3 — Decryption

Reverses Flow 3, steps 6–11: split the blob, RSA-decrypt the AES key, AES-GCM
decrypt while verifying the tag, deserialise JSON.

**Every failure mode collapses to `INVALID / decryption_failed`:**

| Cause | Detected by |
|---|---|
| Ciphertext shorter than 284 bytes | Explicit length guard |
| Any bit flipped in the payload | GCM tag mismatch |
| Any bit flipped in the IV | GCM tag mismatch |
| Any bit flipped in the RSA key blob | OAEP padding check |
| Encrypted for a different server key | OAEP padding check |
| Valid decryption but malformed JSON | Jackson deserialisation |
| Non-base64 input | Base64 decoder |

This is stage 3 answering problem **P1**. The server cannot be induced to act on
data an intermediary altered.

#### Stage 4 — Freshness validation

```java
long ageSeconds = (Instant.now().toEpochMilli() - instruction.getSignedAt()) / 1000;
if (ageSeconds > maxAgeSeconds) return invalid(hash, "stale_packet");   // default 86400
if (ageSeconds < -300)          return invalid(hash, "future_dated");   // clock skew tolerance
```

| Check | Bound | Reason |
|---|---|---|
| Upper | 24 hours | Bounds the replay window. A ciphertext captured long ago becomes worthless once the window passes. |
| Lower | −300 seconds | Tolerates modest sender clock skew while rejecting implausibly future-dated packets. |

`signedAt` lives **inside** the ciphertext, so an attacker cannot extend a
packet's life by editing it — doing so breaks the GCM tag and the packet fails at
stage 3 instead.

This is stage 4 answering problem **P3**, working together with stage 2: the
freshness window bounds *how long* a replay is even theoretically viable, and the
idempotency cache — configured with the same 24-hour TTL — blocks every replay
*within* that window. The two windows are deliberately equal, which closes the
gap: a packet can never be simultaneously fresh enough to accept and forgotten by
the cache.

#### Stage 5 — Settlement

Delegates to `SettlementService.settle()` — see Flow 7.

**Outcomes:**

| Outcome | `reason` | `transactionId` | Meaning |
|---|---|---|---|
| `SETTLED` | `null` | present | Ledger updated, money moved |
| `REJECTED` | `insufficient_funds` | present | Valid packet, but the sender lacked funds. Ledger row written, no money moved. |
| `DUPLICATE_DROPPED` | `null` | `null` | Already seen |
| `INVALID` | `decryption_failed` | `null` | Tampered, corrupt, or wrong key |
| `INVALID` | `stale_packet` | `null` | Older than the freshness window |
| `INVALID` | `future_dated` | `null` | More than 5 minutes in the future |
| `INVALID` | `internal_error: …` | `null` | Unexpected exception — includes settlement failures such as unknown VPA |

---

### Flow 7 — Settlement transaction

**Trigger:** stage 5 of Flow 6
**Component:** `SettlementService.settle()`, annotated `@Transactional`

| Step | Action | Failure branch |
|---|---|---|
| 1 | Load sender by VPA | Not found → `IllegalArgumentException` → surfaces as `INVALID / internal_error` |
| 2 | Load receiver by VPA | Not found → same |
| 3 | Assert `amount > 0` | Non-positive → `IllegalArgumentException` → same |
| 4 | Compare sender balance to amount | Insufficient → **Flow 8** (`REJECTED` ledger row) |
| 5 | Debit sender | |
| 6 | Credit receiver | |
| 7 | Save both accounts | Version conflict → `OptimisticLockException`, transaction rolls back |
| 8 | Insert `Transaction` with `status = SETTLED` | Unique-constraint violation on `packetHash` → rollback |
| 9 | Log the settlement | |

**Atomicity:** the whole method runs in one database transaction. Debit and
credit either both commit or both roll back. Money cannot be destroyed or created
by a partial failure.

**Three independent layers of protection against double-settlement:**

| Layer | Mechanism | Catches |
|---|---|---|
| 1 | `IdempotencyService.claim` | Every duplicate, in the normal path |
| 2 | `@Version` optimistic locking on `Account` | Concurrent writes to the same account row from any source |
| 3 | `UNIQUE(packetHash)` on `transactions` | Duplicate settlement, even if layers 1 and 2 both failed |

Layer 1 is expected to catch everything. Layers 2 and 3 exist because "expected"
is not "guaranteed" — layer 1 is in-memory and process-local, so a restart or a
future multi-instance deployment could bypass it. Layer 3 is the one that still
holds when the cache is gone entirely.

---

### Flow 8 — Insufficient-funds rejection

**Trigger:** step 4 of Flow 7 finds `balance < amount`

| Step | Action |
|---|---|
| 1 | Log a warning naming the account, the balance, and the attempted amount |
| 2 | Build a `Transaction` with the same fields as a settlement |
| 3 | Set `status = REJECTED` |
| 4 | Persist it |
| 5 | Return it — `IngestResult.settled()` inspects `tx.getStatus()` and emits `outcome = "REJECTED"` with reason `insufficient_funds` |

**The outcome mirrors the ledger.** `IngestResult.settled()` branches on the
transaction's status rather than assuming any non-null `Transaction` means
success, so a caller reading only `outcome` can never conclude the money moved
when it did not. The `transactionId` is still returned — a `REJECTED` row is a
real, referenceable business record.

**`REJECTED` is distinct from `INVALID`.** `REJECTED` means the packet was
entirely valid — correctly encrypted, fresh, untampered — and the ledger recorded
a failed attempt. `INVALID` means the packet itself was unusable and nothing was
written. Conflating them would hide double-spend evidence (§14, R2) inside
ordinary crypto noise.

**Product consequence:** this is the moment the receiver's IOU fails. The receiver
believed they were paid; they were not. In the demo this is only a ledger row. In
production it demands an out-of-band notification path to both parties — which
does not exist here, and is the single largest product gap. See §14, R1.

---

### Flow 9 — Tamper detection

**Trigger:** a modified packet arrives at `/api/bridge/ingest`
**Threat actor:** a malicious carrier

| Step | Action |
|---|---|
| 1 | Attacker alters one byte of the base64 ciphertext, intending to change the amount |
| 2 | Packet propagates and is uploaded |
| 3 | Stage 1 hashes it — the hash **differs** from the original packet's hash |
| 4 | Stage 2 claim **succeeds** (this hash is new) |
| 5 | Stage 3 decryption throws — GCM tag verification fails |
| 6 | Result: `INVALID / decryption_failed`. Nothing touches the ledger. |

**Why the attack fails at a deeper level:** the attacker cannot produce a
ciphertext that decrypts to a *chosen* payload, because doing so requires the
AES session key — which is sealed under the server's RSA public key and
recoverable only with the private key. The attacker's only options are to corrupt
the packet (detected here), drop it (denial of service, accepted), or delay it
(bounded by the freshness window).

**Important nuance about step 4:** a tampered packet occupies a *different* hash
slot from the original. It does **not** consume the legitimate packet's
idempotency claim. The genuine packet still settles normally when it arrives.
Tampering degrades to a drop, not a poisoning attack.

**Verified by:** `tamperedCiphertextIsRejected`.

---

### Flow 10 — Concurrent duplicate delivery (the headline flow)

**Trigger:** N bridges upload the same packet simultaneously
**Verified by:** `singlePacketDeliveredByThreeBridgesSettlesExactlyOnce`

```
   bridge-0 ──┐
   bridge-1 ──┼──▶  same ciphertext, same instant
   bridge-2 ──┘
                        │
                        ▼
              SHA-256 → identical hash on all three threads
                        │
                        ▼
              seen.putIfAbsent(hash, now)   ← ATOMIC
                    ╱        │        ╲
             returns null  returns   returns
              (1 thread)   Instant   Instant
                    │      (2 threads, in any order)
                    ▼             ▼
              decrypt →      DUPLICATE_DROPPED
              freshness →    zero work performed
              settle
                    │
                    ▼
              1 debit, 1 credit, 1 ledger row
```

**Test structure:** three threads all block on a `CountDownLatch`, released
together to maximise genuine contention rather than accidental serialisation.

**Assertions:** exactly 1 `SETTLED`; exactly 2 `DUPLICATE_DROPPED`; sender debited
by exactly the amount once; receiver credited by exactly the amount once.

**Why this generalises:** `putIfAbsent` guarantees single-winner semantics for any
N. Three is simply enough to demonstrate it.

---

### Flow 11 — Replay attack

**Trigger:** an attacker re-submits a previously captured, still-valid ciphertext

| Case | Timing | Stage reached | Outcome |
|---|---|---|---|
| A | Within the 24h idempotency TTL | Stage 2 | `DUPLICATE_DROPPED` — the hash is already claimed |
| B | After 24h — cache evicted, but `signedAt` now exceeds the freshness window | Stage 4 | `INVALID / stale_packet` |
| C | Cache cleared by restart, packet still fresh | Stage 4, then 5 | **Would settle a second time**, but the ciphertext is undecryptable after restart because the RSA keypair is regenerated → `INVALID / decryption_failed` |

Cases A and B are the designed defence. Case C is protected only incidentally, by
the key regeneration described in Flow 1. A production deployment with persistent
keys and a persistent Redis cache closes it properly; a production deployment with
persistent keys and a *lost* cache would be genuinely vulnerable for the remainder
of the freshness window. The database unique index on `packetHash` is the final
backstop in that scenario.

---

### Flow 12 — Mesh reset

**Trigger:** `POST /api/mesh/reset`
**Actor:** demo operator, between scenarios

| Step | Action |
|---|---|
| 1 | `MeshSimulatorService.resetMesh()` clears every device's held packets |
| 2 | `IdempotencyService.clear()` empties the `seen` map |

**Explicitly not cleared:** account balances and the transaction ledger persist.
Resetting the mesh does not unwind settled money — which is correct, since a
settled payment is final.

**Consequence worth knowing during a demo:** clearing the idempotency cache means
a packet already settled could, if re-injected, settle again. This is a demo
affordance, not a production behaviour.

---

### Flow 13 — Idempotency cache eviction

**Trigger:** `@Scheduled(fixedDelay = 60_000)` — every 60 seconds
**Component:** `IdempotencyService.evictExpired()`

| Step | Action |
|---|---|
| 1 | Compute `cutoff = now − ttlSeconds` (default 86400) |
| 2 | Remove every entry whose claim instant precedes the cutoff |

**Purpose:** bounds memory. Without eviction the map grows without limit for the
process lifetime.

**Correctness dependency:** eviction TTL must be **greater than or equal to** the
freshness window. If entries were evicted sooner, a packet could be forgotten by
the cache while still passing the freshness check — reopening replay case C. Both
default to 86400 seconds. **Changing one without the other is a security
regression**, and the two properties should be changed together:

```properties
upi.mesh.idempotency-ttl-seconds=86400   # must be >= packet-max-age-seconds
upi.mesh.packet-max-age-seconds=86400
```

---

### Flow 14 — Dashboard observation

**Trigger:** operator loads `http://localhost:8080`
**Polling endpoints:** `/api/mesh/state`, `/api/accounts`, `/api/transactions`

| Panel | Source | Shows |
|---|---|---|
| Mesh state | `/api/mesh/state` | Each device: id, internet flag, packet count, truncated packet ids; plus current idempotency cache size |
| Account balances | `/api/accounts` | Every VPA, holder, live balance |
| Transaction ledger | `/api/transactions` | Last 20 rows, newest first, including `REJECTED` |
| Action results | Endpoint responses | Per-upload outcome, reason, transaction id |

**Purpose:** make every mechanism directly observable. A reviewer should be able
to see idempotency working without reading a log file.

---

### Flow 15 — Direct database inspection

**Trigger:** operator opens `http://localhost:8080/h2-console`

| Field | Value |
|---|---|
| JDBC URL | `jdbc:h2:mem:upimesh` |
| Username | `sa` |
| Password | *(empty)* |

Useful queries:

```sql
SELECT * FROM transactions ORDER BY id DESC;
SELECT status, COUNT(*), SUM(amount) FROM transactions GROUP BY status;
SELECT * FROM accounts;
```

**Production note:** the H2 console is an unauthenticated database browser. It is
acceptable only because the database is in-memory, seeded with fictional data, and
bound to localhost. It must be disabled in any real deployment.

---

## 9. Functional Requirements

Requirements use EARS phrasing. All are implemented unless marked otherwise.

### Encryption

| ID | Requirement |
|---|---|
| FR-1 | When a sender composes a payment, the system shall generate a unique nonce for that payment. |
| FR-2 | When a sender composes a payment, the system shall record `signedAt` as the current epoch time. |
| FR-3 | When encrypting, the system shall generate a fresh AES-256 key per packet. |
| FR-4 | When encrypting, the system shall generate a cryptographically random 12-byte IV per packet. |
| FR-5 | The system shall encrypt the payload with AES-256-GCM using a 128-bit authentication tag. |
| FR-6 | The system shall encrypt the AES session key with RSA-2048 using OAEP-SHA256 padding. |
| FR-7 | The system shall transmit the ciphertext as base64 of `[RSA key][IV][AES ciphertext+tag]`. |
| FR-8 | The system shall never transmit the payment payload in cleartext outside the trusted zone. |

### Mesh

| ID | Requirement |
|---|---|
| FR-9 | The system shall assign each packet a TTL representing its remaining hop budget. |
| FR-10 | When a packet is forwarded, the system shall decrement the TTL of the forwarded copy by one. |
| FR-11 | When a packet's TTL reaches zero, the system shall not forward it further. |
| FR-12 | When a device already holds a packet id, the system shall not deliver another copy to it. |
| FR-13 | When forwarding, the system shall preserve the ciphertext byte-for-byte. |
| FR-14 | The system shall permit only devices flagged `hasInternet` to upload to the backend. |

### Ingestion

| ID | Requirement |
|---|---|
| FR-15 | On receiving a packet, the system shall compute the idempotency key as SHA-256 of the ciphertext. |
| FR-16 | The system shall attempt the idempotency claim before performing any decryption. |
| FR-17 | When the claim fails, the system shall return `DUPLICATE_DROPPED` and perform no further processing. |
| FR-18 | The claim operation shall be atomic under concurrent access. |
| FR-19 | When decryption fails for any reason, the system shall return `INVALID` with reason `decryption_failed`. |
| FR-20 | When `signedAt` is older than the configured window, the system shall return `INVALID` with reason `stale_packet`. |
| FR-21 | When `signedAt` is more than 300 seconds in the future, the system shall return `INVALID` with reason `future_dated`. |
| FR-22 | The system shall never expose decrypted payload contents in an API response. |

### Settlement

| ID | Requirement |
|---|---|
| FR-23 | The system shall perform debit, credit, and ledger insert within a single database transaction. |
| FR-24 | When the sender's balance is below the amount, the system shall write a `REJECTED` ledger row and move no money. |
| FR-24a | When settlement is refused for business reasons, the system shall return an outcome matching the ledger status, never `SETTLED`. |
| FR-25 | When the amount is not positive, the system shall reject the instruction. |
| FR-26 | When either VPA is unknown, the system shall reject the instruction. |
| FR-27 | The system shall enforce a unique constraint on `packetHash` in the ledger. |
| FR-28 | The system shall apply optimistic locking to account rows. |
| FR-29 | The system shall record `bridgeNodeId` and `hopCount` on every ledger row. |
| FR-30 | The system shall represent all monetary values as `BigDecimal`, never floating point. |

### Observability and operations

| ID | Requirement |
|---|---|
| FR-31 | The system shall expose current mesh state including per-device packet counts. |
| FR-32 | The system shall expose current account balances. |
| FR-33 | The system shall expose the 20 most recent ledger rows. |
| FR-34 | The system shall expose the current idempotency cache size. |
| FR-35 | The system shall evict idempotency entries older than the configured TTL at least once per minute. |
| FR-36 | The system shall log every settlement, duplicate, and invalid packet at an appropriate level. |
| FR-37 | The system shall truncate packet hashes in logs to avoid unbounded log lines. |

---

## 10. Non-Functional Requirements

| ID | Category | Requirement | Status |
|---|---|---|---|
| NFR-1 | Setup | Runs with only a JDK 17+ installed | Met |
| NFR-2 | Startup | Cold start under 10 seconds after dependency download | Met |
| NFR-3 | Concurrency | Correct under arbitrary concurrent ingest | Met — `putIfAbsent` |
| NFR-4 | Duplicate cost | A duplicate costs one SHA-256 and one map probe | Met |
| NFR-5 | Memory | Idempotency cache bounded by TTL eviction | Met |
| NFR-6 | Portability | Runs on Windows, macOS, Linux via the Maven wrapper | Met |
| NFR-7 | Auditability | Every settlement attempt leaves a durable ledger row | Met |
| NFR-8 | Availability | Multi-instance deployment | **Not met** — cache is JVM-local |
| NFR-9 | Durability | Survives restart | **Not met** — H2 in-memory, keys regenerated |
| NFR-10 | Throughput | Load-tested | **Not measured** |

---

## 11. Security Requirements

### 11.1 Threat model

| ID | Threat | Mitigation | Residual risk |
|---|---|---|---|
| T1 | Carrier reads the payment | RSA-OAEP + AES-GCM; only the server holds the private key | Traffic existence is observable metadata |
| T2 | Carrier alters the amount | GCM authentication tag | None — detection is cryptographic |
| T3 | Carrier rewrites `packetId` to bypass dedup | Idempotency keys on the ciphertext hash, not `packetId` | None |
| T4 | Carrier replays an old packet | Idempotency cache + freshness window, both 24h | Case C in Flow 11 |
| T5 | Duplicate storm double-debits | Atomic claim + DB unique index | None in single-instance |
| T6 | Carrier drops the packet | None — undetectable | **Accepted.** Non-delivery, not loss of funds |
| T7 | Carrier delays the packet | Freshness window bounds the delay to 24h | Settlement latency is unbounded within the window |
| T8 | Sender double-spends offline | Balance check at settlement; second attempt rejected | **Accepted.** Receiver bears the loss. See R2 |
| T9 | Forged bridge node floods the endpoint | **None** | **Open.** No auth, no rate limit. See F1, F2 |
| T10 | Private key extraction | Key held in memory only | Key is not in an HSM. See F5 |

### 11.2 Cryptographic parameters

| Parameter | Value | Justification |
|---|---|---|
| RSA modulus | 2048 bits | NIST-acceptable through 2030 |
| RSA padding | OAEP with SHA-256, MGF1-SHA256 | Prevents padding-oracle attacks; PKCS#1 v1.5 would be inappropriate |
| AES key | 256 bits | Post-quantum margin against Grover's algorithm |
| AES mode | GCM | Authenticated encryption — confidentiality and integrity in one construction |
| GCM IV | 96 bits, `SecureRandom` | NIST SP 800-38D recommended length |
| GCM tag | 128 bits | Maximum; minimises forgery probability |
| Hash | SHA-256 | Collision-resistant; a hash collision would be required to force a false duplicate |
| RNG | `java.security.SecureRandom` | Platform CSPRNG |

### 11.3 Key handling

| Aspect | Current | Required for production |
|---|---|---|
| Generation | On startup, in memory | HSM or KMS |
| Storage | JVM heap only | Never leaves the HSM |
| Distribution | `GET /api/server-key`, unauthenticated | Pinned in the client app; rotated with overlap |
| Rotation | Implicit, every restart | Scheduled, with a dual-key acceptance window |
| Compromise recovery | Restart | Revoke, rotate, re-provision clients |

---

## 12. API Contract

### 12.1 `POST /api/bridge/ingest` — the production endpoint

The only endpoint a real bridge node calls.

**Request**
```http
POST /api/bridge/ingest HTTP/1.1
Content-Type: application/json
X-Bridge-Node-Id: phone-bridge-42     ; optional, defaults to "unknown"
X-Hop-Count: 3                        ; optional, defaults to 0

{
  "packetId":  "550e8400-e29b-41d4-a716-446655440000",
  "ttl":       2,
  "createdAt": 1730000000000,
  "ciphertext": "<base64>"
}
```

**Response — always HTTP 200; the outcome is in the body**
```json
{
  "outcome":       "SETTLED",
  "packetHash":    "a3f8c9d2...",
  "reason":        null,
  "transactionId": 42
}
```

| `outcome` | `reason` | `transactionId` | Bridge should |
|---|---|---|---|
| `SETTLED` | `null` | present | Delete its local copy |
| `REJECTED` | `insufficient_funds` | present | Delete its local copy — valid packet, but the payment failed |
| `DUPLICATE_DROPPED` | `null` | `null` | Delete its local copy |
| `INVALID` | see below | `null` | Delete its local copy — retrying will not help |

`reason` values: `decryption_failed`, `stale_packet`, `future_dated`,
`internal_error: <message>`.

**Design note:** returning HTTP 200 for every outcome keeps bridge-side logic
simple — parse one field — but prevents standard HTTP monitoring from surfacing
error rates. A production API should map `INVALID` to 4xx and `internal_error` to
5xx. See §15, F6.

### 12.2 Complete endpoint reference

| Method | Path | Purpose | Group |
|---|---|---|---|
| `GET` | `/` | Dashboard HTML | UI |
| `GET` | `/api/server-key` | Server public key and scheme metadata | Provisioning |
| `POST` | `/api/demo/send` | Compose, encrypt, and inject a packet | Demo |
| `GET` | `/api/mesh/state` | Devices, packet counts, cache size | Demo |
| `POST` | `/api/mesh/gossip` | Run one gossip round | Demo |
| `POST` | `/api/mesh/flush` | All bridges upload, in parallel | Demo |
| `POST` | `/api/mesh/reset` | Clear mesh and idempotency cache | Demo |
| `POST` | `/api/bridge/ingest` | **Production ingest** | Production |
| `GET` | `/api/accounts` | All accounts and balances | Read |
| `GET` | `/api/transactions` | 20 most recent ledger rows | Read |
| `GET` | `/h2-console` | Database browser | Debug |

**Deployment note:** every endpoint in the Demo group, plus `/h2-console`, must be
removed or access-controlled before any real deployment. They allow arbitrary
packet injection and cache clearing.

---

## 13. Acceptance Criteria

### 13.1 Automated

| ID | Test | Asserts |
|---|---|---|
| AC-1 | `encryptDecryptRoundTrip` | Encrypt then decrypt preserves sender, receiver, amount, and nonce |
| AC-2 | `tamperedCiphertextIsRejected` | One flipped character yields `INVALID`, no exception escapes, no ledger row |
| AC-3 | `singlePacketDeliveredByThreeBridgesSettlesExactlyOnce` | Exactly 1 `SETTLED`, exactly 2 `DUPLICATE_DROPPED`, sender debited once, receiver credited once |
| AC-4 | `insufficientFundsReportsRejectedNotSettled` | An overdrawn payment returns `REJECTED` / `insufficient_funds`, writes a ledger row, and moves no money |

Run: `mvnw.cmd test`

### 13.2 Manual — full demo script

| # | Action | Expected result |
|---|---|---|
| 1 | Start the server | `Started UpiMeshApplication`; keypair fingerprint logged |
| 2 | Open `localhost:8080` | Dashboard renders; 4 accounts; all devices at 0 packets |
| 3 | Inject alice→bob ₹500 | `phone-alice` holds 1; response shows a ciphertext preview |
| 4 | Run one gossip round | All 5 devices hold 1 packet; 4 transfers reported |
| 5 | Run a second gossip round | Still 5 devices; **0 transfers** — mesh already saturated |
| 6 | Flush bridges | 1 upload; outcome `SETTLED`; alice ₹4500, bob ₹1500; one `SETTLED` ledger row |
| 7 | Flush bridges again | Outcome `DUPLICATE_DROPPED`; **balances unchanged** |
| 8 | Inject alice→bob ₹500 again | New nonce → new ciphertext → new hash |
| 9 | Gossip, then flush | Settles normally — proves legitimate repeats are not blocked |
| 10 | Inject dave→bob ₹10000 (dave holds ₹500) | After flush: ledger row with `status = REJECTED`; balances unchanged |
| 11 | Reset mesh | All devices at 0; cache size 0; **balances and ledger preserved** |

Step 7 is the single most important manual check: it is idempotency observable
without reading a log.

---

## 14. Known Limitations and Open Risks

These are properties of the concept and of the current implementation, stated
plainly. They are not defects to be quietly fixed; they are the honest boundary of
what this system claims.

### R1 — The receiver has no proof of funds (severity: fundamental)

When Alice's phone shows "₹500 sent," nothing has settled. It is an IOU. If
Alice's balance is empty by the time the packet reaches the backend, the payment
is `REJECTED` and Bob has no recourse and — in this implementation — no
notification.

This is inherent to offline payment without a hardware-backed wallet. It is
precisely why UPI Lite pre-funds an on-device balance in a secure element: doing
so lets the sender's device offer cryptographic proof of available funds while
offline. This system offers no such proof.

**Product implication:** appropriate for low-value, high-trust contexts — paying a
friend, a familiar vendor. Not appropriate for payments to strangers.

### R2 — Offline double-spend is possible (severity: fundamental)

Alice with ₹500 can pay Bob ₹500 in one basement, walk to another, and pay Carol
₹500. Both packets encrypt validly. Whichever reaches the backend first settles;
the second is `REJECTED`. Alice has obtained goods from two people and paid one.

Detection is possible after the fact — a pattern of `REJECTED` rows attributable
to one sender is a strong abuse signal — but prevention requires the same secure
element as R1.

### R3 — Real Bluetooth mesh is genuinely hard (severity: high, deferred)

The simulator sidesteps the hardest engineering problem in the concept. In
reality: Android has throttled background BLE aggressively since 8.0; iOS
peripheral mode is heavily restricted; two strangers' phones forming a GATT
connection while neither app is foregrounded is difficult and battery-expensive;
BLE throughput would make even a few-hundred-byte packet a slow exchange under
poor conditions.

None of this invalidates the backend design, but a "works in the basement" claim
is not supported by this repository.

### R4 — Privacy and metadata (severity: medium)

Strangers store encrypted transaction packets on their devices. They cannot read
them, but their existence is metadata: someone in this vicinity made a payment at
approximately this time. A seized or compromised device exposes that. A real
deployment would require regulatory analysis and explicit user consent.

### R5 — Keys and data do not survive restart (severity: high for production)

The RSA keypair is regenerated at every startup and H2 is in-memory. Consequences:
packets created before a restart become permanently undecryptable; balances reset
to seed values; the ledger is lost. Acceptable for a demo, disqualifying for
anything else.

### R6 — Single-instance idempotency (severity: high for production)

`ConcurrentHashMap` guarantees exactly-once only within one JVM. Two instances
behind a load balancer would each claim the same hash independently and both
proceed to settle. The database unique index would then reject the second insert —
but only *after* the balance mutations in that transaction, which then roll back.
Correct, but by accident rather than by design. Redis is required before
horizontal scaling.

### R7 — No bridge authentication or rate limiting (severity: high for production)

`/api/bridge/ingest` accepts a request from anyone. `X-Bridge-Node-Id` is
self-asserted and unverified, so ledger attribution is not trustworthy. An
attacker can flood the endpoint with junk; each request costs a SHA-256 and, if
the hash is novel, a full RSA private-key operation — a viable CPU exhaustion
vector.

### R8 — Rejected payments report `outcome: SETTLED` — **RESOLVED**

*Previously:* `IngestResult.settled()` was called for any non-null `Transaction`
and never inspected `status`, so an insufficient-funds payment returned
`outcome: "SETTLED"` alongside a ledger row marked `REJECTED`.

*Now:* the factory branches on `tx.getStatus()` and emits a distinct `REJECTED`
outcome with reason `insufficient_funds`. Regression-guarded by
`insufficientFundsReportsRejectedNotSettled`. See Flow 8 and §12.1.

### R9 — PIN is carried but never verified (severity: medium)

`pinHash` travels inside the ciphertext and is written nowhere and checked
against nothing. It is a structural placeholder for bank-side verification. The
system currently authorises payments purely on possession of the sender's VPA
string.

### R10 — `hopCount` is derived from a hardcoded assumption (severity: low)

`hopCount = 5 - ttl` in `meshFlush` assumes an initial TTL of 5. A packet injected
with a different TTL records an incorrect hop count. Cosmetic; affects no
correctness path.

---

## 15. Future Roadmap

Ordered by the ratio of risk closed to effort required.

### Phase 1 — Production hardening (closes R6, R7, R5)

| ID | Item | Closes |
|---|---|---|
| F1 | Mutual TLS or signed certificates for bridge nodes | R7 |
| F2 | Per-node and per-sender rate limiting | R7 |
| F3 | Replace `ConcurrentHashMap` with Redis `SET NX EX` | R6 |
| ~~F4~~ | ~~Distinct outcome for insufficient funds~~ — **done**, see R8 | R8 |
| F5 | Private key in AWS KMS or HashiCorp Vault; scheduled rotation with an overlap window | R5, T10 |
| F6 | Map outcomes to appropriate HTTP status codes | §12.1 note |
| F7 | PostgreSQL with replicas, replacing in-memory H2 | R5 |
| F8 | Disable the H2 console and all `/api/demo/*` and `/api/mesh/*` endpoints in production profiles | §12.2 note |

### Phase 2 — Client implementation (closes R3)

| ID | Item |
|---|---|
| F9 | Android client; port `DemoService.createPacket` and `HybridCryptoService.encrypt` to Kotlin |
| F10 | Real BLE GATT transport with pairwise gossip |
| F11 | On-device packet store with its own TTL and eviction |
| F12 | Background bridge upload triggered by connectivity change |
| F13 | Measured field testing of mesh density, delivery rate, and battery cost |

### Phase 3 — Product completeness (closes R1, R2, R9)

| ID | Item |
|---|---|
| F14 | Hardware-backed pre-funded wallet in a secure element, enabling offline proof of funds |
| F15 | Real UPI PIN verification against the bank |
| F16 | Receiver notification channel for settlement and rejection |
| F17 | Double-spend detection and reporting from `REJECTED` patterns |
| F18 | NPCI / bank core integration replacing the demo ledger |

### Phase 4 — Operations

| ID | Item |
|---|---|
| F19 | Structured logging to a SIEM; alerting on `INVALID` rate spikes |
| F20 | Metrics: settlement latency (`settledAt − signedAt`), duplicate ratio, hop distribution |
| F21 | Load testing and documented throughput characteristics |
| F22 | Runbook for key compromise and for cache loss |

---

## 16. Glossary

| Term | Definition |
|---|---|
| **Bridge node** | A mesh device that has regained internet connectivity and can upload held packets to the backend |
| **Carrier** | Any device that stores and forwards packets it is not party to |
| **Deferred settlement** | A payment whose ledger effect occurs materially later than the user-facing action |
| **Duplicate storm** | Many bridge nodes uploading copies of the same packet at nearly the same time |
| **Freshness window** | Maximum permitted age of `signedAt` before a packet is rejected as stale |
| **GCM tag** | 128-bit authentication tag produced by AES-GCM; verification failure indicates tampering |
| **Gossip** | Epidemic propagation in which each node shares what it holds with nearby nodes |
| **HSM** | Hardware Security Module — tamper-resistant device that performs crypto without exposing keys |
| **Hybrid encryption** | Symmetric encryption of the payload plus asymmetric encryption of the symmetric key |
| **Idempotency key** | Value identifying a request such that repeats are recognised; here `SHA-256(ciphertext)` |
| **IOU** | The unsettled obligation held by a receiver between the payment gesture and actual settlement |
| **Nonce** | Number used once; here a per-payment UUID guaranteeing distinct ciphertexts for distinct payments |
| **OAEP** | Optimal Asymmetric Encryption Padding — the randomised RSA padding scheme used here |
| **Optimistic locking** | Concurrency control via a version column; conflicting writes fail rather than overwrite |
| **Replay attack** | Re-submission of a previously valid message to cause a repeated effect |
| **TTL** | Time To Live; here a hop budget rather than a duration |
| **VPA** | Virtual Payment Address — the UPI account identifier, e.g. `alice@demo` |

---

*End of document.*
