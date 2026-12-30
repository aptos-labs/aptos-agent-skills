---
name: ts-sdk-account
description:
  "How to create and use Account (signer) in @aptos-labs/ts-sdk. Covers Account.generate(), fromPrivateKey(),
  fromDerivationPath(), Ed25519 vs SingleKey vs MultiKey vs Keyless, post-quantum ML-DSA-44 (FIPS 204) and
  SLH-DSA-SHA2-128s (FIPS 205) opt-in subpaths, AIP-80 formatting, and serialization (fromHex/toHex). Triggers on:
  'Account.generate', 'Account.fromPrivateKey', 'Ed25519PrivateKey', 'MlDsa44PrivateKey', 'SlhDsaSha2128sPrivateKey',
  'ML-DSA-44', 'SLH-DSA', 'post-quantum', 'SDK account', 'mnemonic', 'SingleKeyAccount', 'MultiKeyAccount',
  'KeylessAccount', 'AIP-80'."
license: MIT
metadata:
  author: aptos-labs
  version: "1.1"
  category: sdk
  tags:
    [
      "typescript",
      "sdk",
      "account",
      "signer",
      "private-key",
      "ed25519",
      "keyless",
      "post-quantum",
      "ml-dsa-44",
      "slh-dsa-sha2-128s",
      "multikey"
    ]
  priority: high
---

# TypeScript SDK: Account (Signer)

## Purpose

Guide creation and use of **Account** (signer) in `@aptos-labs/ts-sdk`. An Account holds address + key material and can
sign transactions and messages. **Creating an Account does NOT create the account on-chain**; use faucet or transfer to
fund it.

## ALWAYS

1. **Use `Account.generate()` or `Account.fromPrivateKey()` only in server/script** – never in frontend; use wallet
   adapter for end users.
2. **Load private keys from env (e.g. `process.env.PRIVATE_KEY`) on server** – never hardcode.
3. **Use `account.accountAddress` when building transactions** – pass as sender/secondary signers.
4. **Use `aptos.signAndSubmitTransaction({ signer: account, transaction })`** with the same Account instance that holds
   the key.
5. **Import the opt-in subpath before using post-quantum schemes (`@aptos-labs/ts-sdk@^8.1.0`)** – import
   `@aptos-labs/ts-sdk/ml-dsa-44` or `@aptos-labs/ts-sdk/slh-dsa-sha2-128s` so the scheme self-registers with
   `SingleKeyAccount`, `AnyPublicKey`, and `AnySignature`.
6. **Use hardened 5-segment Aptos BIP-44 paths (`m/44'/637'/a'/c'/i'`) for post-quantum mnemonics** – ML-DSA-44 and
   SLH-DSA-SHA2-128s do not support non-hardened derivation and enforce BIP-39 English wordlist + checksum validation.

## NEVER

1. **Do not use `Account.generate()` or raw private keys in browser/frontend** – use wallet adapter.
2. **Do not hardcode private keys** in source or commit to git.
3. **Do not confuse `Account` (API namespace) with `Account` (signer class)** – API is `aptos.account.*`; signer is the
   class from `Account` module (e.g. `Account.fromPrivateKey`).
4. **Do not call `Account.generate`, `Account.fromDerivationPath`, `AnyPublicKey.deserialize`, or
   `AnySignature.deserialize` for ML-DSA-44 or SLH-DSA-SHA2-128s without importing its subpath first** – unregistered
   schemes throw an error.
5. **Do not serialize or store the expanded 2,560-byte ML-DSA-44 secret key** – `MlDsa44PrivateKey` stores and
   serializes only the 32-byte FIPS 204 seed `ξ`.

---

## Account types (signing schemes)

| Type              | Class                     | `SigningScheme`           | Use case                                                                             |
| ----------------- | ------------------------- | ------------------------- | ------------------------------------------------------------------------------------ |
| Ed25519 (legacy)  | `Ed25519Account`          | `SigningScheme.Ed25519`   | Single Ed25519 key, legacy auth                                                      |
| SingleKey         | `SingleKeyAccount`        | `SigningScheme.SingleKey` | Unified auth (AIP-55): Ed25519, Secp256k1, ML-DSA-44 (FIPS 204), SLH-DSA-SHA2-128s   |
| MultiKey          | `MultiKeyAccount`         | `SigningScheme.MultiKey`  | M-of-N multi-sig across any `SingleKey` schemes (including classical + post-quantum) |
| Keyless           | `KeylessAccount`          | `SigningScheme.SingleKey` | Keyless (e.g. OIDC)                                                                  |
| Federated Keyless | `FederatedKeylessAccount` | `SigningScheme.SingleKey` | Federated keyless                                                                    |

---

## Generate new account (server/script only)

```typescript
import { Account, SigningSchemeInput } from "@aptos-labs/ts-sdk";

// Default: Ed25519 legacy
const ed25519Account = Account.generate();

// SingleKey (unified) with Ed25519
const singleKeyAccount = Account.generate({ scheme: SigningSchemeInput.Ed25519, legacy: false });

// SingleKey with Secp256k1
const secpAccount = Account.generate({ scheme: SigningSchemeInput.Secp256k1Ecdsa });

// Access address and public key
const address = ed25519Account.accountAddress;
const pubKey = ed25519Account.publicKey;
```

---

## From private key

```typescript
import { Account, Ed25519PrivateKey, Secp256k1PrivateKey } from "@aptos-labs/ts-sdk";

// Ed25519 legacy (default)
const privateKeyHex = process.env.PRIVATE_KEY!; // e.g. "0x..." or AIP-80 prefixed
const privateKey = new Ed25519PrivateKey(privateKeyHex);
const account = Account.fromPrivateKey({ privateKey });

// Ed25519 SingleKey (unified)
const accountSingle = Account.fromPrivateKey({
  privateKey: new Ed25519PrivateKey(privateKeyHex),
  legacy: false
});

// Secp256k1 (always SingleKey)
const secpKey = new Secp256k1PrivateKey(process.env.SECP_KEY!);
const accountSecp = Account.fromPrivateKey({ privateKey: secpKey });

// Optional: fixed address (e.g. after key rotation)
const accountWithAddr = Account.fromPrivateKey({
  privateKey,
  address: "0x..."
});
```

---

## From mnemonic (derivation path)

```typescript
import { Account, SigningSchemeInput } from "@aptos-labs/ts-sdk";

const mnemonic = "word1 word2 ... word12";
const path = "m/44'/637'/0'/0'/0'"; // Aptos BIP-44 hardened path

// Ed25519 legacy
const acc = Account.fromDerivationPath({ mnemonic, path });

// Ed25519 SingleKey
const accSingle = Account.fromDerivationPath({ mnemonic, path, legacy: false });

// Secp256k1
const accSecp = Account.fromDerivationPath({
  scheme: SigningSchemeInput.Secp256k1Ecdsa,
  mnemonic,
  path: "m/44'/637'/0'/0/0"
});
```

---

## Post-Quantum Accounts (ML-DSA-44 & SLH-DSA-SHA2-128s)

Requires **`@aptos-labs/ts-sdk@^8.1.0`**. Post-quantum primitives live on **opt-in, tree-shakeable subpath exports** so
`@noble/post-quantum` is only bundled when used:

- `@aptos-labs/ts-sdk/ml-dsa-44` — **ML-DSA-44 (FIPS 204)**, exports `MlDsa44PrivateKey`, `MlDsa44PublicKey`,
  `MlDsa44Signature`.
- `@aptos-labs/ts-sdk/slh-dsa-sha2-128s` — **SLH-DSA-SHA2-128s (FIPS 205 / AIP-137)**, exports
  `SlhDsaSha2128sPrivateKey`, `SlhDsaSha2128sPublicKey`, `SlhDsaSha2128sSignature`.

Both schemes use unified **`SigningScheme.SingleKey`** (`SingleKeyAccount`) or **`SigningScheme.MultiKey`**
(`MultiKeyAccount`) authenticators (AIP-55) — never legacy auth.

### Scheme reference

| Property                | ML-DSA-44 (FIPS 204)                                   | SLH-DSA-SHA2-128s (FIPS 205 / AIP-137)         |
| ----------------------- | ------------------------------------------------------ | ---------------------------------------------- |
| Subpath export          | `@aptos-labs/ts-sdk/ml-dsa-44`                         | `@aptos-labs/ts-sdk/slh-dsa-sha2-128s`         |
| `SigningSchemeInput`    | `SigningSchemeInput.MlDsa44` (`4`)                     | `SigningSchemeInput.SlhDsaSha2128s` (`3`)      |
| `SigningScheme`         | `SigningScheme.SingleKey` (`2`) / `MultiKey` (`3`)     | `SigningScheme.SingleKey` (`2`) / `MultiKey`   |
| `AnyPublicKeyVariant`   | `AnyPublicKeyVariant.MlDsa44` (`6`)                    | `AnyPublicKeyVariant.SlhDsaSha2_128s` (`5`)    |
| `AnySignatureVariant`   | `AnySignatureVariant.MlDsa44` (`5`)                    | `AnySignatureVariant.SlhDsaSha2_128s` (`4`)    |
| `PrivateKeyVariants`    | `PrivateKeyVariants.MlDsa44` (`"ml-dsa-44"`)           | `PrivateKeyVariants.SlhDsaSha2128s`            |
| Private key size        | **32 B** (seed `ξ`; 2,560 B secret key derived lazily) | **48 B** (SK seed + PRF seed + PK seed)        |
| Public key size         | **1,312 B** (1,315 B BCS in `AnyPublicKey`)            | **32 B** (35 B BCS in `AnyPublicKey`)          |
| Signature size          | **2,420 B** (2,423 B BCS in `AnySignature`)            | **7,856 B** (7,859 B BCS in `AnySignature`)    |
| AIP-80 prefixes         | `ml-dsa-44-priv-`, `ml-dsa-44-pub-`, `ml-dsa-44-sig-`  | `slh-dsa-sha2-128s-priv-`                      |
| Signing mode            | **Hedged (randomized)** pure ML-DSA-44 (empty context) | **Deterministic** pure SLH-DSA (empty context) |
| SLIP-0010 root HMAC key | `"ML-DSA-44 seed"` → 32 B `k_d`                        | `"SLH-DSA-SHA2-128s seed"` → 48 B `k_d \|\| c` |
| Max in 64 KiB MultiKey  | **17** key+sig pairs (`3,738 B` each)                  | **8** key+sig pairs (`7,894 B` each)           |
| Gas / performance       | Fast verify (~47 µs), no gas surcharge (size gas only) | Slow JS sign (~0.8 s); consider a Worker       |

> **On-chain feature flag (ML-DSA-44):** Verified on-chain when VM feature flag `ML_DSA_44_SIGNATURE` (`133`) is enabled
> (enabled on localnet/tests; check network governance activation before mainnet/testnet deployment).
>
> **REST JSON discriminator (ML-DSA-44):** `aptos-core` serializes `"type": "ml_dsa44"` (no underscore before `44`),
> whereas `anyPublicKeyVariantToString(AnyPublicKeyVariant.MlDsa44)` returns `"ml_dsa_44"`. Any REST/JSON parser should
> accept both `"ml_dsa44"` and `"ml_dsa_44"`.

### Generate, import, and derive post-quantum accounts

```typescript
import { Account, SigningScheme, SigningSchemeInput } from "@aptos-labs/ts-sdk";
// Importing each subpath self-registers it with SingleKeyAccount, AnyPublicKey, and AnySignature
import { MlDsa44PrivateKey } from "@aptos-labs/ts-sdk/ml-dsa-44";
import { SlhDsaSha2128sPrivateKey } from "@aptos-labs/ts-sdk/slh-dsa-sha2-128s";

// 1. Generate SingleKeyAccount (signingScheme === SigningScheme.SingleKey)
const mlDsaAccount = Account.generate({ scheme: SigningSchemeInput.MlDsa44 });
const slhDsaAccount = Account.generate({ scheme: SigningSchemeInput.SlhDsaSha2128s });
console.assert(mlDsaAccount.signingScheme === SigningScheme.SingleKey);

// 2. Import from AIP-80 private key (load from env on server; pass strict=true to enforce AIP-80 prefix)
const mlDsaKey = new MlDsa44PrivateKey(process.env.ML_DSA_44_PRIVATE_KEY!, true); // "ml-dsa-44-priv-0x..."
const mlDsaFromKey = Account.fromPrivateKey({ privateKey: mlDsaKey });

const slhDsaKey = new SlhDsaSha2128sPrivateKey(process.env.SLH_DSA_PRIVATE_KEY!, true); // "slh-dsa-sha2-128s-priv-0x..."
const slhDsaFromKey = Account.fromPrivateKey({ privateKey: slhDsaKey });

// 3. Derive from BIP-39 English mnemonic (strict hardened 5-segment Aptos BIP-44 path only)
const path = "m/44'/637'/0'/0'/0'";
const mlDsaDerived = Account.fromDerivationPath({
  scheme: SigningSchemeInput.MlDsa44,
  mnemonic: process.env.MNEMONIC!,
  path
});

const slhDsaDerived = Account.fromDerivationPath({
  scheme: SigningSchemeInput.SlhDsaSha2128s,
  mnemonic: process.env.MNEMONIC!,
  path
});
```

### AIP-80 formatting and memory hygiene

```typescript
import { PrivateKey, PrivateKeyVariants } from "@aptos-labs/ts-sdk";
import { MlDsa44PrivateKey, MlDsa44PublicKey, MlDsa44Signature } from "@aptos-labs/ts-sdk/ml-dsa-44";

const key = MlDsa44PrivateKey.generate();
const aip80Priv = key.toAIP80String(); // "ml-dsa-44-priv-0x..." (treat as secret; never log)
const aip80Pub = key.publicKey().toAIP80String(); // "ml-dsa-44-pub-0x..."
const aip80Sig = key.sign("0x68656c6c6f").toAIP80String(); // "ml-dsa-44-sig-0x..."

// Parse AIP-80 public key or signature (pass strict=true to require the AIP-80 prefix)
const pub = new MlDsa44PublicKey(aip80Pub, true);
const sig = new MlDsa44Signature(aip80Sig, true);

// Format raw hex private key to AIP-80
const formatted = PrivateKey.formatPrivateKey("0x...", PrivateKeyVariants.MlDsa44);

// Best-effort overwrite of seed and expanded secret key buffers when done
key.clear();
```

### MultiKey (hybrid classical + post-quantum multisig)

`MultiKeyAccount` supports mixing post-quantum and classical `SingleKey` signers in an M-of-N threshold scheme and
automatically enforces Aptos's 64 KiB (65,536-byte) signed transaction limit:

```typescript
import { Account, MultiKeyAccount, SigningSchemeInput } from "@aptos-labs/ts-sdk";
import "@aptos-labs/ts-sdk/ml-dsa-44";

const mlDsaSigner = Account.generate({ scheme: SigningSchemeInput.MlDsa44 });
const ed25519Signer = Account.generate({ scheme: SigningSchemeInput.Ed25519, legacy: false });

// 2-of-2 hybrid post-quantum + classical MultiKeyAccount
const hybridAccount = MultiKeyAccount.fromPublicKeysAndSigners({
  publicKeys: [mlDsaSigner.publicKey, ed25519Signer.publicKey],
  signaturesRequired: 2,
  signers: [mlDsaSigner, ed25519Signer]
});
```

### Registration requirement for `AnyPublicKey` and `AnySignature`

If a module only deserializes BCS payloads or transaction authenticators without referencing `MlDsa44PrivateKey` /
`SlhDsaSha2128sPrivateKey` directly, add a **side-effect import** at startup so the variant deserializers are
registered:

```typescript
import { AnyPublicKey, AnySignature, Deserializer } from "@aptos-labs/ts-sdk";
import "@aptos-labs/ts-sdk/ml-dsa-44";
import "@aptos-labs/ts-sdk/slh-dsa-sha2-128s";

const anyPubKey = AnyPublicKey.deserialize(new Deserializer(pubKeyBcsBytes));
const anySig = AnySignature.deserialize(new Deserializer(sigBcsBytes));
```

---

## Auth key (for rotation / lookup)

```typescript
const authKey = Account.authKey({ publicKey: account.publicKey });
// Use authKey.derivedAddress() for address derivation; useful for multi-account lookup
```

---

## Serialization (toHex / fromHex)

To persist or restore a signer on a server (never expose private keys to frontend), prefer storing the AIP-80 private
key (`privateKey.toAIP80String()`) or BCS bytes (`privateKey.bcsToBytes()`) and restoring via `Account.fromPrivateKey`.
On `@aptos-labs/ts-sdk` v7 and earlier, `AccountUtils` was also exported from the main barrel (it is not re-exported
from the main `@aptos-labs/ts-sdk` entry in v8+):

```typescript
// Recommended (v8+): persist AIP-80 key in secret manager / env and restore with Account.fromPrivateKey
const secretAip80 = account.privateKey.toAIP80String();
```

```typescript
// Legacy (ts-sdk <= v7): AccountUtils hex serialization
import { Account, AccountUtils } from "@aptos-labs/ts-sdk";

const account = Account.generate();

// Serialize to hex (includes private key – treat as secret)
const hex = AccountUtils.toHexString(account);

// Deserialize back
const restored = AccountUtils.fromHex(hex);

// Typed deserialize
const edAccount = AccountUtils.ed25519AccountFromHex(hex);
const singleAccount = AccountUtils.singleKeyAccountFromHex(hex);
const multiAccount = AccountUtils.multiKeyAccountFromHex(hex);
const keylessAccount = AccountUtils.keylessAccountFromHex(hex);
```

---

## Signing

```typescript
// Sign message (returns Signature)
const sig = account.sign(messageHex);

// Sign transaction (returns Signature; for submit use aptos.transaction.sign + submit)
const txSig = account.signTransaction(rawTransaction);

// With authenticator (used by SDK internally for submit)
const auth = account.signWithAuthenticator(messageHex);
```

---

## Verify signature

```typescript
const ok = account.verifySignature({ message: messageHex, signature: sig });

// Async (if key type needs on-chain state)
const okAsync = await account.verifySignatureAsync({
  aptosConfig: aptos.config,
  message: messageHex,
  signature: sig
});
```

---

## Derive account from private key (on-chain lookup)

When the same key may have multiple on-chain accounts (e.g. after rotation), use internal derivation + lookup:

```typescript
// Returns list of accounts owned by this key on chain
const accounts = await aptos.deriveOwnedAccountsFromSigner({
  signer: account
});
// Prefer wallet or explicit address for production; this is for scripts/tooling
```

---

## Common mistakes

| Mistake                                                         | Correct approach                                                                                   |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Using `Account.generate()` in frontend                          | Use wallet adapter; generate only in server/script                                                 |
| Hardcoding private key                                          | Load from `process.env` (server) and never commit                                                  |
| Using `aptos.account` as signer                                 | `aptos.account` is API namespace; signer is `Account.fromPrivateKey()` / `Account.generate()`      |
| Expecting account to exist on-chain after generate              | Fund with faucet or transfer first                                                                 |
| Missing subpath import for ML-DSA-44 / SLH-DSA-SHA2-128s        | Import `@aptos-labs/ts-sdk/ml-dsa-44` or `@aptos-labs/ts-sdk/slh-dsa-sha2-128s` to register scheme |
| Using non-hardened derivation path for post-quantum keys        | Use strict hardened 5-segment path `m/44'/637'/a'/c'/i'` and a valid BIP-39 English mnemonic       |
| Exceeding 64 KiB MultiKey tx limit with post-quantum signatures | Keep ML-DSA-44 key+sig pairs ≤ 17 (or SLH-DSA-SHA2-128s ≤ 8) in a single `MultiKeyAccount` tx      |
| Parsing only `"ml_dsa_44"` from REST API responses              | Accept both `"ml_dsa44"` (`aptos-core` JSON tag) and `"ml_dsa_44"`                                 |

---

## References

- SDK: `src/account/Account.ts`, `src/account/Ed25519Account.ts`, `src/account/SingleKeyAccount.ts`,
  `src/account/MultiKeyAccount.ts`, `src/account/AccountUtils.ts`, `src/ml-dsa-44.ts`, `src/slh-dsa-sha2-128s.ts`,
  `src/core/crypto/mlDsa44.ts`, `src/core/crypto/slhDsaSha2128s.ts`, `src/api/account.ts`
- Pattern: [TYPESCRIPT_SDK.md](../../../../patterns/fullstack/TYPESCRIPT_SDK.md)
- Related: [ts-sdk-client](../ts-sdk-client/SKILL.md), [ts-sdk-transactions](../ts-sdk-transactions/SKILL.md),
  [use-ts-sdk](../use-ts-sdk/SKILL.md)
