# FLOWS.md — Every Flow in the System, Drawn

This document exists so you can **study the whole project from diagrams alone**.
Every diagram below is drawn in plain ASCII so it renders identically on GitHub,
in a terminal, in a PDF export, and on a projector.

Read the diagrams in order. Each one builds on the previous.

**Companion documents:** [`README.md`](README.md) (how to run it) ·
[`PRD.md`](PRD.md) (requirements and full written specification)

---

## Table of Contents

**Part A — Understand the shape**
1. [The one-picture summary](#1-the-one-picture-summary)
2. [The trust boundary](#2-the-trust-boundary)
3. [Component map](#3-component-map)
4. [Class and package structure](#4-class-and-package-structure)

**Part B — The main path**
5. [Flow 1 · Startup sequence](#5-flow-1--startup-sequence)
6. [Flow 2 · Public key provisioning](#6-flow-2--public-key-provisioning)
7. [Flow 3 · Encryption on the sender phone](#7-flow-3--encryption-on-the-sender-phone)
8. [Flow 4 · Mesh gossip propagation](#8-flow-4--mesh-gossip-propagation)
9. [Flow 5 · Bridge upload](#9-flow-5--bridge-upload)
10. [Flow 6 · The ingestion pipeline](#10-flow-6--the-ingestion-pipeline)
11. [Flow 7 · Settlement transaction](#11-flow-7--settlement-transaction)

**Part C — The failure and attack paths**
12. [Flow 8 · Insufficient funds](#12-flow-8--insufficient-funds)
13. [Flow 9 · Tamper detection](#13-flow-9--tamper-detection)
14. [Flow 10 · Concurrent duplicates](#14-flow-10--concurrent-duplicates)
15. [Flow 11 · Replay attack](#15-flow-11--replay-attack)
16. [Flow 12 · Double-spend](#16-flow-12--double-spend)

**Part D — Operational flows**
17. [Flow 13 · Mesh reset](#17-flow-13--mesh-reset)
18. [Flow 14 · Cache eviction](#18-flow-14--cache-eviction)
19. [Flow 15 · Dashboard polling](#19-flow-15--dashboard-polling)

**Part E — Reference**
20. [State machines](#20-state-machines)
21. [Data transformation chain](#21-data-transformation-chain)
22. [Complete end-to-end trace](#22-complete-end-to-end-trace)
23. [How to run — flowchart](#23-how-to-run--flowchart)

---

# Part A — Understand the shape

## 1. The one-picture summary

If you read nothing else, read this.

```
  BASEMENT — NO INTERNET ANYWHERE IN THIS BOX
 ┌──────────────────────────────────────────────────────────────────────┐
 │                                                                      │
 │   ALICE                  STRANGERS (cannot read anything)            │
 │   ┌────────┐          ┌────────┐   ┌────────┐   ┌────────┐           │
 │   │ pays   │          │        │   │        │   │        │           │
 │   │ Bob    │  gossip  │ holds  │   │ holds  │   │ holds  │           │
 │   │ ₹500   │ ───────▶ │ opaque │──▶│ opaque │──▶│ opaque │           │
 │   │        │          │ blob   │   │ blob   │   │ blob   │           │
 │   └────────┘          └────────┘   └────────┘   └───┬────┘           │
 │       │                                            │                 │
 │       │ encrypts with the SERVER's public key      │                 │
 │       │ (nobody in this box can decrypt it)        │ this one        │
 │       ▼                                            │ walks           │
 │   [ ciphertext ]                                   │ outside         │
 │                                                    │                 │
 └────────────────────────────────────────────────────┼─────────────────┘
                                                      │
                                            gets 4G   ▼
                                            ┌──────────────────┐
                                            │ HTTPS POST       │
                                            │ /api/bridge/     │
                                            │        ingest    │
                                            └────────┬─────────┘
                                                     ▼
 ┌──────────────────────────────────────────────────────────────────────┐
 │  BACKEND — the only place the private key exists                     │
 │                                                                      │
 │   hash ──▶ claim ──▶ decrypt ──▶ freshness ──▶ SETTLE                │
 │    │        │          │            │              │                 │
 │    │        │          │            │              └─ Alice −₹500    │
 │    │        │          │            │                 Bob   +₹500    │
 │    │        │          │            │                 ledger row     │
 │    │        │          │            └─ too old? reject               │
 │    │        │          └─ tampered? reject                           │
 │    │        └─ seen before? DROP (this is the exactly-once guarantee) │
 │    └─ SHA-256 of the ciphertext = the identity of this payment       │
 └──────────────────────────────────────────────────────────────────────┘
```

**The single sentence:** money moves through people who cannot read it, and
arrives exactly once no matter how many of them deliver it.

---

## 2. The trust boundary

Everything in the system follows from where this line sits.

```
              UNTRUSTED                    ║                TRUSTED
     strangers' phones · the air           ║             this backend
                                           ║
  ┌─────────────────────────────────┐      ║   ┌────────────────────────────┐
  │ VISIBLE to a carrier:           │      ║   │ HELD only here:            │
  │                                 │      ║   │                            │
  │   packetId    ← rewritable      │      ║   │   RSA-2048 PRIVATE KEY     │
  │   ttl         ← rewritable      │      ║   │   the account ledger       │
  │   createdAt   ← rewritable      │      ║   │   the idempotency cache    │
  │   ciphertext  ← OPAQUE          │      ║   │                            │
  │                 tamper-evident  │      ║   │ VISIBLE after decrypt:     │
  │                                 │      ║   │   senderVpa  receiverVpa   │
  │ INVISIBLE to a carrier:         │      ║   │   amount     pinHash       │
  │   who paid whom, how much,      │      ║   │   nonce      signedAt      │
  │   the PIN, the nonce, the time  │      ║   └────────────────────────────┘
  └─────────────────────────────────┘      ║
                                           ║
  A carrier CAN:                           ║   THE RULE THAT FOLLOWS:
    ✗ drop the packet    → non-delivery    ║
    ✗ delay the packet   → late settle     ║   Never trust any value that
    ✗ rewrite outer flds → harmless        ║   lives outside the ciphertext.
    ✗ observe traffic    → metadata leak   ║
                                           ║   That is why the idempotency
  A carrier CANNOT:                        ║   key is SHA-256(ciphertext)
    ✓ read the payload                     ║   and NOT packetId.
    ✓ alter it undetected                  ║
    ✓ forge a new valid one                ║
```

---

## 3. Component map

```
┌─────────────────────────────────────────────────────────────────────────┐
│ PRESENTATION                                                            │
│   dashboard.html ◀────── DashboardController      GET /                 │
├─────────────────────────────────────────────────────────────────────────┤
│ HTTP                                                                    │
│   ApiController                                                         │
│     /api/server-key   /api/demo/send   /api/mesh/{state,gossip,         │
│     flush,reset}      /api/bridge/ingest   /api/{accounts,transactions} │
├─────────────────────────────────────────────────────────────────────────┤
│ SIMULATION  (replaced by real phones in production)                     │
│   DemoService ─────────▶ acts as the SENDER PHONE                       │
│   MeshSimulatorService ▶ acts as the BLUETOOTH MESH                     │
│   VirtualDevice ───────▶ acts as ONE PHONE                              │
├─────────────────────────────────────────────────────────────────────────┤
│ INGESTION  (real production logic)                                      │
│   BridgeIngestionService ──▶ hash → claim → decrypt → fresh → settle    │
│   IdempotencyService ──────▶ atomic claim, TTL eviction                 │
├─────────────────────────────────────────────────────────────────────────┤
│ CRYPTO  (real production logic)                                         │
│   HybridCryptoService ──▶ RSA-OAEP + AES-GCM, ciphertext hashing        │
│   ServerKeyHolder ──────▶ the RSA-2048 keypair                          │
├─────────────────────────────────────────────────────────────────────────┤
│ SETTLEMENT  (real production logic)                                     │
│   SettlementService ──▶ @Transactional debit + credit + ledger insert   │
├─────────────────────────────────────────────────────────────────────────┤
│ PERSISTENCE                                                             │
│   Account (@Version)   Transaction (UNIQUE packetHash)   H2 in-memory   │
└─────────────────────────────────────────────────────────────────────────┘

  Legend:  "real production logic" = ships as-is to production
           "simulation"            = replaced by an Android app + real BLE
```

---

## 4. Class and package structure

```
com.demo.upimesh
│
├── UpiMeshApplication ─────────── @SpringBootApplication, main()
│
├── config
│   └── AppConfig ──────────────── @EnableScheduling
│                                  └─▶ arms IdempotencyService.evictExpired()
│
├── crypto
│   ├── ServerKeyHolder ────────── @PostConstruct generates RSA-2048
│   │                              getPublicKey() getPrivateKey()
│   │                              getPublicKeyBase64()
│   └── HybridCryptoService ────── encrypt(instruction, publicKey) → base64
│                                  decrypt(base64) → PaymentInstruction
│                                  hashCiphertext(base64) → 64-hex
│
├── model
│   ├── MeshPacket ─────────────── WIRE FORMAT (untrusted outer fields)
│   │                              packetId · ttl · createdAt · ciphertext
│   ├── PaymentInstruction ─────── ENCRYPTED PAYLOAD
│   │                              senderVpa · receiverVpa · amount
│   │                              pinHash · nonce · signedAt
│   ├── Account ────────────────── @Entity  PK=vpa  @Version=optimistic lock
│   ├── Transaction ────────────── @Entity  UNIQUE(packetHash)
│   │                              enum Status { SETTLED, REJECTED }
│   ├── AccountRepository ──────── JpaRepository<Account, String>
│   └── TransactionRepository ──── findTop20ByOrderByIdDesc()
│                                  existsByPacketHash()
│
├── service
│   ├── DemoService ────────────── seedAccounts() @PostConstruct
│   │                              createPacket(...)  ← THE SENDER PHONE
│   ├── VirtualDevice ──────────── deviceId · hasInternet · heldPackets
│   ├── MeshSimulatorService ───── inject() gossipOnce()
│   │                              collectBridgeUploads() resetMesh()
│   ├── IdempotencyService ─────── claim() size() clear()
│   │                              evictExpired() @Scheduled(60s)
│   ├── BridgeIngestionService ─── ingest() ← THE PIPELINE
│   │                              record IngestResult
│   └── SettlementService ──────── settle() @Transactional
│                                  recordRejected()
│
└── controller
    ├── ApiController ──────────── all REST endpoints
    └── DashboardController ────── GET / → dashboard.html
```

---

# Part B — The main path

## 5. Flow 1 · Startup sequence

**Trigger:** `mvnw spring-boot:run`

```
 mvnw spring-boot:run
        │
        ▼
 ┌──────────────────────────────────────────────────────────┐
 │ 1. SpringApplication.run(UpiMeshApplication)             │
 └────────────────────────┬─────────────────────────────────┘
                          ▼
 ┌──────────────────────────────────────────────────────────┐
 │ 2. ServerKeyHolder.init()          @PostConstruct        │
 │    KeyPairGenerator("RSA").initialize(2048)              │
 │    ⚠ FRESH KEYPAIR EVERY START — old packets die         │
 │    logs: "Server RSA keypair generated (2048-bit)…"      │
 └────────────────────────┬─────────────────────────────────┘
                          ▼
 ┌──────────────────────────────────────────────────────────┐
 │ 3. Hibernate  ddl-auto=create-drop                       │
 │    CREATE TABLE accounts (vpa PK, …, version)            │
 │    CREATE TABLE transactions (…)                         │
 │    CREATE UNIQUE INDEX idx_packet_hash ON transactions   │
 └────────────────────────┬─────────────────────────────────┘
                          ▼
 ┌──────────────────────────────────────────────────────────┐
 │ 4. DemoService.seedAccounts()      @PostConstruct        │
 │    if (accounts.count() == 0):                           │
 │       alice@demo Alice ₹5000.00                          │
 │       bob@demo   Bob   ₹1000.00                          │
 │       carol@demo Carol ₹2500.00                          │
 │       dave@demo  Dave  ₹ 500.00                          │
 └────────────────────────┬─────────────────────────────────┘
                          ▼
 ┌──────────────────────────────────────────────────────────┐
 │ 5. MeshSimulatorService constructor                      │
 │    phone-alice      hasInternet = false                  │
 │    phone-stranger1  hasInternet = false                  │
 │    phone-stranger2  hasInternet = false                  │
 │    phone-stranger3  hasInternet = false                  │
 │    phone-bridge     hasInternet = TRUE   ◀── the bridge  │
 └────────────────────────┬─────────────────────────────────┘
                          ▼
 ┌──────────────────────────────────────────────────────────┐
 │ 6. AppConfig @EnableScheduling                           │
 │    arms evictExpired() every 60 000 ms                   │
 └────────────────────────┬─────────────────────────────────┘
                          ▼
 ┌──────────────────────────────────────────────────────────┐
 │ 7. Tomcat listening on :8080                             │
 │    "Started UpiMeshApplication in X.XXX seconds"         │
 └──────────────────────────────────────────────────────────┘

 READY STATE:  mesh empty · 4 accounts funded · cache empty
```

---

## 6. Flow 2 · Public key provisioning

**Trigger:** `GET /api/server-key`
**This is the one step that genuinely requires internet — and it happens once,
long before any payment.**

```
   SENDER PHONE                              BACKEND
   (still online, at home)                   (ServerKeyHolder)
        │                                         │
        │  GET /api/server-key                    │
        ├────────────────────────────────────────▶│
        │                                         │ getPublicKeyBase64()
        │                                         │ = Base64(X.509 encoded)
        │  { publicKey, algorithm,                │
        │    hybridScheme }                       │
        │◀────────────────────────────────────────┤
        │                                         │
        ▼                                         │
   ┌──────────────────┐                           │
   │ CACHE IT LOCALLY │                           │
   │ on the device    │                           │
   └──────────────────┘                           │
        │
        │  ...days later, in a basement, offline...
        ▼
   Uses the cached key to encrypt.  No network needed.
```

**Why this matters:** without prior provisioning the sender has nothing to
encrypt *to*. Offline payment is only possible because the trust anchor was
distributed while online.

---

## 7. Flow 3 · Encryption on the sender phone

**Trigger:** `POST /api/demo/send`
**Component:** `DemoService.createPacket()` → `HybridCryptoService.encrypt()`

### 7a. The steps

```
  INPUT: senderVpa, receiverVpa, amount, pin, ttl(=5)
        │
        ▼
 ┌───────────────────────────────────────────────────────────┐
 │ 1. pinHash  = SHA-256(pin)                                │
 │ 2. nonce    = UUID.randomUUID()      ◀── uniqueness       │
 │ 3. signedAt = Instant.now().toEpochMilli()  ◀── freshness │
 └────────────────────────┬──────────────────────────────────┘
                          ▼
 ┌───────────────────────────────────────────────────────────┐
 │ 4. PaymentInstruction {                                   │
 │      senderVpa "alice@demo"                               │
 │      receiverVpa "bob@demo"                               │
 │      amount     500.00                                    │
 │      pinHash    "03ac674216f3e15c…"                       │
 │      nonce      "7c9e6679-7425-40de-944b-e07fc1f90ae7"    │
 │      signedAt   1755244800000                             │
 │    }                                                      │
 └────────────────────────┬──────────────────────────────────┘
                          ▼  Jackson → JSON bytes
 ┌───────────────────────────────────────────────────────────┐
 │ 5. AES-256 key ← KeyGenerator      FRESH, THIS PACKET ONLY│
 │ 6. IV (12 bytes) ← SecureRandom    FRESH, THIS PACKET ONLY│
 │ 7. AES-256-GCM encrypt(json)                              │
 │       → aesCiphertext + 128-bit AUTH TAG                  │
 └────────────────────────┬──────────────────────────────────┘
                          ▼
 ┌───────────────────────────────────────────────────────────┐
 │ 8. RSA-2048-OAEP-SHA256 encrypt(the 32-byte AES key)      │
 │       using the SERVER'S PUBLIC KEY  → 256 bytes          │
 │    ⚠ only the AES key is RSA-encrypted, never the payload │
 └────────────────────────┬──────────────────────────────────┘
                          ▼
 ┌───────────────────────────────────────────────────────────┐
 │ 9. CONCATENATE, then Base64:                              │
 └────────────────────────┬──────────────────────────────────┘
                          ▼
 ┌───────────────────────────────────────────────────────────┐
 │ 10. MeshPacket {                                          │
 │       packetId  = new UUID                                │
 │       ttl       = 5                                       │
 │       createdAt = now                                     │
 │       ciphertext = <base64 blob>                          │
 │     }                                                     │
 └────────────────────────┬──────────────────────────────────┘
                          ▼
                mesh.inject("phone-alice", packet)
```

### 7b. The wire layout

```
  byte 0                    255 256      267 268                        N
    ├──────────────────────────┼───────────┼───────────────────────────────┤
    │  RSA-OAEP encrypted      │  GCM IV   │  AES-GCM ciphertext + tag     │
    │  AES-256 session key     │  random   │  payload + 16-byte auth tag   │
    │  256 bytes               │  12 bytes │  variable                     │
    └──────────────────────────┴───────────┴───────────────────────────────┘
     └──── needs the RSA ────┘  └──────── needs the AES key ──────────┘
           PRIVATE key                     unwrapped from the left

  MINIMUM VALID LENGTH = 256 + 12 + 16 = 284 bytes
  Anything shorter is rejected before any crypto work is attempted.
```

### 7c. Why hybrid, why GCM — the two design questions

```
 Q: Why not just RSA-encrypt the payload directly?
 ────────────────────────────────────────────────────────────────
   RSA-2048 with OAEP-SHA256 can encrypt AT MOST 190 bytes.
   Our JSON payload:              ~300 bytes  ✗ ALREADY TOO BIG
   With a device certificate:    ~1500 bytes  ✗ FAR TOO BIG

   HYBRID removes the ceiling entirely:
     AES handles unlimited payload size (fast, symmetric)
     RSA handles only the 32-byte key   (slow, but tiny input)
   → This is exactly what TLS, PGP and Signal do.


 Q: Why AES-GCM and not AES-CBC?
 ────────────────────────────────────────────────────────────────
   CBC gives CONFIDENTIALITY only:
     attacker flips a bit → decryption "succeeds" → garbage payload
     → the server might act on data an attacker shaped

   GCM gives CONFIDENTIALITY **and** AUTHENTICITY:
     attacker flips a bit → TAG VERIFICATION FAILS → exception
     → the server refuses to act at all

   With untrusted carriers holding our packets, integrity is not
   optional. GCM provides both properties in a single pass.
```

---

## 8. Flow 4 · Mesh gossip propagation

**Trigger:** `POST /api/mesh/gossip` → `MeshSimulatorService.gossipOnce()`

### 8a. The algorithm

```
 ┌──────────────────────────────────────────────────────────────┐
 │ 1. SNAPSHOT what every device holds RIGHT NOW                │
 │    ⚠ CRITICAL: without this, a packet would race through all │
 │      5 devices in ONE round and the TTL decrement would be   │
 │      meaningless. The snapshot makes one round = one hop.    │
 └───────────────────────────┬──────────────────────────────────┘
                             ▼
 ┌──────────────────────────────────────────────────────────────┐
 │ 2. for each SOURCE device:                                   │
 │      for each packet in ITS SNAPSHOT:                        │
 │                                                              │
 │          if (ttl <= 0) ──────────▶ SKIP                      │
 │                                    hop budget spent;         │
 │                                    it stays but stops        │
 │                                    spreading                 │
 │                                                              │
 │          for each OTHER device (all, in this simulator):     │
 │                                                              │
 │              if (dst already holds this packetId)            │
 │                             ──────▶ SKIP  (local dedup)      │
 │                                                              │
 │              COPY the packet:                                │
 │                packetId   ← SAME                             │
 │                createdAt  ← SAME                             │
 │                ciphertext ← SAME, BYTE FOR BYTE  ★★★         │
 │                ttl        ← ttl − 1                          │
 │                                                              │
 │              dst.hold(copy)  via putIfAbsent                 │
 │              transfers++                                     │
 └──────────────────────────────────────────────────────────────┘

 ★★★ THE MOST IMPORTANT LINE IN THE WHOLE SIMULATOR.
     Because the ciphertext is copied unchanged, every copy of one
     packet hashes to the SAME value — which is what makes
     server-side deduplication work at all.
```

### 8b. What actually happens, round by round

```
 ROUND 0 — after inject
 ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
 │ phone-alice │  │  stranger1  │  │  stranger2  │  │  stranger3  │  │ phone-bridge│
 │  ▣ ttl=5    │  │             │  │             │  │             │  │   📶 4G     │
 │  1 packet   │  │  0 packets  │  │  0 packets  │  │  0 packets  │  │  0 packets  │
 └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘

 ROUND 1 — alice shares with everyone.  4 TRANSFERS.
 ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
 │ phone-alice │  │  stranger1  │  │  stranger2  │  │  stranger3  │  │ phone-bridge│
 │  ▣ ttl=5    │─▶│  ▣ ttl=4    │  │  ▣ ttl=4    │  │  ▣ ttl=4    │  │  ▣ ttl=4    │
 │  1 packet   │  │  1 packet   │  │  1 packet   │  │  1 packet   │  │  1 packet   │
 └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘  └──────┬──────┘
                                                                            │
                                             the bridge now holds it ───────┘

 ROUND 2 — everyone tries to share… but everyone ALREADY HOLDS this packetId.
 ┌─────────────────────────────────────────────────────────────────────────────┐
 │  0 TRANSFERS.  The mesh is SATURATED.                                       │
 │                                                                             │
 │  ⚠ HONEST NOTE: clicking "Gossip" a second time changes NOTHING.            │
 │    The holds(packetId) guard blocks every re-delivery.                      │
 │    It is still worth clicking once — seeing 0 transfers is how you          │
 │    learn that the mesh has fully propagated.                                │
 └─────────────────────────────────────────────────────────────────────────────┘
```

### 8c. The TTL trade-off

```
        TTL too LOW                TTL just right              TTL too HIGH
  ┌────────────────────┐      ┌────────────────────┐    ┌────────────────────┐
  │ packet dies before │      │ packet reaches a   │    │ packet circulates  │
  │ reaching a bridge  │      │ bridge, then stops │    │ long after it has  │
  │                    │      │                    │    │ already settled    │
  │ → PAYMENT LOST     │      │ → SETTLES          │    │ → wasted battery,  │
  │                    │      │                    │    │   storage, privacy │
  └────────────────────┘      └────────────────────┘    └────────────────────┘

  Default = 5. This is arbitrary and correct ONLY for a 5-device mesh.
  A real deployment must tune TTL against measured mesh density.
```

---

## 9. Flow 5 · Bridge upload

**Trigger:** `POST /api/mesh/flush`

```
 ┌───────────────────────────────────────────────────────────────┐
 │ 1. collectBridgeUploads()                                     │
 │      scan every device                                        │
 │      if (!d.hasInternet()) → SKIP   ◀── offline phones can't  │
 │      else emit BridgeUpload(deviceId, packet) per held packet │
 └──────────────────────────┬────────────────────────────────────┘
                            ▼
 ┌───────────────────────────────────────────────────────────────┐
 │ 2. uploads.parallelStream().forEach(…)                        │
 │                                                               │
 │    ★ DELIBERATELY PARALLEL. This is not an optimisation —     │
 │      it exists so the idempotency race is GENUINELY raced,    │
 │      not merely simulated in sequence.                        │
 └──────────────────────────┬────────────────────────────────────┘
                            ▼
 ┌───────────────────────────────────────────────────────────────┐
 │ 3. per upload:                                                │
 │      hopCount = 5 − packet.ttl                                │
 │      bridge.ingest(packet, bridgeNodeId, hopCount)  ─▶ Flow 6 │
 └──────────────────────────┬────────────────────────────────────┘
                            ▼
 ┌───────────────────────────────────────────────────────────────┐
 │ 4. collect results inside synchronized(results)               │
 │      ArrayList is NOT thread-safe; parallelStream demands it  │
 └──────────────────────────┬────────────────────────────────────┘
                            ▼
                 { uploadsAttempted, results[] }
```

**Two honest caveats printed on the diagram:**

```
 ⚠ DEFAULT SEED HAS EXACTLY ONE BRIDGE.
   A default flush = 1 upload = SETTLED. It proves settlement,
   but it does NOT demonstrate the duplicate storm.

   To see concurrent duplicates, either:
     (a) add more hasInternet=true devices in seedDefaultDevices(), or
     (b) run IdempotencyConcurrencyTest, which forces 3 simultaneous
         deliveries directly at the service.

 ⚠ hopCount = 5 − ttl ASSUMES an initial TTL of 5.
   Inject with a custom TTL and the recorded hop count is wrong.
   Cosmetic only — it feeds no correctness path.
```

---

## 10. Flow 6 · The ingestion pipeline

**Trigger:** `POST /api/bridge/ingest` — **the production endpoint**
**Component:** `BridgeIngestionService.ingest()`

**The order of these five stages is a security decision, not a convenience.**

```
                      inbound MeshPacket
                              │
                              ▼
 ╔══════════════════════════════════════════════════════════════════════╗
 ║ STAGE 1 — HASH THE CIPHERTEXT                                        ║
 ║   packetHash = SHA-256(ciphertext)  → 64 lowercase hex chars         ║
 ║                                                                      ║
 ║   WHY ciphertext, not packetId?                                      ║
 ║     packetId is OUTSIDE the authenticated envelope. A carrier can    ║
 ║     rewrite it. Two copies with different packetIds would then       ║
 ║     bypass dedup and DOUBLE-DEBIT the sender.                        ║
 ║                                                                      ║
 ║   WHY ciphertext, not the decrypted payload?                         ║
 ║     Decryption costs an RSA private-key op — orders of magnitude     ║
 ║     more than SHA-256. Dedup FIRST means a duplicate storm costs     ║
 ║     one hash each, not one RSA each. This is the difference between  ║
 ║     mesh redundancy being a feature and being a DoS vector.          ║
 ╚═════════════════════════════┬════════════════════════════════════════╝
                               ▼
 ╔══════════════════════════════════════════════════════════════════════╗
 ║ STAGE 2 — CLAIM THE HASH  ← ATOMIC · THE HEART OF THE SYSTEM         ║
 ║                                                                      ║
 ║     Instant prev = seen.putIfAbsent(packetHash, now);                ║
 ║     return prev == null;        // true = I am the first claimer     ║
 ║                                                                      ║
 ║   100 threads, same nanosecond → EXACTLY ONE gets null.              ║
 ║   Production equivalent:  SET <hash> 1 NX EX 86400   (Redis)         ║
 ╚═════════════════════════════┬════════════════════════════════════════╝
                    ┌──────────┴──────────┐
              false │                     │ true
                    ▼                     ▼
        ┌───────────────────┐   ╔══════════════════════════════════════════╗
        │ DUPLICATE_DROPPED │   ║ STAGE 3 — DECRYPT                        ║
        │                   │   ║   split [RSA key][IV][ct+tag]            ║
        │ ZERO further work.│   ║   RSA-OAEP unwrap the AES key            ║
        │ No decrypt.       │   ║   AES-GCM decrypt AND verify the tag     ║
        │ No DB.            │   ║   Jackson → PaymentInstruction           ║
        └───────────────────┘   ╚═══════════════┬══════════════════════════╝
                                    ┌───────────┴───────────┐
                             throws │                       │ ok
                                    ▼                       ▼
                    ┌───────────────────────┐  ╔══════════════════════════════╗
                    │ INVALID               │  ║ STAGE 4 — FRESHNESS          ║
                    │ decryption_failed     │  ║   age = now − signedAt       ║
                    │                       │  ║   age > 86400s → stale       ║
                    │ Causes (all collapse  │  ║   age < −300s  → future      ║
                    │ to this one reason):  │  ╚═════════┬══════════┬═════════╝
                    │  · < 284 bytes        │            │ fail     │ pass
                    │  · bit flipped in ct  │            ▼          ▼
                    │  · bit flipped in IV  │  ┌──────────────┐  ╔═══════════════╗
                    │  · bit flipped in key │  │ INVALID      │  ║ STAGE 5       ║
                    │  · wrong server key   │  │ stale_packet │  ║ SETTLE        ║
                    │  · malformed JSON     │  │ future_dated │  ║  → Flow 7     ║
                    │  · non-base64 input   │  └──────────────┘  ╚═══════════════╝
                    └───────────────────────┘
```

### 10a. Why identical deliveries hash identically — corrected

```
 ✗ WRONG (a common but incorrect explanation):
     "AES is deterministic, so the same payment always encrypts
      to the same ciphertext."

 ✓ RIGHT:
     encrypt() is NOT deterministic. Every call generates a FRESH
     AES key and a RANDOM IV. Encrypting the same instruction twice
     produces DIFFERENT ciphertexts.

     Copies hash identically because the MESH COPIES THE CIPHERTEXT
     STRING BYTE-FOR-BYTE as it propagates:

         copy.setCiphertext(pkt.getCiphertext());   ← unchanged

     Every copy of ONE packet is literally the same bytes.
     A replay is likewise a byte-identical copy.
     Two SEPARATE payments encrypt to different bytes → different
     hashes → both settle. Which is exactly what we want.
```

### 10b. The stage-2 trade-off, stated honestly

```
 ┌──────────────────────────────────────────────────────────────────┐
 │ The claim happens BEFORE validation. Consequence:                │
 │                                                                  │
 │   packet claimed → decryption fails → hash STAYS CLAIMED 24h     │
 │   a retry of that packet → DUPLICATE_DROPPED, not the real reason│
 │                                                                  │
 │ For a TAMPERED packet this is desirable — a retry adds nothing.  │
 │ For a genuine packet that failed transiently, there is NO        │
 │ second chance inside the window.                                 │
 │                                                                  │
 │ Releasing the claim on failure is the alternative — but it       │
 │ REOPENS the very race this ordering exists to close.             │
 │ Current ordering favours SAFETY over RETRYABILITY.               │
 └──────────────────────────────────────────────────────────────────┘
```

### 10c. Outcome table

| `outcome` | `reason` | `transactionId` | Meaning |
|---|---|---|---|
| `SETTLED` | `null` | present | Ledger updated, money moved |
| `REJECTED` | `insufficient_funds` | present | Valid packet, sender lacked funds. Row written, no money moved. |
| `DUPLICATE_DROPPED` | `null` | `null` | Already seen |
| `INVALID` | `decryption_failed` | `null` | Tampered, corrupt, wrong key |
| `INVALID` | `stale_packet` | `null` | Older than the freshness window |
| `INVALID` | `future_dated` | `null` | > 5 min in the future |
| `INVALID` | `internal_error: …` | `null` | Unknown VPA, bad amount, etc. |

---

## 11. Flow 7 · Settlement transaction

**Component:** `SettlementService.settle()` — `@Transactional`

```
 ╔════════════════════ @Transactional — ALL OR NOTHING ═══════════════════╗
 ║                                                                        ║
 ║  1. load sender by VPA ──── not found? ──▶ IllegalArgumentException    ║
 ║         │                                  → INVALID/internal_error    ║
 ║         ▼                                                              ║
 ║  2. load receiver by VPA ── not found? ──▶ same                        ║
 ║         │                                                              ║
 ║         ▼                                                              ║
 ║  3. amount > 0 ? ────────── no? ─────────▶ same                        ║
 ║         │                                                              ║
 ║         ▼                                                              ║
 ║  4. sender.balance >= amount ?                                         ║
 ║         │                    └── NO ─────▶ Flow 8: REJECTED row        ║
 ║         │ YES                              NO MONEY MOVES              ║
 ║         ▼                                                              ║
 ║  5. sender.balance  −= amount                                          ║
 ║  6. receiver.balance += amount                                         ║
 ║         │                                                              ║
 ║         ▼                                                              ║
 ║  7. save both accounts ─── @Version conflict? ──▶ OptimisticLock       ║
 ║         │                                         → ROLLBACK           ║
 ║         ▼                                                              ║
 ║  8. INSERT Transaction { packetHash, sender, receiver, amount,         ║
 ║                          signedAt, settledAt, bridgeNodeId,            ║
 ║                          hopCount, status = SETTLED }                  ║
 ║         │                 └── UNIQUE(packetHash) violated? ──▶ ROLLBACK║
 ║         ▼                                                              ║
 ║  9. log "SETTLED ₹500 from alice@demo to bob@demo …"                   ║
 ║                                                                        ║
 ╚════════════════════════════════════════════════════════════════════════╝

  ATOMICITY: debit and credit BOTH commit, or NEITHER does.
             Money cannot be created or destroyed by a partial failure.
```

### 11a. Three independent layers against double-settlement

```
   ┌──────────────────────────────────────────────────────────────────┐
   │ LAYER 1   IdempotencyService.claim()                             │
   │           ConcurrentHashMap.putIfAbsent — atomic, in-memory      │
   │           CATCHES: every duplicate, in the normal path           │
   │           FAILS IF: process restarts, or you run 2 instances     │
   └────────────────────────────┬─────────────────────────────────────┘
                                ▼ if layer 1 somehow missed it
   ┌──────────────────────────────────────────────────────────────────┐
   │ LAYER 2   @Version on Account — optimistic locking               │
   │           CATCHES: concurrent writes to the same account row     │
   │           FAILS IF: the two writes don't actually overlap        │
   └────────────────────────────┬─────────────────────────────────────┘
                                ▼ if layer 2 somehow missed it
   ┌──────────────────────────────────────────────────────────────────┐
   │ LAYER 3   UNIQUE(packetHash) on transactions                     │
   │           CATCHES: duplicate settlement, unconditionally         │
   │           FAILS IF: never — this is the DATABASE saying no       │
   └──────────────────────────────────────────────────────────────────┘

   Layer 1 is expected to catch everything.
   Layers 2 and 3 exist because "expected" is not "guaranteed".
   Layer 3 is the one still standing when the cache is gone entirely.
```

---

# Part C — The failure and attack paths

## 12. Flow 8 · Insufficient funds

```
   dave@demo has ₹500 · tries to send ₹10 000
                    │
                    ▼
   ┌────────────────────────────────────────────────┐
   │ SettlementService step 4:                      │
   │   500.00 .compareTo( 10000.00 ) < 0  → TRUE    │
   └───────────────────────┬────────────────────────┘
                           ▼
   ┌────────────────────────────────────────────────┐
   │ log.warn("Insufficient balance: dave@demo has  │
   │           ₹500, tried to send ₹10000")         │
   │                                                │
   │ INSERT Transaction { …, status = REJECTED }    │
   │                                                │
   │ ⚠ NO BALANCE CHANGES. Nothing moves.           │
   └───────────────────────┬────────────────────────┘
                           ▼
   ┌──────────────────────────────────────────────────────────────────┐
   │ ✓ THE OUTCOME MIRRORS THE LEDGER                                 │
   │                                                                  │
   │   IngestResult.settled() inspects tx.getStatus() rather than     │
   │   assuming any non-null Transaction means success:               │
   │                                                                  │
   │     if (tx.getStatus() == REJECTED)                              │
   │         return new IngestResult("REJECTED", hash,                │
   │                                 "insufficient_funds", tx.getId());│
   │                                                                  │
   │   API RESPONSE:  { "outcome": "REJECTED",                        │
   │                    "reason": "insufficient_funds",               │
   │                    "transactionId": 7 }                          │
   │   LEDGER ROW:    { id: 7, status: "REJECTED" }                   │
   │                                                                  │
   │   They agree. A client reading only `outcome` can NEVER tell     │
   │   the user they were paid when they were not.                    │
   │                                                                  │
   │   transactionId is STILL returned — a REJECTED row is a real,    │
   │   referenceable business record, not an error to discard.        │
   │                                                                  │
   │   GUARDED BY: insufficientFundsReportsRejectedNotSettled         │
   └──────────────────────────────────────────────────────────────────┘

   ┌──────────────────────────────────────────────────────────────────┐
   │ REJECTED  ≠  INVALID — keep these apart                          │
   │                                                                  │
   │   REJECTED  the packet was PERFECTLY VALID — encrypted right,    │
   │             fresh, untampered — the sender just lacked funds.    │
   │             A LEDGER ROW IS WRITTEN.                             │
   │                                                                  │
   │   INVALID   the packet itself was unusable (tampered, stale,     │
   │             undecryptable). NOTHING IS WRITTEN.                  │
   │                                                                  │
   │   Conflating them would bury double-spend evidence (Flow 12)     │
   │   inside ordinary crypto noise.                                  │
   └──────────────────────────────────────────────────────────────────┘

   PRODUCT CONSEQUENCE — this is the moment the receiver's IOU FAILS.
   Bob believed he was paid. He was not. There is no notification path.
   This is the single largest product gap. PRD §14, risk R1.
```

---

## 13. Flow 9 · Tamper detection

```
   ATTACKER = a malicious carrier holding the packet
   GOAL     = change ₹500 into ₹50 000

   ┌──────────────────────────────────────────────────────────────┐
   │ 1. attacker flips ONE byte of the base64 ciphertext          │
   └──────────────────────────┬───────────────────────────────────┘
                              ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ 2. packet propagates, is uploaded by a bridge                │
   └──────────────────────────┬───────────────────────────────────┘
                              ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ 3. STAGE 1 hash → DIFFERENT hash from the original           │
   └──────────────────────────┬───────────────────────────────────┘
                              ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ 4. STAGE 2 claim → SUCCEEDS (this hash is new)               │
   │                                                              │
   │    ★ IMPORTANT NUANCE:                                       │
   │      the tampered packet occupies a DIFFERENT hash slot.     │
   │      It does NOT consume the legitimate packet's claim.      │
   │      The genuine packet still settles normally later.        │
   │      → Tampering degrades to a DROP, not a POISONING.        │
   └──────────────────────────┬───────────────────────────────────┘
                              ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ 5. STAGE 3 decrypt → GCM TAG VERIFICATION FAILS → throws     │
   └──────────────────────────┬───────────────────────────────────┘
                              ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ 6. RESULT: INVALID / decryption_failed                       │
   │    NOTHING TOUCHES THE LEDGER.                               │
   └──────────────────────────────────────────────────────────────┘

  WHY THE ATTACK FAILS AT A DEEPER LEVEL
  ──────────────────────────────────────────────────────────────────
  To produce a ciphertext that decrypts to a CHOSEN payload, the
  attacker needs the AES session key. That key is sealed under the
  server's RSA public key and recoverable only with the PRIVATE key,
  which never leaves the backend.

  The attacker's ONLY remaining options:
     · corrupt the packet  → detected here
     · drop the packet     → denial of service (accepted risk)
     · delay the packet    → bounded by the 24h freshness window

  VERIFIED BY: tamperedCiphertextIsRejected
```

---

## 14. Flow 10 · Concurrent duplicates

**The headline flow.** Verified by
`singlePacketDeliveredByThreeBridgesSettlesExactlyOnce`.

```
   Three bridges walk outside at the SAME INSTANT holding the SAME packet.

   bridge-0 ──┐
   bridge-1 ──┼──▶  identical ciphertext, same nanosecond
   bridge-2 ──┘
                              │
                              ▼
              ┌───────────────────────────────┐
              │ SHA-256 → IDENTICAL hash      │
              │ on all three threads          │
              └───────────────┬───────────────┘
                              ▼
              ┌───────────────────────────────┐
              │  seen.putIfAbsent(hash, now)  │
              │        ★ ATOMIC ★             │
              └───┬───────────┬───────────┬───┘
        returns   │           │           │   returns
        null      │           │           │   Instant
        (1 thread)│           │           │   (2 threads)
                  ▼           ▼           ▼
         ┌────────────┐  ┌─────────┐  ┌─────────┐
         │  decrypt   │  │DUPLICATE│  │DUPLICATE│
         │  freshness │  │_DROPPED │  │_DROPPED │
         │  SETTLE    │  │         │  │         │
         └──────┬─────┘  │ 0 work  │  │ 0 work  │
                │        └─────────┘  └─────────┘
                ▼
   ┌──────────────────────────────────────────┐
   │ 1 debit · 1 credit · 1 ledger row        │
   │ alice −₹100   bob +₹100                  │
   └──────────────────────────────────────────┘

  TEST STRUCTURE
  ────────────────────────────────────────────────────────────────
   3 threads all block on a CountDownLatch, released TOGETHER —
   maximising genuine contention rather than accidental serialisation.

   ASSERTS:  settled == 1
             duplicates == 2
             alice debited EXACTLY once
             bob credited EXACTLY once

  WHY THIS GENERALISES TO ANY N
  ────────────────────────────────────────────────────────────────
   putIfAbsent guarantees single-winner semantics for ALL N.
   Three is simply enough to demonstrate it.
```

---

## 15. Flow 11 · Replay attack

```
   ATTACKER captured a valid ciphertext (they were a carrier).
   They re-submit it later. Three cases:

 ┌─────────────────────────────────────────────────────────────────────┐
 │ CASE A — within the 24h idempotency TTL                             │
 │                                                                     │
 │   replay ──▶ STAGE 2 ──▶ hash ALREADY CLAIMED                       │
 │                     ──▶ DUPLICATE_DROPPED           ✓ DEFENDED      │
 └─────────────────────────────────────────────────────────────────────┘

 ┌─────────────────────────────────────────────────────────────────────┐
 │ CASE B — after 24h; cache evicted, but signedAt is now stale        │
 │                                                                     │
 │   replay ──▶ STAGE 2 ──▶ claim SUCCEEDS (evicted)                   │
 │          ──▶ STAGE 3 ──▶ decrypt OK                                 │
 │          ──▶ STAGE 4 ──▶ age > 86400s                               │
 │                     ──▶ INVALID / stale_packet      ✓ DEFENDED      │
 └─────────────────────────────────────────────────────────────────────┘

 ┌─────────────────────────────────────────────────────────────────────┐
 │ CASE C — cache cleared by RESTART, packet still fresh               │
 │                                                                     │
 │   replay ──▶ STAGE 2 ──▶ claim SUCCEEDS (cache gone)                │
 │          ──▶ STAGE 3 ──▶ decrypt FAILS                              │
 │                          because the RSA KEYPAIR WAS REGENERATED    │
 │                     ──▶ INVALID / decryption_failed                 │
 │                                                                     │
 │   ⚠ DEFENDED ONLY BY ACCIDENT.                                      │
 │     With PERSISTENT keys + a LOST cache, this replay WOULD SETTLE   │
 │     a second time for the rest of the freshness window.             │
 │     Final backstop: UNIQUE(packetHash) in the database.             │
 └─────────────────────────────────────────────────────────────────────┘

  THE TWO WINDOWS MUST STAY ALIGNED
  ─────────────────────────────────────────────────────────────────────
    upi.mesh.idempotency-ttl-seconds = 86400   ◀─┐ these must be
    upi.mesh.packet-max-age-seconds  = 86400   ◀─┘ EQUAL (or cache ≥ age)

    If the cache TTL were SHORTER than the freshness window, a packet
    could be FORGOTTEN by the cache while STILL PASSING the freshness
    check — reopening case C by configuration.

    ⚠ CHANGING ONE WITHOUT THE OTHER IS A SECURITY REGRESSION.
```

---

## 16. Flow 12 · Double-spend

**Not a bug. A fundamental limit of the concept. Stated so nobody is surprised.**

```
   Alice has ₹500. She is offline. She goes to two basements.

   BASEMENT A                            BASEMENT B
   ┌─────────────────────┐               ┌─────────────────────┐
   │ Alice pays Bob ₹500 │               │ Alice pays Carol    │
   │ packet P1 created   │               │ ₹500                │
   │ nonce = n1          │               │ packet P2 created   │
   │ VALID ciphertext    │               │ nonce = n2          │
   │                     │               │ VALID ciphertext    │
   │ Bob hands over      │               │                     │
   │ goods 📦            │               │ Carol hands over    │
   └──────────┬──────────┘               │ goods 📦            │
              │                          └──────────┬──────────┘
              │                                     │
              │   different nonce → different       │
              │   ciphertext → DIFFERENT HASH       │
              │   → dedup does NOT catch this       │
              │                                     │
              ▼                                     ▼
        ┌─────────────────────────────────────────────────┐
        │              BACKEND — whichever arrives first  │
        └─────────────────────────────────────────────────┘
              │                                     │
       P1 arrives first                      P2 arrives second
              ▼                                     ▼
        ┌──────────────┐                    ┌──────────────────┐
        │ balance 500  │                    │ balance NOW 0    │
        │ >= 500  ✓    │                    │ 0 >= 500  ✗      │
        │ SETTLED      │                    │ REJECTED         │
        │ Bob +₹500    │                    │ Carol gets ₹0    │
        └──────────────┘                    └──────────────────┘

   OUTCOME: Alice obtained goods from TWO people and paid ONE.
            Carol is out ₹500 with no recourse.

   ┌──────────────────────────────────────────────────────────────────┐
   │ WHY THIS CANNOT BE FIXED IN SOFTWARE ALONE                       │
   │                                                                  │
   │   Preventing it requires the SENDER'S DEVICE to prove, offline,  │
   │   that funds are available AND not already committed elsewhere.  │
   │   That needs a HARDWARE SECURE ELEMENT holding a pre-funded      │
   │   balance that decrements locally and cannot be rolled back.     │
   │                                                                  │
   │   THIS IS EXACTLY WHY UPI LITE EXISTS.                           │
   │                                                                  │
   │ DETECTION (possible today):                                      │
   │   a pattern of REJECTED rows attributable to one sender is a     │
   │   strong abuse signal. Detection ≠ prevention.                   │
   └──────────────────────────────────────────────────────────────────┘

   PRODUCT RULE THAT FOLLOWS:
     suitable for LOW-VALUE, HIGH-TRUST payments (a friend, a known vendor)
     NOT suitable for payments to strangers
```

---

# Part D — Operational flows

## 17. Flow 13 · Mesh reset

```
   POST /api/mesh/reset
          │
          ├──▶ MeshSimulatorService.resetMesh()
          │      every device.clear()  → all heldPackets emptied
          │
          └──▶ IdempotencyService.clear()
                 seen.clear()          → cache size back to 0

   ┌──────────────────────────────────────────────────────────────┐
   │ EXPLICITLY *NOT* CLEARED:                                    │
   │   · account balances                                         │
   │   · the transaction ledger                                   │
   │                                                              │
   │ This is CORRECT — a settled payment is FINAL. Resetting a    │
   │ simulator must never unwind real money.                      │
   └──────────────────────────────────────────────────────────────┘

   ⚠ DEMO-ONLY HAZARD: clearing the cache means an already-settled
     packet could, if re-injected, settle AGAIN. This is a demo
     affordance, not production behaviour.
```

---

## 18. Flow 14 · Cache eviction

```
   @Scheduled(fixedDelay = 60_000)    every 60 seconds, forever
          │
          ▼
   ┌──────────────────────────────────────────────────────┐
   │ cutoff = now − ttlSeconds        (default 86400)     │
   │ seen.entrySet().removeIf(e -> e.getValue() < cutoff) │
   └──────────────────────────────────────────────────────┘

   PURPOSE: bound memory. Without eviction the map grows without
            limit for the entire process lifetime.

   TIMELINE OF ONE HASH
   ────────────────────────────────────────────────────────────────
     t=0       claimed        ──▶ any replay = DUPLICATE_DROPPED
     t=0..24h  remembered     ──▶ any replay = DUPLICATE_DROPPED
     t=24h     evicted        ──▶ cache no longer remembers it
     t=24h+    but signedAt is now stale ──▶ INVALID / stale_packet

     ★ The handover at t=24h is SEAMLESS *only because* the two
       windows are equal. See Flow 11.
```

---

## 19. Flow 15 · Dashboard polling

```
   BROWSER  http://localhost:8080
      │
      ├── GET /                    → DashboardController → dashboard.html
      │
      ├── GET /api/mesh/state      ┌────────────────────────────────────┐
      │                            │ devices[] { deviceId, hasInternet, │
      │                            │   packetCount, packetIds[] }       │
      │                            │ idempotencyCacheSize               │
      │                            └────────────────────────────────────┘
      │
      ├── GET /api/accounts        ┌────────────────────────────────────┐
      │                            │ every VPA, holder, LIVE balance    │
      │                            └────────────────────────────────────┘
      │
      └── GET /api/transactions    ┌────────────────────────────────────┐
                                   │ last 20 rows, newest first,        │
                                   │ INCLUDING status=REJECTED          │
                                   └────────────────────────────────────┘

   PURPOSE: make every mechanism DIRECTLY OBSERVABLE.
            A reviewer should see idempotency working without
            ever opening a log file.
```

---

# Part E — Reference

## 20. State machines

### 20a. Packet lifecycle

```
        CREATED
       (encrypted on the sender phone, ttl = 5)
           │
           │ inject()
           ▼
        HELD ◀────────────────┐
       (on one device)        │ gossipOnce() copies it,
           │                  │ ttl − 1 on the copy
           ├──────────────────┘
           │
           │ the holder has internet AND flush is triggered
           ▼
       UPLOADED
           │
           ▼
      ┌────────────────────────────────────┐
      │        INGESTION PIPELINE          │
      └───┬────────┬─────────┬─────────┬────┘
          │        │         │         │
          ▼        ▼         ▼         ▼
      SETTLED  REJECTED  DUPLICATE_  INVALID
               (valid,    DROPPED
               no funds)
          │        │         │         │
          └────────┴─────────┴─────────┘
                      │
                      ▼
                  TERMINAL
        (the bridge may delete its local copy)

  DEAD END:  ttl reaches 0 while no holder has internet
             ──▶ STRANDED. The packet can never be delivered.
                 The payment is silently lost.
```

### 20b. Transaction status

```
                 settle() called
                       │
           ┌───────────┴───────────┐
           │                       │
   balance >= amount        balance < amount
           │                       │
           ▼                       ▼
      ┌─────────┐            ┌──────────┐
      │ SETTLED │            │ REJECTED │
      └─────────┘            └──────────┘
       money moved            nothing moved
       row written            row written

   BOTH are APPEND-ONLY. Once written, NEVER modified.
   A REJECTED row is a real business event, not an error to discard —
   it is the primary signal for detecting attempted double-spend.
```

### 20c. Idempotency hash lifecycle

```
     UNKNOWN ──── claim() returns TRUE ────▶ CLAIMED
        ▲                                       │
        │                                       │ claim() returns FALSE
        │                                       │ for every subsequent call
        │                                       │
        │                                       ▼
        │                                  (repeatedly)
        │                                   DROPPED
        │                                       │
        └───── evictExpired() after TTL ────────┘
               or clear() via /api/mesh/reset
```

---

## 21. Data transformation chain

Follow one payment through every representation it takes.

```
 [1] USER INPUT
     alice@demo → bob@demo, ₹500.00, PIN 1234

           │  DemoService.createPacket()
           ▼
 [2] PaymentInstruction  (Java object, cleartext, ON THE PHONE ONLY)
     { senderVpa:"alice@demo", receiverVpa:"bob@demo",
       amount:500.00, pinHash:"03ac6742…",
       nonce:"7c9e6679-…", signedAt:1755244800000 }

           │  Jackson writeValueAsBytes
           ▼
 [3] JSON BYTES   ~180 bytes

           │  AES-256-GCM  (fresh key + random IV)
           ▼
 [4] AES CIPHERTEXT + 16-byte AUTH TAG

           │  prepend RSA-OAEP(AES key) and the IV
           ▼
 [5] BINARY BLOB
     [256 B RSA key][12 B IV][ct + 16 B tag]      = 284 B minimum

           │  Base64
           ▼
 [6] ciphertext STRING  "MIIBIjANBgkq…"      ◀── THIS is what strangers hold
                                                 THIS is what is hashed

           │  wrap
           ▼
 [7] MeshPacket JSON  { packetId, ttl, createdAt, ciphertext }
                                                 ◀── THIS crosses the air

           │  ══ THE TRUST BOUNDARY ══
           ▼
 [8] SHA-256(ciphertext) → "a3f8c9d2…"      ◀── THE IDEMPOTENCY KEY

           │  RSA-OAEP unwrap → AES-GCM decrypt + VERIFY TAG
           ▼
 [9] PaymentInstruction  (recovered — identical to [2])

           │  SettlementService
           ▼
 [10] LEDGER
      accounts:      alice 5000.00 → 4500.00
                     bob   1000.00 → 1500.00
      transactions:  { id, packetHash:"a3f8c9d2…", amount:500.00,
                       status:SETTLED, bridgeNodeId, hopCount,
                       signedAt, settledAt }
```

**The gap between `signedAt` and `settledAt` is the defining property of this
product.** It is how long the receiver held an unsettled IOU, and it is the
number any real deployment must monitor.

---

## 22. Complete end-to-end trace

One payment, every component, in order.

```
 t=0     USER            fills the dashboard form: alice → bob, ₹500, PIN 1234
   │
 t=1     ApiController   POST /api/demo/send
   │                     → demo.createPacket(...)
   │
 t=2     DemoService     pinHash = SHA-256("1234")
   │                     nonce   = UUID
   │                     signedAt= now
   │                     → PaymentInstruction
   │
 t=3     HybridCrypto    AES-256 key ← KeyGenerator      (fresh)
   │                     IV 12 B     ← SecureRandom      (random)
   │                     AES-GCM encrypt → ct + tag
   │                     RSA-OAEP encrypt(AES key)       (server public key)
   │                     concat + Base64 → ciphertext
   │
 t=4     DemoService     MeshPacket { packetId, ttl=5, createdAt, ciphertext }
   │
 t=5     MeshSimulator   inject("phone-alice", packet)
   │                     log: "Packet 7c9e6679 injected at phone-alice (TTL=5)"
   │
 ─────── DASHBOARD: phone-alice holds 1 packet ───────────────────────────
   │
 t=6     USER            clicks "Run Gossip Round"
   │
 t=7     MeshSimulator   snapshot all devices
   │                     alice shares with 4 others, each copy ttl=4
   │                     log: "Gossip round complete: 4 packet transfers"
   │
 ─────── DASHBOARD: all 5 devices hold 1 packet ─────────────────────────
   │
 t=8     USER            clicks "Bridges Upload"
   │
 t=9     MeshSimulator   collectBridgeUploads()
   │                     only phone-bridge has hasInternet=true → 1 upload
   │
 t=10    ApiController   parallelStream → bridge.ingest(packet,
   │                                       "phone-bridge", hopCount=1)
   │
 ═══════════ THE PRODUCTION PIPELINE BEGINS ═════════════════════════════
   │
 t=11    BridgeIngestion STAGE 1  packetHash = SHA-256(ciphertext)
   │                                         = "a3f8c9d2…"
   │
 t=12    Idempotency     STAGE 2  putIfAbsent("a3f8c9d2…", now)
   │                              → returns null → CLAIMED ✓
   │
 t=13    HybridCrypto    STAGE 3  split blob
   │                              RSA-OAEP decrypt → AES key
   │                              AES-GCM decrypt + VERIFY TAG ✓
   │                              Jackson → PaymentInstruction
   │
 t=14    BridgeIngestion STAGE 4  age = now − signedAt = 14 s
   │                              14 < 86400 ✓  and  14 > −300 ✓
   │
 t=15    Settlement      STAGE 5  @Transactional BEGIN
   │                              load alice (5000.00), load bob (1000.00)
   │                              amount 500.00 > 0 ✓
   │                              5000.00 >= 500.00 ✓
   │                              alice → 4500.00
   │                              bob   → 1500.00
   │                              INSERT transactions (… status=SETTLED)
   │                              COMMIT
   │                              log: "SETTLED ₹500.00 from alice@demo
   │                                    to bob@demo (packetHash=a3f8c9d2…,
   │                                    bridge=phone-bridge, hops=1)"
   │
 t=16    ApiController   { outcome:"SETTLED", packetHash:"a3f8c9d2…",
   │                       reason:null, transactionId:1 }
   │
 ─────── DASHBOARD: alice ₹4500 · bob ₹1500 · 1 SETTLED ledger row ──────
   │
 t=17    USER            clicks "Bridges Upload" AGAIN
   │
 t=18    BridgeIngestion STAGE 1  same ciphertext → same hash "a3f8c9d2…"
   │
 t=19    Idempotency     STAGE 2  putIfAbsent → returns the EXISTING Instant
   │                              → NOT null → DUPLICATE
   │                              log: "DUPLICATE packet a3f8c9d2 from
   │                                    bridge phone-bridge — dropped"
   │
 t=20    ApiController   { outcome:"DUPLICATE_DROPPED", … }
   │
 ─────── DASHBOARD: BALANCES UNCHANGED ✓ ───────────────────────────────
         ★ This is exactly-once settlement, observable in the UI.
```

---

## 23. How to run — flowchart

```
                        ┌─────────────────────┐
                        │  java -version      │
                        └──────────┬──────────┘
                                   ▼
                          ┌─────────────────┐
                          │ JDK 17 or newer?│
                          └───┬─────────┬───┘
                         NO   │         │   YES
                              ▼         ▼
        ┌──────────────────────────┐   ┌──────────────────────────────┐
        │ Windows:                 │   │ Open a terminal in the       │
        │  winget install          │   │ project folder               │
        │   EclipseAdoptium.       │   └──────────────┬───────────────┘
        │   Temurin.17.JDK         │                  │
        │ Mac:  brew install       │                  │
        │        openjdk@17        │                  │
        │ Linux: apt install       │                  │
        │        openjdk-17-jdk    │                  │
        │ or download adoptium.net │                  │
        └────────────┬─────────────┘                  │
                     └────────────────────────────────┤
                                                      ▼
                          ┌───────────────────────────────────────────┐
                          │  WINDOWS  (PowerShell)                    │
                          │     .\mvnw.cmd spring-boot:run            │
                          │                                           │
                          │  MAC / LINUX                              │
                          │     ./mvnw spring-boot:run                │
                          └──────────────────┬────────────────────────┘
                                             ▼
                          ┌───────────────────────────────────────────┐
                          │ FIRST RUN: downloads Maven (~10 MB) then  │
                          │ dependencies (~80 MB). 2–3 minutes.       │
                          │ LATER RUNS: ~5 seconds.                   │
                          └──────────────────┬────────────────────────┘
                                             ▼
                          ┌───────────────────────────────────────────┐
                          │ Wait for:                                 │
                          │   "Started UpiMeshApplication in X.XXXs"  │
                          └──────────────────┬────────────────────────┘
                                             ▼
                          ┌───────────────────────────────────────────┐
                          │  OPEN  http://localhost:8080              │
                          └──────────────────┬────────────────────────┘
                                             ▼
        ┌────────────────────────────────────────────────────────────────────┐
        │  THE DEMO SCRIPT — click in this order                             │
        │                                                                    │
        │   1. 📤 Inject into Mesh    → phone-alice holds 1                  │
        │   2. 🔄 Run Gossip Round    → all 5 devices hold 1, 4 transfers    │
        │   3. 🔄 Run Gossip Round    → 0 transfers (saturated — expected)   │
        │   4. 📡 Bridges Upload      → SETTLED, alice ₹4500, bob ₹1500      │
        │   5. 📡 Bridges Upload AGAIN→ DUPLICATE_DROPPED, BALANCES UNCHANGED│
        │                               ★ THIS IS THE MONEY SHOT             │
        │   6. ♻  Reset Mesh          → devices 0, cache 0, LEDGER KEPT      │
        └────────────────────────────────────────┬───────────────────────────┘
                                                 ▼
        ┌────────────────────────────────────────────────────────────────────┐
        │  RUN THE TESTS                                                     │
        │     .\mvnw.cmd test                    (Windows)                   │
        │     ./mvnw test                        (Mac/Linux)                 │
        │                                                                    │
        │  THE HEADLINE TEST — 3 bridges, 1 packet, simultaneous:            │
        │     .\mvnw.cmd test -Dtest=IdempotencyConcurrencyTest              │
        └────────────────────────────────────────┬───────────────────────────┘
                                                 ▼
        ┌────────────────────────────────────────────────────────────────────┐
        │  INSPECT THE DATABASE                                              │
        │     http://localhost:8080/h2-console                               │
        │     JDBC URL : jdbc:h2:mem:upimesh                                 │
        │     User     : sa            Password: (empty)                     │
        │                                                                    │
        │     SELECT * FROM transactions ORDER BY id DESC;                   │
        │     SELECT status, COUNT(*) FROM transactions GROUP BY status;     │
        └────────────────────────────────────────────────────────────────────┘


  TROUBLESHOOTING
  ───────────────────────────────────────────────────────────────────────────
   'mvnw.cmd' is not recognized   →  prefix with .\   →  .\mvnw.cmd
   java: command not found        →  install JDK 17+, reopen the terminal
   Port 8080 already in use       →  change server.port in
                                     src/main/resources/application.properties
   First run seems to hang        →  it is downloading. Give it 2–3 minutes.
   Gossip round 2 shows 0         →  CORRECT. The mesh is already saturated.
```

---

*End of document. See [`PRD.md`](PRD.md) for the written specification and
[`README.md`](README.md) for the guided walkthrough.*
