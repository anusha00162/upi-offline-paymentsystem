# UPI Offline Mesh

**Send money with no internet. The payment hops between strangers' phones — none
of whom can read it — until one of them walks outside, gets signal, and delivers
it. It settles exactly once, no matter how many phones deliver it.**

A Spring Boot backend plus a software simulator of the mesh, so you can run the
entire system on one laptop with no Bluetooth hardware and no setup beyond a JDK.

```
   BASEMENT · NO SIGNAL                              OUTSIDE
   ┌─────────────────────────────────────────┐
   │  Alice ──▶ stranger ──▶ stranger ──▶ bridge ────▶ 📶 ──▶ BACKEND
   │   pays      cannot       cannot        walks              decrypts
   │   Bob       read it      read it       outside            settles once
   │   ₹500                                                    ✓
   └─────────────────────────────────────────┘
```

---

## Documentation map

This project has three documents. Start wherever suits you.

| Document | What it gives you | Read it if |
|---|---|---|
| **README.md** ← you are here | Run it in 2 minutes, then understand every piece | You want to *use* and *understand* the project |
| **[FLOWS.md](FLOWS.md)** | Every flow drawn as a diagram — 23 sections, ASCII, no tooling needed | You learn visually, or you're presenting this |
| **[PRD.md](PRD.md)** | Full product requirements: goals, personas, 37 functional requirements, threat model, roadmap | You want the formal specification |

---

## Table of Contents

1. [Run it in 2 minutes](#1-run-it-in-2-minutes)
2. [The demo script — click these in order](#2-the-demo-script--click-these-in-order)
3. [What problem is this actually solving?](#3-what-problem-is-this-actually-solving)
4. [How it works — the whole system in one read](#4-how-it-works--the-whole-system-in-one-read)
5. [The three hard problems, and the exact code that solves them](#5-the-three-hard-problems-and-the-exact-code-that-solves-them)
6. [Every flow, end to end](#6-every-flow-end-to-end)
7. [File-by-file walkthrough](#7-file-by-file-walkthrough)
8. [API reference](#8-api-reference)
9. [Tests](#9-tests)
10. [Configuration](#10-configuration)
11. [Inspect the database](#11-inspect-the-database)
12. [What's simulated vs. what's production-shaped](#12-whats-simulated-vs-whats-production-shaped)
13. [Honest limitations](#13-honest-limitations)
14. [Troubleshooting](#14-troubleshooting)
15. [Glossary](#15-glossary)

---

## 1. Run it in 2 minutes

### Prerequisites

**JDK 17 or newer. That is the entire list.** No database, no Redis, no Maven
install — the wrapper handles Maven, and the database is in-memory.

Check what you have:

```bash
java -version
```

If that fails or shows below 17:

| OS | Install |
|---|---|
| Windows | `winget install EclipseAdoptium.Temurin.17.JDK` |
| macOS | `brew install openjdk@17` |
| Linux | `sudo apt install openjdk-17-jdk` |
| Any | Download from [adoptium.net](https://adoptium.net) |

### Start the server

**Windows (PowerShell)** — the `.\` prefix is required:

```powershell
.\mvnw.cmd spring-boot:run
```

**macOS / Linux:**

```bash
./mvnw spring-boot:run
```

> **First run takes 2–3 minutes.** It downloads Maven (~10 MB) then dependencies
> (~80 MB). It is not frozen. Every run after that starts in about 5 seconds.

### Open it

Wait for this line:

```
Started UpiMeshApplication in 4.812 seconds
```

Then open **<http://localhost:8080>**.

You get a dark dashboard with four buttons, a live mesh view, account balances,
and the transaction ledger. Stop the server with `Ctrl+C`.

### Run the tests

```powershell
.\mvnw.cmd test          # Windows
./mvnw test              # macOS / Linux
```

---

## 2. The demo script — click these in order

Six clicks. Step 5 is the one that matters.

### Step 1 · Inject into Mesh 📤

Pick sender, receiver, amount, PIN. Click **Inject into Mesh**.

The server pretends to be Alice's phone. It builds a payment instruction with a
fresh nonce and a timestamp, encrypts it with the server's RSA public key, wraps
it in a mesh packet with TTL 5, and hands it to `phone-alice`.

**You will see:** `phone-alice` now holds 1 packet. The response shows the first
64 characters of the ciphertext — deliberately, so you can see that it's opaque.

### Step 2 · Run Gossip Round 🔄

Click it once.

Every device that holds a packet broadcasts it to every device in range. TTL
decrements by one on each copy.

**You will see:** all 5 devices now hold the packet. `4 transfers`.

### Step 3 · Run Gossip Round again 🔄

Click it a second time.

**You will see: `0 transfers`.** This is correct and worth understanding — every
device already holds this packet id, so the local dedup guard blocks
re-delivery. The mesh is saturated. Nothing more will happen no matter how many
times you click.

### Step 4 · Bridges Upload to Backend 📡

`phone-bridge` is the only device with `hasInternet = true`. This simulates it
walking outside and getting 4G. It POSTs everything it holds to
`/api/bridge/ingest`.

**You will see:** outcome `SETTLED`. Alice ₹5000 → ₹4500. Bob ₹1000 → ₹1500. A
new row in the ledger.

### Step 5 · Bridges Upload AGAIN 📡 — ★ the money shot

Click the exact same button a second time.

**You will see:** outcome `DUPLICATE_DROPPED`. **The balances do not move.**

That is exactly-once settlement, visible in the UI without opening a log file.
The server recognised the identical ciphertext and refused to process it — before
it even attempted decryption.

### Step 6 · Reset Mesh ♻

Clears all devices and the idempotency cache. **Balances and the ledger are
preserved** — a settled payment is final, and a simulator reset must never unwind
real money.

### Want to see three bridges collide?

The default mesh has exactly **one** bridge, so a normal flush is a single
upload. To see genuine concurrent duplicates, run the test that forces three
simultaneous deliveries:

```powershell
.\mvnw.cmd test -Dtest=IdempotencyConcurrencyTest
```

Or add more `hasInternet = true` devices in
`MeshSimulatorService.seedDefaultDevices()`.

---

## 3. What problem is this actually solving?

### The situation

You're in a basement, a metro tunnel, a rural dead zone, a stadium with congested
cells, or a power-cut area. You need to pay someone standing in front of you. UPI
requires the payer to reach NPCI's servers. No connectivity means the payment
cannot even be initiated.

### Why existing options fall short

| Option | Why it doesn't cover this |
|---|---|
| Cash | Not always carried, no digital record, change-making friction |
| UPI Lite | Needs pre-funding while online, capped balance, still needs periodic connectivity |
| `*99#` USSD | Needs cellular signal — exactly what's missing in a basement |
| "I'll pay you later" | No record, no enforcement, no settlement |

### The core technical problem

If the payer has no path to the internet, some **other** device has to carry the
instruction there eventually. That device belongs to a stranger. Three problems
appear at once, and all three must be solved:

| | Problem | If unsolved |
|---|---|---|
| **P1** | The stranger's phone holds your payment | They read the amount, the parties, the PIN — or change ₹500 to ₹50,000 |
| **P2** | Mesh gossip is deliberately redundant, so many phones hold the same packet | Three of them upload at once and you're debited ₹1500 instead of ₹500 |
| **P3** | An attacker who carried your packet kept a copy | They replay it next week and drain your account |

This project solves all three. Section 5 shows the exact code for each.

---

## 4. How it works — the whole system in one read

### 4.1 The architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       SENDER PHONE  (fully offline)                     │
│                                                                         │
│  PaymentInstruction { senderVpa, receiverVpa, amount,                   │
│                       pinHash, nonce, signedAt }                        │
│              │                                                          │
│              ▼  encrypt with the SERVER's RSA public key                │
│                 (cached earlier, while online)                          │
│                                                                         │
│  MeshPacket { packetId, ttl, createdAt, ciphertext }                    │
└──────────────────────────────────────┬──────────────────────────────────┘
                                       │  Bluetooth gossip
                                       ▼
        ┌─────────┐  hop   ┌─────────┐  hop   ┌─────────┐
        │stranger1│ ─────▶ │stranger2│ ─────▶ │ bridge  │ ◀── walks outside,
        └─────────┘        └─────────┘        └────┬────┘     gets 4G
         cannot read        cannot read            │
                                                   ▼  HTTPS POST
┌─────────────────────────────────────────────────────────────────────────┐
│                    SPRING BOOT BACKEND  (this project)                  │
│                                                                         │
│  POST /api/bridge/ingest                                                │
│       │                                                                 │
│       ▼                                                                 │
│  [1] hash the ciphertext (SHA-256)                                      │
│       │                                                                 │
│       ▼                                                                 │
│  [2] IdempotencyService.claim(hash)                                     │
│       │      atomic putIfAbsent — Redis SETNX equivalent.               │
│       │      DUPLICATES DIE HERE, before any work is done.              │
│       ▼                                                                 │
│  [3] HybridCryptoService.decrypt(ciphertext)                            │
│       │      RSA-OAEP unwraps the AES key; AES-GCM decrypts AND         │
│       │      verifies the auth tag — any tampering throws.              │
│       ▼                                                                 │
│  [4] freshness check: is signedAt within the last 24 hours?             │
│       │                                                                 │
│       ▼                                                                 │
│  [5] SettlementService.settle()                                         │
│         @Transactional: debit sender, credit receiver, write ledger     │
│         @Version on Account = optimistic locking (defence in depth)     │
│         UNIQUE(packetHash) on transactions = final backstop             │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 The trust boundary — the idea everything else follows from

```
        UNTRUSTED  (strangers' phones)      ║       TRUSTED  (this backend)
                                            ║
   A carrier CAN see:                       ║   Only here:
     packetId    ← they can rewrite it      ║     the RSA PRIVATE key
     ttl         ← they can rewrite it      ║     the ledger
     createdAt   ← they can rewrite it      ║     the idempotency cache
     ciphertext  ← OPAQUE, tamper-evident   ║
                                            ║   Visible after decryption:
   A carrier CANNOT see:                    ║     senderVpa, receiverVpa,
     who paid whom · the amount · the PIN   ║     amount, pinHash,
     the nonce   · the signing time         ║     nonce, signedAt
                                            ║
   A carrier CAN still:                     ║
     drop the packet  → non-delivery        ║   ★ THE RULE:
     delay the packet → late settlement     ║   never trust a value that
     rewrite outer fields → harmless        ║   lives outside the ciphertext
```

**That rule is why the idempotency key is `SHA-256(ciphertext)` and not
`packetId`.** `packetId` sits on the untrusted side of the line.

### 4.3 The layers

```
PRESENTATION   dashboard.html · DashboardController
HTTP           ApiController — /api/demo/* /api/mesh/* /api/bridge/ingest
SIMULATION     DemoService (the sender phone) · MeshSimulatorService · VirtualDevice
INGESTION      BridgeIngestionService · IdempotencyService        ← production logic
CRYPTO         HybridCryptoService · ServerKeyHolder              ← production logic
SETTLEMENT     SettlementService (@Transactional)                 ← production logic
PERSISTENCE    Account (@Version) · Transaction (UNIQUE) · H2
```

The three layers marked *production logic* ship as-is. The simulation layer is
what an Android app plus real BLE would replace.

---

## 5. The three hard problems, and the exact code that solves them

### Problem 1 · Untrusted intermediates → hybrid encryption

A stranger's phone is carrying your transaction. Stop them reading it or changing
it.

**Solution: RSA-OAEP + AES-256-GCM.**

RSA-2048 with OAEP-SHA256 padding can only encrypt **190 bytes**. Our JSON
payload is already around 300, and a production payload carrying a device
certificate would be far larger. So we use the standard hybrid construction — the
same one TLS, PGP and Signal use:

1. Generate a **fresh AES-256 key for this packet only**.
2. Encrypt the JSON with **AES-256-GCM** (fast, and *authenticated*).
3. Encrypt just the 32-byte AES key with **RSA-OAEP**.
4. Concatenate and base64:

```
byte 0                  255 256    267 268                        N
  ├────────────────────────┼─────────┼───────────────────────────────┤
  │ RSA-OAEP encrypted     │ GCM IV  │ AES-GCM ciphertext + tag      │
  │ AES-256 session key    │ random  │ payload + 16-byte auth tag    │
  │ 256 bytes              │ 12 bytes│ variable                      │
  └────────────────────────┴─────────┴───────────────────────────────┘
   minimum valid length = 256 + 12 + 16 = 284 bytes
```

**Why GCM specifically, and not CBC?** GCM is *authenticated* encryption. CBC
gives you confidentiality only — an attacker flips a bit, decryption "succeeds",
and the server acts on garbage an attacker shaped. With GCM, a single flipped bit
anywhere makes tag verification fail and decryption throw. The server cannot be
tricked into processing tampered data. When untrusted carriers hold your packets,
integrity is not optional.

→ `HybridCryptoService.java`

### Problem 2 · The duplicate storm → atomic compare-and-set

Three bridges hold the same packet. All three walk outside at the same instant.
All three POST within milliseconds. Process all three naively and the sender is
debited ₹1500.

**Solution: claim the ciphertext hash atomically, before doing anything else.**

```java
// IdempotencyService.java
Instant prev = seen.putIfAbsent(packetHash, now);
return prev == null;   // true = first claimer, false = duplicate
```

`ConcurrentHashMap.putIfAbsent` is atomic. If 100 threads call it in the same
nanosecond, **exactly one** returns `null`. Only that thread proceeds to decrypt
and settle. Everyone else short-circuits to `DUPLICATE_DROPPED`.

**Why hash the ciphertext, not the packetId, and not the cleartext?**

| Candidate key | Why not |
|---|---|
| `packetId` | Sits outside the authenticated envelope. A malicious carrier rewrites it, two copies get different ids, dedup is bypassed, sender is double-debited. |
| The decrypted payload | Requires an RSA private-key operation first — orders of magnitude more expensive than SHA-256. A duplicate storm would then cost one RSA op per copy, turning mesh redundancy into a DoS vector. |
| **The ciphertext** ✓ | Cannot be altered without breaking the GCM tag. Cheap to hash. The only field on the wire that is safe to key on. |

**Why do identical deliveries produce identical hashes?** Not because encryption
is deterministic — it isn't. Every call to `encrypt()` generates a fresh AES key
and a random IV, so encrypting the same instruction twice gives *different*
ciphertexts. Copies hash identically because the mesh copies the ciphertext
string **byte-for-byte** as it propagates:

```java
// MeshSimulatorService.gossipOnce()
copy.setCiphertext(pkt.getCiphertext());   // unchanged, every hop
```

Every copy of one packet is literally the same bytes. A replay is likewise a
byte-identical copy. Two *separate* payments — even Alice paying Bob ₹100 twice —
encrypt to different bytes and hash differently, so both settle correctly. That's
what the **nonce** is for: it guarantees two legitimate payments never collide,
while a replay of one specific packet always does.

**In production**, this `ConcurrentHashMap` becomes Redis: `SET key NX EX 86400`.
Identical semantics, distributed across replicas.

**Defence in depth:** `transactions.packet_hash` also carries a unique index. If
the cache layer ever fails entirely, the database rejects the second settlement.

→ `IdempotencyService.java`, `BridgeIngestionService.java`

### Problem 3 · Replay attacks → freshness window + the cache

An attacker who captured a ciphertext weeks ago replays it whenever convenient.

**Solution: two layers that cover each other.**

1. **`signedAt` lives inside the encrypted payload.** The server rejects anything
   older than 24 hours. The attacker cannot extend a packet's life by editing
   `signedAt` — that breaks the GCM tag and the packet fails at decryption
   instead.
2. **The idempotency cache blocks every replay inside that window**, with a
   24-hour TTL of its own.

```java
long ageSeconds = (Instant.now().toEpochMilli() - instruction.getSignedAt()) / 1000;
if (ageSeconds > maxAgeSeconds) return invalid(hash, "stale_packet");   // > 24h
if (ageSeconds < -300)          return invalid(hash, "future_dated");   // clock skew
```

> ⚠ **The two windows must stay equal.** If the cache TTL were *shorter* than the
> freshness window, a packet could be forgotten by the cache while still passing
> the freshness check — and replay would work. Never change one without the other:
>
> ```properties
> upi.mesh.idempotency-ttl-seconds=86400   # must be >= packet-max-age-seconds
> upi.mesh.packet-max-age-seconds=86400
> ```

→ `BridgeIngestionService.java`

---

## 6. Every flow, end to end

Fifteen flows. Full diagrams for all of them are in **[FLOWS.md](FLOWS.md)**.

| # | Flow | Trigger | Outcome |
|---|---|---|---|
| 1 | **Startup** | `mvnw spring-boot:run` | RSA keypair generated, tables created, 4 accounts seeded, 5 devices seeded |
| 2 | **Key provisioning** | `GET /api/server-key` | Sender caches the public key **while still online** — the one step that needs internet |
| 3 | **Encryption** | `POST /api/demo/send` | Instruction built, hybrid-encrypted, wrapped in a packet, injected |
| 4 | **Gossip** | `POST /api/mesh/gossip` | Packets copied device to device, TTL − 1 per hop, byte-identical ciphertext |
| 5 | **Bridge upload** | `POST /api/mesh/flush` | Every internet-capable device uploads, in **parallel**, on purpose |
| 6 | **Ingestion pipeline** | `POST /api/bridge/ingest` | hash → claim → decrypt → freshness → settle |
| 7 | **Settlement** | pipeline stage 5 | `@Transactional` debit + credit + ledger insert |
| 8 | **Insufficient funds** | balance < amount | `REJECTED` outcome + `REJECTED` ledger row, no money moves |
| 9 | **Tamper detection** | modified ciphertext | `INVALID / decryption_failed`, ledger untouched |
| 10 | **Concurrent duplicates** | N bridges at once | Exactly 1 `SETTLED`, N−1 `DUPLICATE_DROPPED` |
| 11 | **Replay** | resubmitted packet | `DUPLICATE_DROPPED` inside 24h, `stale_packet` after |
| 12 | **Double-spend** | same funds, two basements | First settles, second `REJECTED` — see §13 |
| 13 | **Mesh reset** | `POST /api/mesh/reset` | Devices and cache cleared; **ledger and balances kept** |
| 14 | **Cache eviction** | `@Scheduled` every 60s | Entries older than the TTL removed, memory bounded |
| 15 | **Dashboard** | browser polling | Mesh state, balances, ledger, cache size |

### The pipeline in detail — flow 6

The ordering of these five stages is a security decision, not a convenience.

```
                    inbound MeshPacket
                            │
                            ▼
  ┌──────────────────────────────────────────────────────────┐
  │ STAGE 1 — hash the ciphertext                            │
  │   packetHash = SHA-256(ciphertext) → 64 hex chars        │
  └───────────────────────────┬──────────────────────────────┘
                              ▼
  ┌──────────────────────────────────────────────────────────┐
  │ STAGE 2 — claim the hash   ★ ATOMIC ★                    │
  │   seen.putIfAbsent(hash, now) == null ?                  │
  └───────────┬──────────────────────────────┬───────────────┘
        false │                              │ true
              ▼                              ▼
   ┌────────────────────┐   ┌──────────────────────────────────┐
   │ DUPLICATE_DROPPED  │   │ STAGE 3 — decrypt                │
   │                    │   │   RSA-OAEP unwrap the AES key    │
   │ zero further work: │   │   AES-GCM decrypt + VERIFY TAG   │
   │ no decrypt, no DB  │   └────────┬──────────────┬──────────┘
   └────────────────────┘     throws │              │ ok
                                     ▼              ▼
                     ┌───────────────────┐  ┌─────────────────────┐
                     │ INVALID           │  │ STAGE 4 — freshness │
                     │ decryption_failed │  │  age > 24h  → stale │
                     └───────────────────┘  │  age < −300s→ future│
                                            └──────┬───────┬──────┘
                                               fail│       │pass
                                                   ▼       ▼
                                        ┌──────────────┐ ┌──────────────┐
                                        │ INVALID      │ │ STAGE 5      │
                                        │ stale_packet │ │ SETTLE       │
                                        │ future_dated │ └──────────────┘
                                        └──────────────┘
```

**One honest note on stage 2.** The claim happens *before* validation. So if a
packet is claimed and then fails decryption, its hash stays claimed for the full
24 hours — a retry returns `DUPLICATE_DROPPED` rather than the real reason. For a
tampered packet that's desirable. For a genuine packet that failed transiently,
there's no second chance inside the window. Releasing the claim on failure would
reopen the very race this ordering exists to close. The current ordering favours
safety over retryability.

### Settlement's three independent safety layers — flow 7

```
LAYER 1   IdempotencyService.claim()        catches every duplicate, normal path
            └─ fails if: restart, or two JVM instances
LAYER 2   @Version on Account               catches concurrent writes to a row
            └─ fails if: the writes don't actually overlap
LAYER 3   UNIQUE(packetHash) on transactions catches duplicate settlement, always
            └─ fails if: never — this is the database saying no
```

Layer 1 is expected to catch everything. Layers 2 and 3 exist because "expected"
is not "guaranteed" — layer 1 is in-memory and process-local. Layer 3 is the one
still standing when the cache is gone entirely.

---

## 7. File-by-file walkthrough

```
upi-offline-mesh/
├── pom.xml                      Maven build · Spring Boot 3.3.5 · Java 17
├── mvnw · mvnw.cmd              Maven wrapper — no Maven install needed
├── README.md                    this file
├── FLOWS.md                     every flow, drawn
├── PRD.md                       full product requirements
│
└── src/main/
    ├── resources/
    │   ├── application.properties      H2, port 8080, the two TTL windows
    │   └── templates/dashboard.html    the interactive demo UI
    │
    └── java/com/demo/upimesh/
        ├── UpiMeshApplication.java     Spring Boot entry point
        │
        ├── model/                      ── DOMAIN ──
        │   ├── MeshPacket.java             Wire format. Outer fields untrusted,
        │   │                               ciphertext authenticated.
        │   ├── PaymentInstruction.java     The encrypted payload. nonce +
        │   │                               signedAt are the security-critical
        │   │                               fields.
        │   ├── Account.java                JPA entity. @Version = optimistic lock.
        │   │                               BigDecimal for money, never float.
        │   ├── Transaction.java            Append-only ledger.
        │   │                               UNIQUE(packetHash). SETTLED|REJECTED.
        │   ├── AccountRepository.java      Spring Data JPA
        │   └── TransactionRepository.java  findTop20ByOrderByIdDesc()
        │
        ├── crypto/                     ── CRYPTOGRAPHY ──  (production-shaped)
        │   ├── ServerKeyHolder.java        RSA-2048 keypair, generated at startup.
        │   │                               In production this lives in an HSM.
        │   └── HybridCryptoService.java    encrypt · decrypt · hashCiphertext.
        │                                   RSA-OAEP-SHA256 + AES-256-GCM.
        │
        ├── service/                    ── LOGIC ──
        │   ├── DemoService.java            Seeds accounts. createPacket() IS the
        │   │                               sender phone — this ports to Kotlin
        │   │                               almost unchanged.
        │   ├── VirtualDevice.java          One simulated phone. Holds packets.
        │   ├── MeshSimulatorService.java   Gossip protocol. The snapshot in
        │   │                               gossipOnce() is what makes one round
        │   │                               equal one hop.
        │   ├── IdempotencyService.java     ConcurrentHashMap = JVM-local Redis
        │   │                               SETNX. @Scheduled TTL eviction.
        │   ├── BridgeIngestionService.java THE PIPELINE. hash → claim → decrypt
        │   │                               → freshness → settle.
        │   └── SettlementService.java      @Transactional debit + credit + ledger.
        │
        ├── controller/                 ── HTTP ──
        │   ├── ApiController.java          All REST endpoints. meshFlush() uses
        │   │                               parallelStream deliberately, to make
        │   │                               the idempotency race real.
        │   └── DashboardController.java    GET / → dashboard.html
        │
        └── config/
            └── AppConfig.java              @EnableScheduling — arms cache eviction

src/test/java/com/demo/upimesh/
└── IdempotencyConcurrencyTest.java     3 tests: round-trip, tamper, and the
                                        3-bridges-at-once headline test.
```

---

## 8. API reference

### The production endpoint

`POST /api/bridge/ingest` is the only endpoint a real bridge node would ever
call. Everything else is demo scaffolding.

**Request**

```http
POST /api/bridge/ingest HTTP/1.1
Content-Type: application/json
X-Bridge-Node-Id: phone-bridge-42        ; optional, defaults to "unknown"
X-Hop-Count: 3                           ; optional, defaults to 0

{
  "packetId":   "550e8400-e29b-41d4-a716-446655440000",
  "ttl":        2,
  "createdAt":  1730000000000,
  "ciphertext": "base64-encoded-RSA-and-AES-blob"
}
```

**Response** — always HTTP 200; the real outcome is in the body:

```json
{
  "outcome":       "SETTLED",
  "packetHash":    "a3f8c9d2...",
  "reason":        null,
  "transactionId": 42
}
```

| `outcome` | `reason` | `transactionId` | Money moved? | The bridge should |
|---|---|---|---|---|
| `SETTLED` | `null` | present | **yes** | delete its local copy |
| `REJECTED` | `insufficient_funds` | present | **no** | delete its local copy — the payment failed for business reasons |
| `DUPLICATE_DROPPED` | `null` | `null` | no (already did) | delete its local copy |
| `INVALID` | see below | `null` | no | delete its local copy — retrying won't help |

`reason` values: `insufficient_funds`, `decryption_failed`, `stale_packet`,
`future_dated`, `internal_error: <message>`.

> **`REJECTED` vs `INVALID`:** `REJECTED` means the packet was perfectly valid —
> correctly encrypted, fresh, untampered — but the sender didn't have the money.
> A ledger row *is* written, recording the failed attempt. `INVALID` means the
> packet itself was unusable and nothing was recorded.

> **Design note:** returning 200 for every outcome keeps bridge-side logic to a
> single field read, but it means standard HTTP monitoring can't see error rates.
> A production API should map `INVALID` to 4xx and `internal_error` to 5xx.

### All endpoints

| Method | Path | What it does | Group |
|---|---|---|---|
| `GET` | `/` | Dashboard HTML | UI |
| `GET` | `/api/server-key` | Server's RSA public key + scheme metadata | Provisioning |
| `POST` | `/api/demo/send` | Simulate the sender phone: encrypt + inject | Demo |
| `GET` | `/api/mesh/state` | Every device, packet counts, cache size | Demo |
| `POST` | `/api/mesh/gossip` | Run one gossip round | Demo |
| `POST` | `/api/mesh/flush` | All bridges upload, in parallel | Demo |
| `POST` | `/api/mesh/reset` | Clear mesh + idempotency cache | Demo |
| `POST` | `/api/bridge/ingest` | **The production endpoint** | Production |
| `GET` | `/api/accounts` | All accounts and balances | Read |
| `GET` | `/api/transactions` | Last 20 ledger rows | Read |
| `GET` | `/h2-console` | Database browser | Debug |

> ⚠ Every endpoint in the **Demo** group, plus `/h2-console`, must be removed or
> locked down before any real deployment. They allow arbitrary packet injection
> and cache clearing.

---

## 9. Tests

```powershell
.\mvnw.cmd test
```

| Test | What it proves |
|---|---|
| `encryptDecryptRoundTrip` | Hybrid encryption is symmetric — sender, receiver, amount and nonce survive a round trip. |
| `tamperedCiphertextIsRejected` | Flip one character in the ciphertext → `INVALID`. No exception escapes, no ledger row is written. |
| `insufficientFundsReportsRejectedNotSettled` | Dave (₹500) tries to send ₹10,000 → outcome is `REJECTED` with reason `insufficient_funds`, a ledger row *is* written, and his balance does not move. Guards against the API reporting success for a payment that failed. |
| `singlePacketDeliveredByThreeBridgesSettlesExactlyOnce` | **The headline test.** Three threads, one packet, released together by a `CountDownLatch`. Asserts exactly 1 `SETTLED`, exactly 2 `DUPLICATE_DROPPED`, sender debited once, receiver credited once. |

Run just the headline one:

```powershell
.\mvnw.cmd test -Dtest=IdempotencyConcurrencyTest#singlePacketDeliveredByThreeBridgesSettlesExactlyOnce
```

The `CountDownLatch` matters: all three threads block on it and are released
simultaneously, so the race is genuinely contended rather than accidentally
serialised.

---

## 10. Configuration

`src/main/resources/application.properties`:

```properties
server.port=8080

spring.datasource.url=jdbc:h2:mem:upimesh
spring.jpa.hibernate.ddl-auto=create-drop
spring.h2.console.enabled=true

# How long a packet hash is remembered
upi.mesh.idempotency-ttl-seconds=86400

# Anything signed longer ago than this is rejected as a replay
upi.mesh.packet-max-age-seconds=86400
```

> ⚠ **Those last two are a matched pair.** The idempotency TTL must be greater
> than or equal to the freshness window. Making the cache forget sooner than the
> freshness check rejects would let a replay slip through the gap. Changing one
> without the other is a security regression.

---

## 11. Inspect the database

<http://localhost:8080/h2-console>

| Field | Value |
|---|---|
| JDBC URL | `jdbc:h2:mem:upimesh` |
| Username | `sa` |
| Password | *(leave empty)* |

```sql
SELECT * FROM transactions ORDER BY id DESC;
SELECT status, COUNT(*), SUM(amount) FROM transactions GROUP BY status;
SELECT * FROM accounts;
```

The gap between `signed_at` and `settled_at` on each row is the defining metric
of this whole product — it's how long the receiver held an unsettled IOU.

---

## 12. What's simulated vs. what's production-shaped

| In the demo | In production |
|---|---|
| H2 in-memory database | PostgreSQL / MySQL with replicas |
| `ConcurrentHashMap` for idempotency | Redis `SET NX EX` |
| RSA keypair regenerated on every startup | Private key in an HSM (AWS KMS, HashiCorp Vault); public key pinned in the app |
| `DemoService.createPacket()` on the server | The same code on Android, in Kotlin |
| `MeshSimulatorService` | Real BLE GATT or Wi-Fi Direct between phones |
| One settlement service owning the ledger | NPCI / bank core integration |
| No auth on `/api/bridge/ingest` | Mutual TLS or signed bridge-node certificates |
| In-memory accounts seeded at startup | Real KYC'd users, real VPAs, PIN verified by the bank |
| H2 console exposed | Disabled |
| No rate limiting | Per-node rate limits, per-sender velocity checks |
| Logs to console | Structured logs to a SIEM, alerts on `INVALID` spikes |

**The cryptography and idempotency code is essentially production-shaped. The
infrastructure around it is what changes.**

---

## 13. Honest limitations

These are properties of the concept, not bugs waiting to be fixed. Knowing them
makes the project stronger to present, not weaker.

### The receiver has no proof of funds

When Alice's phone shows "₹500 sent," **nothing has settled**. It's an IOU. If
Alice's account is empty by the time the packet reaches the backend, the payment
is `REJECTED` and Bob is out ₹500 with no recourse — and, in this implementation,
no notification.

This is inherent to offline payment without a hardware-backed wallet. It is
exactly why **UPI Lite pre-funds an on-device balance in a secure element**: that
lets the sender's device offer cryptographic proof of available funds while
offline. This system offers no such proof.

**So:** suitable for low-value, high-trust payments — a friend, a known vendor.
Not suitable for paying strangers.

### A malicious sender can double-spend offline

Alice has ₹500. She pays Bob ₹500 in basement A, walks to basement B, pays Carol
₹500. Both packets are cryptographically valid, and because the nonces differ the
hashes differ — so deduplication correctly does *not* block the second one.
Whichever reaches the backend first settles; the other is `REJECTED`. Alice got
goods from two people and paid one.

Detection after the fact is possible — a pattern of `REJECTED` rows attributable
to one sender is a strong abuse signal — but prevention needs the same secure
element as above.

### Real Bluetooth mesh is genuinely hard

The simulator sidesteps the hardest engineering problem in the concept. In
reality: Android has throttled background BLE aggressively since 8.0; iOS
peripheral mode is heavily restricted; two strangers' phones forming a GATT
connection while neither app is foregrounded is difficult and battery-expensive.
None of this invalidates the backend design, but this repository does not support
a "works in the basement today" claim.

### Privacy and metadata

A stranger carries your encrypted packet. They can't read it, but its existence
is metadata — someone nearby paid someone at roughly this time. A seized device
exposes that. A real deployment needs regulatory analysis and explicit consent.

### Known implementation gaps

| Gap | Detail |
|---|---|
| Nothing survives a restart | Keys are regenerated, H2 is in-memory. Packets created before a restart become permanently undecryptable. |
| Idempotency is single-instance | `ConcurrentHashMap` guarantees exactly-once within one JVM only. Two instances behind a load balancer both claim independently; only the DB unique index saves you. Redis is required before scaling horizontally. |
| No bridge auth, no rate limiting | `X-Bridge-Node-Id` is self-asserted and unverified, so ledger attribution isn't trustworthy. Flooding the endpoint costs an RSA operation per novel hash — a viable CPU-exhaustion vector. |
| The PIN is never verified | `pinHash` travels inside the ciphertext and is checked against nothing. It's a placeholder for bank-side verification. |
| `hopCount = 5 − ttl` | Assumes an initial TTL of exactly 5. Custom TTLs record a wrong hop count. Cosmetic — feeds no correctness path. |

### How to pitch this

Call it **"mesh-routed deferred settlement"**, not "real-time offline UPI." The
cryptography, the idempotency design, and the layered settlement safety are real
engineering and worth showing off. Overclaiming the product is what would weaken
it.

---

## 14. Troubleshooting

| Symptom | Fix |
|---|---|
| `mvnw.cmd : The term 'mvnw.cmd' is not recognized` | PowerShell needs the prefix: `.\mvnw.cmd spring-boot:run` |
| `java: command not found` | Install JDK 17+, then **open a new terminal** so PATH refreshes |
| First run seems frozen | It's downloading Maven then ~80 MB of dependencies. Give it 2–3 minutes. |
| Port 8080 already in use | Change `server.port` in `src/main/resources/application.properties` |
| Gossip round 2 shows `0 transfers` | **Correct.** The mesh is already saturated — every device holds the packet id. |
| Flush shows only one upload | **Correct.** The default seed has exactly one bridge. Add more `hasInternet=true` devices, or run `IdempotencyConcurrencyTest`. |
| Balances reset after a restart | Expected — H2 is in-memory with `ddl-auto=create-drop`. |
| An old packet suddenly fails to decrypt | Expected after a restart — the RSA keypair is regenerated every startup. |
| Concurrency test flakes | It's timing-sensitive. Run it three times; if it fails consistently, capture the actual output. |

---

## 15. Glossary

| Term | Meaning |
|---|---|
| **Bridge node** | A mesh device that has regained internet and can upload held packets |
| **Carrier** | Any device storing and forwarding packets it isn't party to |
| **Deferred settlement** | A payment whose ledger effect happens materially later than the user-facing action |
| **Duplicate storm** | Many bridges uploading copies of the same packet at nearly the same moment |
| **Freshness window** | The maximum permitted age of `signedAt` before a packet is rejected |
| **GCM tag** | 128-bit authentication tag from AES-GCM; verification failure means tampering |
| **Gossip** | Epidemic propagation — each node shares what it holds with nearby nodes |
| **HSM** | Hardware Security Module — performs crypto without ever exposing the key |
| **Hybrid encryption** | Symmetric encryption of the payload + asymmetric encryption of the symmetric key |
| **Idempotency key** | The value identifying a request so repeats are recognised; here `SHA-256(ciphertext)` |
| **IOU** | The receiver's unsettled obligation, between the payment gesture and actual settlement |
| **Nonce** | Number used once — a per-payment UUID guaranteeing distinct ciphertexts for distinct payments |
| **OAEP** | Optimal Asymmetric Encryption Padding — the randomised RSA padding used here |
| **Optimistic locking** | Concurrency control via a version column; conflicting writes fail rather than overwrite |
| **Replay attack** | Re-submitting a previously valid message to cause a repeated effect |
| **TTL** | Time To Live — here a *hop budget*, not a duration |
| **VPA** | Virtual Payment Address — the UPI account identifier, e.g. `alice@demo` |

---

## License

Demo code, no license. Use it however you want for learning.
