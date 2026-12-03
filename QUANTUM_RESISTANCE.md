# Quantum resistance

Status (2026-12-03): **hybrid encryption and hybrid request signatures in force on mainnet** (App 1.4.3).
Related: [TOKENOMICS_V2.md](TOKENOMICS_V2.md) §11 (only the owner moves their D) · [README.md](README.md)

A large quantum computer would break secp256k1 in two ways:

1. **Harvest now, decrypt later.** Ciphertext on Store nodes can be recorded today. Once the ECIES or Umbral key wrap is broken, private posts and messages can be read. This risk exists now.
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

**The rule.** Once a key has bound `dsa`, every request it signs with a timestamp at least **600 seconds** after the binding request's signed timestamp needs a valid ML-DSA signature by the bound key. Without one:

- Central refuses before booking anything (transfers, tips, subscriptions, storage payments, tx fees, redemptions, bonds, social txs).
- Every Blocker refuses ledger rows that debit that key (`auth.pqSignature` on each row), social txs (`data.auth.pqSignature`), and Transfer/Donate mirrors.

The rule uses only the request's own signed timestamp and the chain, so every Blocker reaches the same verdict at any height. The 10-minute grace covers requests signed while the binding was still on its way into a block. Blockers read bindings from their social index (`GET /api/social/profile/{pk}` shows `dsa` and `dsaBoundAt`). Central reads them from the Blockers and also remembers each binding it forwards. `PQ_SIGNATURE_CHECK=enforce|warn|off` (default `enforce`) exists on both for rollout.

**Libraries.** Servers use BouncyCastle.Cryptography 2.6.2 (.NET 8). The App uses `pqcrypto` 0.4.5 (pure Dart, vendored with a fix for dart2js). Both are tested against NIST's ACVP vectors (ML-KEM keyGen/encap/decap, ML-DSA keyGen/sigGen/sigVer), and the App's tests also run in Chrome.

## 3. Not covered yet

- **Keys that never bind `dsa`** (older Apps, unused wallets) are still protected by ECDSA alone. A key-rotation transaction with a deadline is planned.
- **System keys**: Central, Super Admin, Blocker and Store keys, and block signatures, are still ECDSA only.
- **Followers' access via Umbral PRE** has no post-quantum replacement yet. The plan is per-period group keys sent to each follower over ML-KEM.
- A second, non-lattice KEM layer (HQC) for defence in depth.
- Hybrid TLS (X25519MLKEM768) at the reverse proxy.
