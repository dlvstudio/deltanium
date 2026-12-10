# Deltanium economic model v2 (D credit)

Status: **in force on mainnet** — supersedes [TOKENOMICS.md](TOKENOMICS.md) (v1). This document describes what runs as of 2026-12-01: storage paid one month at a time straight to the Store nodes, reads free for now, and **no D leaves a user's account without that user's signature** (§11).
Related: [VOUCHERS.md](VOUCHERS.md) · [README.md](README.md)

v1 set the right principles (no mint on register, fiat buys existing D, fees pay for real work). v2 keeps them and fixes what makes v1 unworkable in practice: community nodes cannot cash out, fees never reach nodes, storage is priced far below cost, and the ledger the chain is supposed to secure lives only in Central's database.

---

## 0. What changes from v1

| Topic | v1 | v2 |
|-------|----|----|
| What D is | Hard-capped utility coin | **Prepaid service credit pegged to VND** (1 D = 1 VND; display unit 1 DLT = 1,000,000 D). Hard cap kept as a technical max supply, not a selling point |
| Fiat from top-ups | 85% unallocated, 10% platform, 5% reserve | **Fully backed**: the D-value of every top-up goes to a segregated **backing reserve** |
| On-ramp fee | Flat 15% | **3% bank transfer / VietQR**, 5% card, app-store price tiers for in-app purchase |
| Cash-out | None | **Redemption for nodes and creators** (KYC, 1% fee) |
| Fee split | Documented 70/20/10, implemented 100% → treasury | **Implemented per fee type** (§5) |
| Storage price | 0.01 D/GB-month at the old 1 D = 1,000 VND (≈ 10 VND, 10–60× below cost) | **200 D/GB-month per replica**; the first month of an item costs at least 0.1 D |
| Storage payment | Paid upfront to node | **One month at a time, straight from the uploader to each Store**. Central checks and countersigns but holds no funds (§6) |
| OpenEnded contract | One-time fee, deleted after 1 year | Replaced by **monthly contracts the user renews**. Nothing renews by itself |
| Bandwidth (reads) | Unpaid | **Free for now** (own, shared and public items). Billing needs a payment the user signs (§7) |
| Free tier | "Small quota" (undefined) | **None**. Every item, read and transaction is paid, so the network cannot be spammed for free (§10) |
| Node admission | Voucher only | Voucher **+ bond** in D, slashable |
| Demand for D | Spending only | **Subscriptions (group keys), tips** — creators earn D |
| Genesis | 40% seeded, 60% not on ledger | **100% on ledger** in labelled accounts |
| Source of truth | Central MySQL | Ledger root anchored in blocks → later balances validated by blockers |

**Units (applied to v1 and code):** base unit **D**, **1 D = 1 VND** (`Economics:VndPerD = 1`). Display unit **Deltanium (DLT)**, **1 DLT = 1,000,000 D** (`Economics:DPerDlt`). Ledger, API and contracts always use D; the App shows large balances in DLT, e.g. `1,25 DLT (1.250.000 D)`. With the v1 15% fee, 1,000 VND buys 850 D.

---

## 1. Principles

1. **D is a credit for using the network, not an investment.** The price is fixed in VND so users and node operators can plan costs.
2. **Every circulating D is backed 1:1 by VND** in a segregated reserve, published monthly.
3. **Nobody mints by using the network.** D leaves the treasury only when it is bought, or when someone pays fiat into the reserve for it (grants, subsidies).
4. **Whoever does the work gets the fee**: Store nodes for storage and bandwidth, Block Creators for transactions, creators for content.
5. **Those who earn D can cash it out.** Users who only buy and spend D cannot redeem it. That keeps D a closed-loop credit for consumers.
6. **Verifiable**: the ledger is anchored on chain, and reserve and treasury balances are public.
7. **Only the owner moves their D.** Every ledger row that takes D out of a user's account (or a node's bond) carries the owner's own signed request, and Blockers refuse rows without it (§11). Central has no funds of its own and cannot charge anyone by itself.

---

## 2. Supply and accounts

- Max supply: **10,000,000 DLT = 10^13 D** (≈ 10,000 billion VND). **All of it** is credited at genesis to labelled accounts, so the ledger always sums to the cap.
- **Circulating D** = all D outside the issuance accounts below. This is the number the reserve must back.

| Account | Initial | Can release D when… |
|---------|--------:|---------------------|
| `treasury:issuance` | 10^13 D (10,000,000 DLT) | A top-up is paid, or fiat is deposited into the reserve for a grant or subsidy |
| `treasury:network-fund` | 0 D | Receives its fee share (§5). Pays node subsidies and incident refunds |
| `treasury:protocol-ops` | 0 D | Receives its fee share (§5). Converted to company revenue by redeeming |
| `pool:blocker-fees` | 0 D | Receives 0.1% of every storage fee (§5). Paid out to the Block Creator that writes the next block |
| `escrow:<contractId>` | 0 D | Legacy only: storage escrows opened before 2026-11-30. New storage uses no escrow (§6) |
| `bond:<nodePubKey>` | 0 D | Node bond, slashable (§8) |

**Team and investors:** in v2 they are paid with **equity and company fiat revenue (protocol-ops share, platform fees), not D**. A pegged, backed credit has no upside to vest. Unbacked team D would also drain the reserve the moment it is redeemed. If a floating token is introduced later (§12), allocations are decided then.

**Returning D to issuance:** when D flows back to `treasury:issuance` (for example from a refund), it stops circulating and the matching VND in the reserve becomes free. That freed VND goes to the network fund.

---

## 3. On-ramp (user buys D)

Reference rate: **1 D = 1 VND** (`Economics:VndPerD`); 1 DLT = 1,000,000 D.

| Channel | Fee | User pays | User receives | Note |
|---------|----:|----------:|--------------:|------|
| Bank transfer / VietQR (web) | 3% | 100,000 VND | **97,000 D** | Default; fee covers payment provider + ops |
| Card (web) | 5% | 100,000 VND | **95,000 D** | Card processing cost |
| In-app purchase (iOS / Android) | Store fee passed through | Store price tier | Shown before purchase | App-store fee 15–30% is the store's, not Deltanium's |

Minimum top-up: **10,000 VND**.

### Where the fiat goes (web transfer, per 100,000 VND)

| Destination | Amount | Rule |
|-------------|-------:|------|
| **Backing reserve** (segregated account) | 97,000 VND | Always equals the D credited × 1 VND |
| Platform (company) | 3,000 VND | Payment provider costs + operations |

The UI must show the reference rate, the fee, D credited, and the order id. This is unchanged from v1.

### TopUp transaction

The v1 flow stays the same: `Type=TopUp` signed by Central and Super Admin, accepted by a blocker before the ledger is credited. v2 adds one field, `reserveDepositRef`: the bank or payment-provider reference of the fiat deposit, so each TopUp can be matched to a reserve statement.

---

## 4. Redemption (cash-out)

| | |
|--|--|
| Who | Registered Store / Block Creator operators, and creators with paid subscriptions (§9). **KYC required** |
| Rate | 1 D → 1 VND, minus **1%** fee (to platform) |
| Minimum | 100,000 D (0.1 DLT) |
| Schedule | Weekly batch payout to a verified bank account |
| Source | Backing reserve |
| Safeguard | If the reserve ratio drops below 100%, redemptions queue until it is restored, and the shortfall is published |

Regular users cannot redeem. A failed or uncredited top-up is still refunded as in v1.

---

## 5. Fees and how they are split

All splits are config values (`Economics:FeeSplit:*`), and every split leg is written as its own ledger row.

| Fee type | Who pays | Service node | Network fund | Protocol ops |
|----------|----------|-------------:|-------------:|-------------:|
| Storage (§6) | Uploader, straight to the Stores | **79.9%** to each Store holding a replica (its own contract) + **0.1%** to Block Creators | 10% | 10% |
| Bandwidth (§7) | Not billed for now | (85% to the Store that served it, when billing returns) | 5% | 10% |
| Transaction fee | Sender (no sponsored txs, §10) | **80%** to the Block Creator of the block | 10% | 10% |
| Subscription / tip (§9) | Reader | **90%** to the creator | 3% (to Stores serving the content) | 7% |

The network fund pays bootstrap subsidies for new nodes and incident refunds. Its balance and outflows are public.

**Block Creators' share of storage:** 0.1% of every storage fee goes to `pool:blocker-fees`. When Central grants the next block slot, the pool is paid to that Block Creator (ledger kind `fee:tx:payout`). It is taken from the Store's share, so the uploader pays nothing extra.

**Transaction fee default:** 1 D (1 VND) per tx submitted through Central, paid by its sender. `TopUp` txs are issued by Central only and refused on the public submit endpoint. With the peg and Central-scheduled blockers there is no fee market. Mempool ordering by fee is kept only as a tiebreaker.

---

## 6. Storage pricing and payment

### Price

| Parameter | Default | Config key |
|-----------|---------|-----------|
| Base price | **200 D per GB-month per replica** (≈ 200 VND) | `Economics:Storage:PricePerGbMonth` |
| Minimum first month per item | **0.1 D** (split evenly across the Stores) | `Economics:Storage:MinContractFee` |
| Replication factor | 2 (paid per replica) | `REPLICATION_FACTOR` |

- **First month:** `max(0.1 D, price × sizeGB × replicas)`, in whole 0.0001 D.
- **Each later month:** `price × sizeGB × replicas`, in whole 0.0001 D (at least 0.0001 D). The minimum is an opening fee and applies to the first month only.

**Examples** (2 replicas):

| Item | First month | Each later month |
|------|------------:|-----------------:|
| Short text post or reaction (≈ 1 KB) | 0.1 D (0.05 D to each Store) | 0.0004 D |
| Photo post (2 MB) | 0.7813 D | 0.7813 D |
| 1 GB video | 400 D | 400 D |

Every item is billed this way: posts, reactions, comments and chat messages.

### Contract and payment (since 2026-11-30)

Central's database is a fast index, not something anyone has to trust, and **Central holds no funds**. So the uploader pays each Store directly, and each payment is tied to a contract on chain:

1. The App picks the Stores. Each Store proposes a `TimeFixed` contract for **one month** (at most 32 days) that names the Store's key and the fee.
2. The App signs each contract.
3. The App sends the signed contracts to Central (`POST /api/storedfile/pay`). Central checks the hash, the owner's signature, the Store's key, the one-month term, and that the fee equals the month's price. It then moves the D from the uploader's wallet: 79.9% to the Store, 10% network fund, 10% protocol ops, 0.1% Block Creators. Every row carries the contract id as its reference. Finally Central signs the contract hash.
4. The Store signs **only** a contract that carries a valid Central signature (otherwise `402`), then submits the `StorageOperation` to the chain.
5. A Blocker accepts a monthly contract only with **all three signatures** (uploader, Central, Store) and a hash that matches the contract content.

Each paid month is also written as a 0 D `term:*` ledger row (file, paid-until, delete-after) and published on chain with the other ledger rows. Stores read these rows to know what to keep.

### Renewal and expiry

- **Nothing renews by itself.** The App asks each Store how long the user's items are paid for (`GET /api/storage/contracts/terms`), not Central. About **7 days** before a month ends it shows a reminder with a **Renew** button.
- Renewing repeats the flow above: the Store proposes next month's contract (`POST /api/storage/contracts/renew`), the App signs, Central checks and pays, and the Store signs and submits.
- If the user does not renew: the Stores keep the item for a **30-day grace period** (`Economics:Storage:GraceDays`), then delete it **7 days** later (`Economics:Storage:StoreDeleteAfterDays`).
- Deleting an item simply means not renewing it. A month already paid is not refunded.

### Proof-of-storage and penalties

Penalising a Store needs someone other than Central to judge it, so this waits for independent **inspector nodes** (§11, phase C). Until then a Store is paid in advance for one month at a time, and a user who loses data can stop renewing with that Store. Daily challenges and automatic re-replication still run for **legacy escrow** contracts (opened before 2026-11-30), which keep settling under the old rules: ≥ 95% pass → full monthly release, 80–95% → pro rata, < 80% → nothing.

---

## 7. Bandwidth (reads)

- **Reads are free for now:** a user's own items, items shared with them and public items. Stores still report what they serve, and Central counts it, but nobody is billed.
- Billing reads from a Store's own count would take the uploader's D without their signature, which §11 forbids. When reads are billed again it will be through a payment the user signs (for example a read allowance in the monthly storage contract), at the reference price of 300 D per GB.

---

## 8. Node bond and slashing

| Node | Minimum bond | Notes |
|------|-------------:|-------|
| Store | 100,000 D + 50,000 D per 100 GB committed | Locked in `bond:<pubkey>` |
| Block Creator | 500,000 D | |

Vouchers stay as the admission gate. The bond is what makes a node financially accountable.

**Not enforced yet** (`Bond:Enforce=false`). **No slashing for now:** a bond is the node's own D and moves only with the node's signature (§11). Penalties wait for independent inspector nodes and a rule the node signs up to.

| Event | Slash |
|-------|------:|
| Monthly proof-of-storage pass rate < 80% | 10% of bond |
| Missing a scheduled block, or > 24 h downtime (blocker) | 5% |
| Provably invalid block or forged report | 100%, node removed |

Slashed D goes 50% to affected users (refunds) and 50% to the network fund. Central weights blocker selection by `uptime × bond`. A bond can be withdrawn 30 days after the node leaves.

**Bootstrap:** the network fund may lend bonds to the first community nodes (the voucher holders in [VOUCHERS.md](VOUCHERS.md)) and recover them from those nodes' earnings.

---

## 9. Creator economy (demand for D)

This is the main reason to hold D, and it builds on per-month group keys (see [QUANTUM_RESISTANCE.md](QUANTUM_RESISTANCE.md) §6; they replaced PRE in 2026-12):

- **Paid subscriptions:** a creator sets a monthly price in D. Paying subscribers get a grant of the `subscribers-v3:YYYY-MM` group key (wrapped with ML-KEM-1024), like followers get `followers-v3:YYYY-MM`. Not renewing means no grant for the next month; content already decrypted stays readable.
- **Tips:** one-off D transfers attached to a post or comment. Tips on a post are public: under each post the app shows how many tips it got, the total, and who tipped how much (`GET /api/tips/post/{postId}?author=`, read from the ledger). The same facts were already public on chain as `Donate` transactions.
- Split as in §5 (90% to the creator). Creators who pass KYC can redeem (§4).

The cycle becomes: **readers pay creators → creators and uploaders pay infrastructure → nodes cash out**.

---

## 10. No free tier (anti-spam)

Anyone can create keys, so anything free can be used to spam the network at no cost. Since 2026-11 **nothing is free**:

| Item | Cost |
|------|------|
| Every stored item (post, reaction, comment, message) | Storage price (§6); the first month is at least 0.1 D |
| Reads | Free for now (§7) |
| Transactions | 1 D, paid by the sender, who signs the fee. No sponsored txs |
| Register grant | 0 D |

The App shows the exact amount before anything is charged.

---

## 11. Making the ledger verifiable

| Phase | Mechanism |
|-------|-----------|
| **A (now)** | Each block carries `ledgerRoot`: the Merkle root of the `wallet_ledger` rows since the previous block, plus `balancesRoot` for all accounts. Anyone can check that Central did not rewrite history |
| **B** | Blockers keep account state (balance + nonce) and **reject** `Transfer` / fee / escrow transactions that lack funds. The MySQL ledger becomes a cache rebuilt from blocks |
| **C** | Inspector nodes take over the proof-of-storage challenges and the egress audit from Central |

### Every debit carries the owner's signature

Central's signature on a `LedgerRows` tx only says "Central booked these rows". So every row that takes D out of a user's account (or out of `bond:<pk>`, which belongs to `pk`) also carries that user's own signed HTTP request: method, path, timestamp, body and the network-scoped signature over `METHOD + PATH + TIMESTAMP + sha256hex(BODY)`. It travels with the row on chain (`auth`) and is not part of the row's leaf. Since 2026-12-01 a Blocker refuses a `LedgerRows` tx unless, for each user debit:

1. the signature is the owner's, over exactly the carried request;
2. it did not pay for rows of an earlier window (no replay);
3. the request names what was taken:

| Signed request | Rows it allows |
|----------------|----------------|
| `POST /api/wallet/transfer` {toPublicKey, amount} | One `transfer` row of that amount to that recipient |
| `POST /api/tip` {toPublicKey, amount, postId?} | `fee:creator` rows adding up to the amount, one to the recipient; memo `Tip for <postId>` when the tip is for a post |
| `POST /api/subscription/subscribe` {creatorPublicKey, months, amount} | `fee:creator` rows adding up to the signed amount (the subscriber signs the price) |
| `POST /api/storedfile/pay` {placements[].contract} | Per contract: `fee:storage` rows (refId = contract id) adding up to its fee, one to its Store; the contract names the payer |
| `POST /api/tx/submit` {id, fee} | `fee:tx` rows for that tx id, at most the signed fee |
| `POST /api/wallet/redeem` {amount} | One `redeem:hold` row of the amount |
| `POST /api/wallet/bond/deposit` / `withdraw` {amount} | One row into / out of the node's own bond |

Anything else that would take a user's D (billing reads from a Store's count, renewing from the wallet, slashing) has no signature and is refused.

**System accounts follow the same rule.** D leaving them needs whoever may move it, on chain (since 2026-12-01 04:00 UTC):

| Account | D may leave only as |
|---------|---------------------|
| Issuance (`deltanium-treasury`) | A `topup` row matching a TopUp tx on chain, signed by Central and Super Admin: same order id, buyer and amount, credited once. Central cannot mint |
| `treasury:network-fund`, `treasury:protocol-ops` | Nothing yet: there is no signed way to spend them |
| `pool:blocker-fees` | `fee:tx:payout` to a key that created a block |
| `treasury:redemption-hold` | Back, whole, to who asked (`redeem:reject`); or paid out (`redeem:paid` to issuance, `redeem:fee` to ops) with Super Admin's signature over the redemption on the rows |
| `escrow:*` (former storage payments) | What it holds |

And **no account (except issuance) may end a window below zero**: a Blocker replays balances from the chain (plus pending windows) and refuses a window that overspends. Switch `LEDGER_SYSTEM_SINCE`. Central applies the same rule before booking (`WalletService` books no unsigned user debit), so the chain never sees one. Credits from system accounts (top-ups signed by Super Admin, payouts from pools, escrow releases) need no user signature. Switch: `LEDGER_AUTH_CHECK` = `enforce` (default) / `warn` / `off`; rows booked before `LEDGER_AUTH_SINCE` are history and exempt.

**Monthly proof-of-reserve report:** circulating D, reserve VND (bank statement attested by a third party), reserve ratio, network fund flows, and the slashing log.

---

## 12. Later: floating token (optional, not v2)

A freely traded, hard-capped token only makes sense after phases B and C, when Central is no longer a single point of control, and only after legal clearance. If it is introduced, the D credit stays as the pegged unit for paying for services, and the token is used for staking and governance.

---

## 13. Legal posture (to confirm with counsel before enabling fees)

- D is a **prepaid service credit**: sold for VND, spent on Deltanium services, and redeemable only by service providers and creators under contract and KYC.
- Peer-to-peer transfer between regular users may be **limited to tips and subscriptions** if counsel advises against open P2P transfer.
- The reserve sits in a segregated account, under top-up terms of service with a refund policy.
- Regulation of digital assets, e-wallets and payment intermediaries in Vietnam must be reviewed before the redemption and P2P features are switched on.
- The questions for counsel, and the config switch each answer controls, are in [LEGAL_CHECKLIST.md](LEGAL_CHECKLIST.md). Open P2P transfer can be turned off with `Economics:P2PTransfer:Enabled=false`.

---

## 14. Implementation status

Everything below is in code. Fees are **on** for mainnet (`Economics:EnforceFees=true` in the server config; the repository default is `false`).

| Section | Where it lives |
|---------|----------------|
| §0 Units, cap, genesis | `appsettings.json` → `Economics` (`VndPerD=1`, `DPerDlt=1000000`, `HardCap=10^13`, 100% seeded into issuance); App `lib/utils/d_format.dart` |
| §3 Top-up channels, backing reserve | `WalletService.CreateTopUpOrderAsync(channel)` with transfer 3%, card 5%, iap 0; reserve = D credited × `VndPerD`; `GET /api/wallet/reserve` (public); App top-up dialog with a channel picker and a live preview |
| §4 Fee splits | `WalletService.SettleFeeAsync` + `ApplyMovesAsync` (atomic, one ledger row per leg) into `treasury:network-fund`, `treasury:protocol-ops` and node accounts |
| §5–6 Storage paid straight to Stores | Central `POST /api/storedfile/pay` (`EconomicsService.PayStoreMonthAsync`: checks the signed contracts, books owner → Store with refId = contract id, signs the contract hash). Store `ContractController` (`renew`, `terms`, `sign` requires `centralSignature`). Blocker `TransactionValidationService` (monthly contract: content hash + Central signature). App `StorePlacement.payAndSign`, `RenewalService`, `RenewalWarning` |
| §6 Storage terms | 0 D `term:*` ledger rows, published in `LedgerRows`; Store `StorageTermIndex` and `EndedStorageCleanupService` (grace 30 days, delete 7 days later) |
| §6 Legacy escrow | `EconomicsService.OpenStorageEscrowAsync` / `SettleDueAsync` for contracts opened before 2026-11-30 |
| §6 Proof-of-storage (legacy escrow only) | Central `RunChallengesAsync` → Store `POST /api/proof/challenge` (sha256 of a random block); monthly release ≥95% full, 80–95% pro rata, <80% nothing + 10% bond slash |
| §7 Bandwidth | Store `EgressTracker` + `POST /api/proof/egress/drain`; Central `RecordEgressAsync` counts reads and bills nothing |
| §11 Owner's signature on every debit | Central `SignedRequest` stored with each user-debit row (`wallet_ledger.Auth`) and published in `LedgerRows`; `WalletService.ApplyMovesAsync` books no unsigned user debit. Blocker `LedgerRowAuth` (called from `ValidateLedgerRows`) checks signature, replay and that the request names the rows |
| §8 Bonds, slashing, blocker selection | `api/wallet/bond/*`, `admin/slash`, 30-day withdrawal delay, bond-weighted `PickBlockerAsync`, Store list filtered when `Bond:Enforce=true` |
| §9 Creators | `SubscriptionController` (plan, subscribe, status, subscribers, tip); `fetch-rekey` / `validate-token` gate `subscribers:YYYY-MM` on payment; App: tip and subscribe buttons, "Subscribers only" post option, subscriber rekey sync at login |
| §9 Redemption | `POST /api/wallet/redeem` (KYC payee, 1%, minimum 100,000 D, queued when the reserve ratio is below 1); paid only with a Super Admin signature |
| §10 No free tier | Every item billed; every tx paid by its sender, who signs the fee and the tx id (`ChargeTxFeeAsync`); `TopUp` refused with 403 on `/api/tx/submit`; 402 when the fee is not signed or not covered; `register-replicas` (escrows) returns 410 |
| §11 Ledger anchors (phase A) | `CreateAnchorAsync` (Merkle roots of ledger rows and balances) → block slot → `Block.LedgerAnchorSeq/LedgerRoot/BalancesRoot`; `GET /api/wallet/anchors` |
| Background jobs | `EconomicsWorker` (challenges daily; egress, settlement and bond withdrawals every `Worker:IntervalMinutes`) |
| §11 phase B: Blockers check value moves | Central mirrors every transfer and tip on chain as a `Transfer` / `Donate` tx that carries the user's own signed HTTP request (`ValueNetworkTx`). The Blocker (`Services/Ledger/BalanceCheckService.cs`) checks three things. (1) The signed request names exactly this amount and recipient. (2) The balance at the latest anchor before the move is proven by a Merkle path (`GET /api/wallet/anchors/{seq}/balance-proof/{account}`) to the `BalancesRoot` already in its chain. (3) That balance, minus the user's other on-chain moves since the anchor, covers the amount. A reused signature is rejected as a replay. Mode `LEDGER_BALANCE_CHECK` = `off` / `warn` (default) / `enforce` |
| §11 phase C: Inspector | `deltanium-inspector/` (anyone can run it). It replays every published ledger row and checks the rows against the roots the Blockers committed. It catches: rewritten or hidden rows, gaps between anchors, balances edited outside the ledger, minting outside genesis, supply above the hard cap, and negative balances. Exit code 1 on any error. `BalancesRoot` is now the replay of the ledger (one snapshot per anchor); Central logs `LiveMismatchAccounts` when live balances drift from it |
| §7 Reader-signed egress receipts | The App routes block downloads through `BlockHttp.get`. Every 60 s it signs `EGRESS\|origin\|reader\|ts\|sha256(items)` per Store and posts it to `{store}/api/proof/egress/receipt`. The Store forwards receipts with its counters. With `Economics:Bandwidth:ReceiptMode=require`, Central bills min(Store count, receipted bytes). A receipt only counts if: the signature is valid, it names this Store's origin, it is recent, it is not a duplicate, and it covers blocks Central knows |
| §6 Automatic re-replication (legacy escrow) | When a replica fails proofs, Central (`RepairEscrowAsync`, worker job `repair`) picks a new bonded Store. It copies the Store metadata rows and every encrypted block from a healthy replica, checking each block against the hash the App registered. It challenges the new copy, then adds the placement. `TargetReplicas` keeps the paid-for count; settlement pays per target replica. History: `GET /api/wallet/admin/replications`. Switch: `Economics:Storage:AutoRepair` |
| §13 Legal | [LEGAL_CHECKLIST.md](LEGAL_CHECKLIST.md): questions for counsel, each tied to the switch it controls |

**Known limits**

- Phase B only sees value moves that are mirrored on chain: transfers and tips. Storage, bandwidth and subscription payments show up at the next anchor, so a Blocker's check is a second line of defence. Central's own ledger is still what blocks overspending.
- An anchor's `UpToInclusive` comes from Central's anchor list; it is not committed in the block. The Inspector checks that every row falls inside its anchor's window, so lying about the window shows up there.
- A reader can withhold receipts, and the Store then goes unpaid for that traffic. That is why `ReceiptMode` defaults to `off` until App versions that sign receipts are widespread.
- Repair copies the owner's metadata rows for the file. Shared copies registered under other file ids are not copied.
- Rows before `LEDGER_AUTH_SINCE` (2026-12-01 on mainnet) carry no signature: they are history from before the rule, including the bandwidth charges of 2026-11-30.
- Until inspector nodes exist, nothing penalises a Store that loses data during a month it was paid for.
- Legal answers have to come from a lawyer; the checklist only frames the questions.

**Rollout:** fees are on and the free tier is gone. Next: turn on `Bond:Enforce`, `LEDGER_BALANCE_CHECK=enforce` on Blockers once anchors are flowing, and `Bandwidth:ReceiptMode=require` once most readers sign receipts. Run the Inspector continuously.

---

## 15. Parameter summary

| Parameter | v2 default |
|-----------|-----------|
| Peg | 1 D = 1 VND; 1 DLT = 1,000,000 D |
| Max supply | 10,000,000 DLT = 10^13 D (100% on ledger at genesis) |
| Register grant | 0 D (no free tier) |
| On-ramp fee | 3% transfer / 5% card / store tier for in-app purchase |
| Minimum top-up | 10,000 VND |
| Backing reserve | 100% of circulating D |
| Redemption | Nodes + creators, 1% fee, minimum 100,000 D, weekly |
| Storage price | 200 D / GB-month / replica; first month at least 0.1 D per item; paid monthly, straight to the Stores |
| Renewal | By the user only; reminder 7 days before the month ends |
| Unpaid storage | 30-day grace, then deleted 7 days later |
| Egress | Free for now (reference price 300 D / GB once billed with the user's signature) |
| Tx fee | 1 D, paid by the sender, who signs it |
| User debits | Only with the owner's signed request; Blockers refuse anything else |
| Storage split | 79.9 Store / 10 network fund / 10 ops / 0.1 Block Creators |
| Bandwidth split | 85 node / 5 network fund / 10 ops (when reads are billed again) |
| Tx split | 80 blocker / 10 network fund / 10 ops |
| Creator split | 90 creator / 3 network fund / 7 ops |
| Store bond | 100,000 D + 50,000 D per 100 GB |
| Blocker bond | 500,000 D |
| Proof-of-storage | Deferred to inspector nodes (legacy escrow: daily challenge, ≥ 95% pass → full release) |

## 16. One-line summary

**D is a VND-pegged, fully backed service credit: users buy it cheaply and spend it on storage and creators, each payment signed by the user; storage is paid one month at a time straight to the Stores, with Central checking and countersigning but holding no funds; nodes and creators can cash out; and the ledger is anchored on chain so none of this depends on trusting Central's database.**
