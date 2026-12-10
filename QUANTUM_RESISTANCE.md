# Quantum resistance

Status (2026-12-07): **everything below is live on mainnet** since 2026-12-07 (Central, both Blockers, both Stores, web App 1.4.9): hybrid encryption, hybrid request signatures, system keys and blocks, key rotation, node keys and group keys in place of PRE. On mainnet, ML-DSA binding and the system keys' ML-DSA half are **required from 2026-12-08 12:00 UTC**.
Related: [TOKENOMICS_V2.md](TOKENOMICS_V2.md) §11 (only the owner moves their D) · [README.md](README.md)

A large quantum computer would break secp256k1 in two ways:

1. **Harvest now, decrypt later.** Ciphertext on Store nodes can be recorded today. Once the ECIES key wrap is broken, private posts and messages can be read. This risk exists now.
2. **Forged signatures.** A public key is the wallet address and is public on chain. A forged ECDSA signature could move anyone's D.

Deltanium answers both with **hybrid** schemes: the classical secp256k1 part stays, and a NIST post-quantum part is added. An attacker has to break both. We use the highest FIPS levels (ML-KEM-1024, ML-DSA-87), following the advice to pick the highest level an application can support after the new attacks on module lattices published in late November 2026.

All post-quantum keys are derived from the recovery phrase, so there is nothing new to back up:

```
ikm  = BIP39 seed of the phrase
salt = "deltanium/pq"
ML-KEM-1024: d‖z = HKDF-SHA256(ikm, salt, info "ML-KEM-1024 keygen v1", 64)
ML-DSA-87:   ξ   = HKDF-SHA256(ikm, salt, info "ML-DSA-87 keygen v1",   32)
```

## 1. Encryption: DQH2 key wrap (mainnet)

Content keys of private files, posts and chat messages are wrapped for each recipient as:

```
"DQH2" ‖ ephemeral secp256k1 pubkey (33) ‖ ML-KEM-1024 ciphertext (1568) ‖ AES-256-GCM(content key) ‖ tag (16)
key  = HKDF-SHA256(ECDH shared secret ‖ ML-KEM shared secret,
                   salt = SHA256("DQH2" ‖ eph ‖ kemCt ‖ recipient pubkey ‖ SHA256(recipient ML-KEM key)),
                   info = "Deltanium DQH2 secp256k1+ML-KEM-1024 AES-256-GCM")
AAD  = the header
```

- A recipient's ML-KEM public key is the `kem` field of their on-chain profile (base64, 1568 bytes). Blockers and Central check its length and the FIPS 203 modulus check.
- When a recipient has no `kem`, the App falls back to classical ECIES (`BIE1`). The format tag at the front lets old and new wraps coexist without a fork. `DQH1` (ML-KEM-768, testnet before the switch) still opens.
- A Blocker that served a wrong `kem` could only remove the ML-KEM half. The secp256k1 half is still needed, so the result is never weaker than `BIE1`.

## 2. Signatures: hybrid ECDSA + ML-DSA-87 (mainnet)

Every state-changing request the App signs for Central is signed twice over the same text:

| Header | Algorithm | Signed bytes |
|---|---|---|
| `X-Signature` | secp256k1 ECDSA over SHA-256 | `scope(METHOD + PATH + TIMESTAMP + sha256hex(BODY))` |
| `X-PQ-Signature` | ML-DSA-87 (FIPS 204, pure, hedged), context `deltanium/request v1` | the same UTF-8 text |

`scope()` prefixes the network id on testnet, so a signature never works on the other network.

**Binding.** A key turns this on by publishing its ML-DSA-87 public key as `dsa` in a ProfileUpdate (base64, 2592 bytes). That request must itself carry an ML-DSA signature by the new key (proof of possession). A key binds once. Later updates keep the bound key, and a different one is refused.

**Binding is required.** From `PQ_REQUIRED_SINCE` (testnet 2026-12-04 06:00 UTC; mainnet 2026-12-08 12:00 UTC), a key that has not bound `dsa` can only receive D. It cannot transfer, tip, subscribe, pay for storage or tx fees, redeem, bond, follow or change its profile. The one exception is the binding ProfileUpdate itself, signed by the key it binds. A bound key's requests need its ML-DSA signature from the binding's own signed second, with no grace. A request signed before the binding is refused at any height. A key's first binding costs no fee, so a new account with 0 D can bind. The App publishes its keys by itself right after the account is created and on every sign-in, retrying every 5 minutes until it succeeds (App 1.4.4).

So that free bindings cannot be used to flood the chain with throwaway keys, Central gives one free only with:

- a small proof of work in `X-PQ-Bind-Work`: a decimal nonce such that `SHA-256(UTF-8(prefix + nonce))` starts with 16 zero bits, where `prefix = scope("deltanium/pq-bind v1\n" + compressed key + "\n" + sha256hex(dsa)) + "\n"` (about 65 000 hashes; `PQ_FREE_BIND_WORK_BITS`);
- at most 30 per client per hour (an IPv4 address, or an IPv6 /64) and 3000 per hour in total.

A binding past a cap is not refused: it pays the normal fee, or the App tries again later. Bindings Central forwarded are stored, so a restart before the next block does not refuse the key. `GET /api/version` on Central and every Blocker shows the PQ mode and `PQ_REQUIRED_SINCE`; they must agree before that time.

**Before that (opt-in rule).** Once a key has bound `dsa`, every request it signs with a timestamp at least **600 seconds** after the binding request's signed timestamp needs a valid ML-DSA signature by the bound key. Without one:

- Central refuses before booking anything (transfers, tips, subscriptions, storage payments, tx fees, redemptions, bonds, social txs).
- Every Blocker refuses ledger rows that debit that key (`auth.pqSignature` on each row), social txs (`data.auth.pqSignature`), and Transfer/Donate mirrors.

The rule uses only the request's own signed timestamp and the chain, so every Blocker reaches the same verdict at any height. The 10-minute grace covers requests signed while the binding was still on its way into a block. Blockers read bindings from their social index (`GET /api/social/profile/{pk}` shows `dsa` and `dsaBoundAt`). Central reads them from the Blockers and also remembers each binding it forwards. `PQ_SIGNATURE_CHECK=enforce|warn|off` (default `enforce`) exists on both for rollout.

**Libraries.** Servers use BouncyCastle.Cryptography 2.6.2 (.NET 8). The App uses `pqcrypto` 0.4.5 (pure Dart, vendored with a fix for dart2js). Both are tested against NIST's ACVP vectors (ML-KEM keyGen/encap/decap, ML-DSA keyGen/sigGen/sigVer), and the App's tests also run in Chrome.

## 3. System keys and blocks: hybrid ECDSA + ML-DSA-87 (mainnet)

Central, Super Admin and every Block Creator sign twice over the same text, like users. Their ML-DSA-87 key comes
from their secp256k1 private key, so no new secret is kept:

```
ξ = HKDF-SHA256(ikm = secp256k1 private key (32 bytes), salt "deltanium/pq-system", info "ML-DSA-87 keygen v1", 32)
signature: pure ML-DSA-87 (hedged), FIPS 204 context "deltanium/system v1", over UTF-8 of scope(message)
```

The context differs from users' (`deltanium/request v1`), so a system signature is never taken as a user's or the
reverse. Central's and Super Admin's ML-DSA public keys are pinned per network in the code of Central, every Blocker
and every Store (as their ECDSA keys are pinned in config; env `CENTRAL_DSA_PUBLIC_KEY` and
`SUPER_ADMIN_DSA_PUBLIC_KEY` override). `GET /api/explorer/keys` shows both keys, and `GET /api/version` on every node
shows their SHA-256 and `PQ_SYSTEM_REQUIRED_SINCE`, so anyone can compare them.

| Where | ML-DSA signature | Checked by |
|---|---|---|
| Block | the creator's over the block id (`creatorPqSignature`, key in `creatorDsa`) and Central's over the slot plus `"\|dsa:" + sha256hex(creatorDsa)` (`centralAuthorizationPqSignature`) | every Blocker |
| Block slot request | the Block Creator's over the request plus the hash of its key; the first one binds that key at Central, another key later is refused | Central |
| TopUp | Central's (`pqSignature`) and Super Admin's (`superAdminPqSignature`) over the SignPayload | Blockers |
| LedgerRows, StorageTerm | Central's (`pqSignature`) | Blockers, Stores |
| Monthly storage contract | Central's over the contract hash (`centralPqSignature`) | Stores, Blockers |
| Paid redemption | Super Admin's (`auth.pqSignature` of the row) | Blockers |
| Central's requests to Stores | `X-Central-PQ-Signature` | Stores |
| Decisions | Central's (`pqSignature`) | Blockers |
| Super Admin to Central (top-up approval, redemption, node approval, admin requests) | `X-SuperAdmin-PQ-Signature` | Central |

From `PQ_SYSTEM_REQUIRED_SINCE` (testnet 2026-12-04 16:00 UTC; mainnet 2026-12-08 12:00 UTC) each of these needs its ML-DSA
half. Older blocks and txs are history. Once a block in the chain needed it, every later block does, so a back-dated
timestamp cannot skip the rule. Forging Central's or a Block Creator's ECDSA signature alone gets nothing: Central's
ML-DSA slot signature names the creator's ML-DSA key. The Super Admin tools (`ops/syspq.py`, `noderegs.py`,
`admin_post.py`, the top-up script) sign both halves from the same key file.

**Users' other requests (chat, Stores).** From the same time, a key that has bound `dsa` also needs `X-PQ-Signature`
on every state-changing request (POST, PUT, PATCH, DELETE) to Central's other endpoints (chat, calls, rekeying) and
to every Store (uploads, posts, contracts, deletes, reactions). Stores read the binding from a Blocker
(`/api/social/profile/{pk}`). Reads (GET) stay ECDSA only.

## 4. Key rotation (mainnet, App 1.4.6)

A key can move its account to a new key pair for good, for example when its recovery phrase may be exposed. The old
key sends a `KeyRotation` (its own signed `POST /api/tx/submit`, with **ECDSA and its bound ML-DSA-87 signature**) naming
the successor in `data.successor`. The successor consents with its ECDSA and its bound ML-DSA signature over

```
scope("deltanium/rotate v1\n" + old key + "\n" + new key)      (keys compressed, lowercase hex)
```

so nobody can push an account onto someone else's key. Both keys must have bound ML-DSA keys first (the App binds the
new one, free, and waits for a block). Someone who only broke the secp256k1 key cannot rotate, since the old key's
ML-DSA signature is required. Someone who has the old recovery phrase can, so rotating is a race: the App says so.

Effects, applied the same way by every Blocker from the chain:

- The old key signs nothing after the rotation's signed time: Central, every Blocker (ledger rows, social and value
  txs) and every Store refuse it.
- Central moves its whole balance to the successor in one `rotate` ledger row that carries the rotation request.
  D sent to the old key later is refused, and the error names the successor. A rotation is free.
- The successor gets the profile fields it has not set, the followers and the follows. Later follows of the old key
  land on the successor. `GET /api/social/profile/{pk}` shows `rotatedTo`, `rotatedAt`, `rotatedFrom` and `currentKey`.
- A key rotates once. Its successor can rotate on later.

- The successor renews the old key's stored files: Stores list and renew the items of every key it took over, under
  the successor's own monthly contracts.

A key holding a node bond must withdraw it before rotating.

## 5. Node keys (mainnet)

Blockers and Stores bind their own ML-DSA-87 key on chain, like users: each node derives it from its secp256k1 node
key (the same HKDF as §3) and sends a free `ProfileUpdate` with `dsa` (16-bit proof of work in `X-PQ-Bind-Work`)
about 30 seconds after start. Once bound:

- Its requests to Central carry `X-PQ-Signature` (request context, as a user's), and Central requires it.
- Its DLTP HELLO answer carries `X-Node-PQ-Proof`: the ML-DSA signature (system context) over
  `scope("DLTP-ID|" + sha256hex(TLS certificate))`. Central, the Blockers and the App check it against the node's
  bound key.
- Its version attestation on each tx (`DELTANIUM-TX-VERSION…`) carries `pqSignature`; Central's API attestation does
  too, checked against Central's pinned key.
- A Store signs each storage contract hash with ML-DSA too (`storageNodePqSignature`); the Blockers require it for
  contracts made after the Store bound its key.

From `PQ_SYSTEM_REQUIRED_SINCE` a missing or invalid ML-DSA half is refused. A node that has not bound a key yet is
checked on ECDSA only, so binding never locks a node out.

## 6. Followers and subscribers posts: group keys over ML-KEM (mainnet, App 1.4.9)

Umbral PRE rested on secp256k1 and has been removed (App, Central and Stores). Followers and subscribers posts use
group keys (policyScheme `CPQ3`, tags `followers-v3:YYYY-MM` and `subscribers-v3:YYYY-MM`), on every platform including
the web:

- Each tag has a group key `G = HKDF-SHA256(BIP39 seed, salt "deltanium/group v1", info tag)`. It comes from the
  phrase, not the secp256k1 key, so breaking the public key does not give it.
- The post's content key is sealed under G: `DGK3 | nonce | AES-256-GCM(G, K, aad = "DGK3" + tag)`.
- Each follower (subscriber) gets G once per month, wrapped DQH2 (secp256k1 + ML-KEM-1024) for their published ML-KEM
  key. Central stores these grants where it stored PRE rekeys, with the same access rules (follow, or a paid
  subscription for `subscribers-v3`), and sees only ciphertext. A follower without an ML-KEM key gets no grant (never a
  classical wrap); they are granted once they publish one.
- Someone who unfollows or stops paying gets no grant for later months.

Central keeps grants for these tags only; posts made with PRE are no longer readable.

## 7. 1-1 audio and video calls (mainnet, 2026-12-08)

Calls are direct WebRTC between the two devices. Central only relays the call setup and keeps nothing:

- The offer and answer are each one message signed ECDSA + ML-DSA-87 (`deltanium/call v1`), sent over
  `POST /api/call/signal` and fetched with a signed long poll. Central holds them in memory for at most 60 seconds and
  drops them once delivered. They are never logged, never written to disk or the chain, and there is no call history
  in the app.
- Each call has fresh keys: the caller sends a one-time ML-KEM-1024 key and a one-time secp256k1 key, and the callee
  answers with the ML-KEM ciphertext and its own one-time key. `K = HKDF-SHA256(ss_kem || ss_ecdh)`, bound to both
  signed messages. Each direction gets its own key, ratcheted every 5 minutes; all keys are wiped at hang-up.
- Audio and video frames are encrypted end to end with K (WebRTC insertable streams, AES-GCM) inside DTLS-SRTP, so a
  TURN relay sees only ciphertext.
- Both screens show 4 emoji derived from K; if they match, nobody is in the middle.
- A call rings only while the app is open, and only if the callee follows the caller.

Limits: the WebRTC frame cipher uses a 128-bit AES key derived from K; the ML-KEM layer is what protects K from a
quantum attacker. Both devices see each other's IP address unless a TURN relay is used.

## 8. Not covered yet

- A second, non-lattice KEM layer (HQC), once FIPS 207 is final.
- Hybrid TLS (X25519MLKEM768): needs a proxy in front of IIS 8.5 or a newer Windows Server.
