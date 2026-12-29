# Aptos TypeScript SDK Reference

**Purpose:** Comprehensive reference for `@aptos-labs/ts-sdk` - the official TypeScript SDK for Aptos blockchain.

**Package:** `@aptos-labs/ts-sdk` (NOT the deprecated `aptos` package)

**Skills:** [use-ts-sdk](../../skills/sdk/typescript/use-ts-sdk/SKILL.md) (orchestrator) ·
[ts-sdk-client](../../skills/sdk/typescript/ts-sdk-client/SKILL.md) ·
[ts-sdk-account](../../skills/sdk/typescript/ts-sdk-account/SKILL.md) ·
[ts-sdk-address](../../skills/sdk/typescript/ts-sdk-address/SKILL.md) ·
[ts-sdk-transactions](../../skills/sdk/typescript/ts-sdk-transactions/SKILL.md) ·
[ts-sdk-view-and-query](../../skills/sdk/typescript/ts-sdk-view-and-query/SKILL.md) ·
[ts-sdk-types](../../skills/sdk/typescript/ts-sdk-types/SKILL.md) ·
[ts-sdk-wallet-adapter](../../skills/sdk/typescript/ts-sdk-wallet-adapter/SKILL.md)

---

## Installation

```bash
npm install @aptos-labs/ts-sdk
```

---

## Client Configuration

```typescript
import { Aptos, AptosConfig, Network } from "@aptos-labs/ts-sdk";

// Testnet (recommended for development)
const config = new AptosConfig({ network: Network.TESTNET });
const aptos = new Aptos(config);
```

### All Network Options

```typescript
const devnetConfig = new AptosConfig({ network: Network.DEVNET });
const testnetConfig = new AptosConfig({ network: Network.TESTNET });
const mainnetConfig = new AptosConfig({ network: Network.MAINNET });

// Custom endpoint (network field is REQUIRED for custom endpoints in v5.2+)
const customConfig = new AptosConfig({
  network: Network.CUSTOM, // Required - cannot be omitted
  fullnode: "https://your-fullnode.example.com/v1",
  indexer: "https://your-indexer.example.com/v1/graphql",
  faucet: "https://your-faucet.example.com"
});
```

---

## Account Management

```typescript
import { Account, Ed25519PrivateKey } from "@aptos-labs/ts-sdk";

// Generate random account (server-side scripts only!)
const account = Account.generate();

// From private key (server-side only - load from env var)
const privateKey = new Ed25519PrivateKey(process.env.PRIVATE_KEY!);
const account2 = Account.fromPrivateKey({ privateKey });

// Fund account (devnet/testnet only)
await aptos.fundAccount({
  accountAddress: account.accountAddress,
  amount: 100_000_000 // 1 APT = 100,000,000 octas
});

// Account queries
const balance = await aptos.getBalance({
  accountAddress: account.accountAddress
});
// Returns bigint in octas (1 APT = 100_000_000 octas)
const resources = await aptos.getAccountResources({
  accountAddress: account.accountAddress
});
const resource = await aptos.getAccountResource({
  accountAddress: account.accountAddress,
  resourceType: `${MODULE_ADDRESS}::counter::Counter`
});
```

### Post-Quantum Accounts (`@aptos-labs/ts-sdk@^8.1.0`)

ML-DSA-44 (FIPS 204) and SLH-DSA-SHA2-128s (FIPS 205) use opt-in, tree-shakeable subpaths so `@noble/post-quantum` stays
out of the main bundle. Importing the subpath self-registers the scheme with `SingleKeyAccount`, `AnyPublicKey`, and
`AnySignature`:

```typescript
import { Account, MultiKeyAccount, SigningSchemeInput } from "@aptos-labs/ts-sdk";
import { MlDsa44PrivateKey } from "@aptos-labs/ts-sdk/ml-dsa-44";
import { SlhDsaSha2128sPrivateKey } from "@aptos-labs/ts-sdk/slh-dsa-sha2-128s";

// Generate unified SingleKeyAccount (SigningScheme.SingleKey)
const mlDsaAccount = Account.generate({ scheme: SigningSchemeInput.MlDsa44 });
const slhDsaAccount = Account.generate({ scheme: SigningSchemeInput.SlhDsaSha2128s });

// From AIP-80 private key (ml-dsa-44-priv-0x... / slh-dsa-sha2-128s-priv-0x...)
const mlDsaFromKey = Account.fromPrivateKey({
  privateKey: new MlDsa44PrivateKey(process.env.ML_DSA_44_PRIVATE_KEY!, true)
});
const slhDsaFromKey = Account.fromPrivateKey({
  privateKey: new SlhDsaSha2128sPrivateKey(process.env.SLH_DSA_PRIVATE_KEY!, true)
});

// From BIP-39 English mnemonic (strict hardened 5-segment Aptos BIP-44 path only)
const derived = Account.fromDerivationPath({
  scheme: SigningSchemeInput.MlDsa44,
  mnemonic: process.env.MNEMONIC!,
  path: "m/44'/637'/0'/0'/0'"
});

// Hybrid 2-of-2 MultiKey (ML-DSA-44 + Ed25519; MultiKey enforces the 64 KiB tx limit)
const ed25519Account = Account.generate({ scheme: SigningSchemeInput.Ed25519, legacy: false });
const hybrid = MultiKeyAccount.fromPublicKeysAndSigners({
  publicKeys: [mlDsaAccount.publicKey, ed25519Account.publicKey],
  signaturesRequired: 2,
  signers: [mlDsaAccount, ed25519Account]
});
```

- **ML-DSA-44 (FIPS 204):** 32 B seed private key (`ml-dsa-44-priv-`), 1,312 B public key (`ml-dsa-44-pub-`), 2,420 B
  hedged signature (`ml-dsa-44-sig-`), `AnyPublicKeyVariant.MlDsa44 = 6`, `AnySignatureVariant.MlDsa44 = 5`, max 17
  key+sig pairs in a 64 KiB `MultiKey` tx. On-chain verification is gated by VM feature flag `133`
  (`ML_DSA_44_SIGNATURE`). REST API emits `"ml_dsa44"`; accept both `"ml_dsa44"` and `"ml_dsa_44"`.
- **SLH-DSA-SHA2-128s (FIPS 205 / AIP-137):** 48 B private key (`slh-dsa-sha2-128s-priv-`), 32 B public key, 7,856 B
  deterministic signature, `AnyPublicKeyVariant.SlhDsaSha2_128s = 5`, `AnySignatureVariant.SlhDsaSha2_128s = 4`, max 8
  key+sig pairs in a 64 KiB `MultiKey` tx.

---

## View Functions (Read-Only)

```typescript
const result = await aptos.view({
  payload: {
    function: `${MODULE_ADDRESS}::counter::get_count`,
    functionArguments: [accountAddress]
  }
});
const count = Number(result[0]);

// With type arguments
const result2 = await aptos.view({
  payload: {
    function: "0x1::coin::balance",
    typeArguments: ["0x1::aptos_coin::AptosCoin"],
    functionArguments: [accountAddress]
  }
});
```

---

## Entry Functions (Transactions)

```typescript
const transaction = await aptos.transaction.build.simple({
  sender: account.accountAddress,
  data: {
    function: `${MODULE_ADDRESS}::counter::increment`,
    functionArguments: []
  }
});

const pendingTx = await aptos.signAndSubmitTransaction({
  signer: account,
  transaction
});

const committedTx = await aptos.waitForTransaction({
  transactionHash: pendingTx.hash
});
```

---

## Sponsored Transactions

```typescript
const transaction = await aptos.transaction.build.simple({
  sender: sender.accountAddress,
  withFeePayer: true,
  data: {
    function: `${MODULE_ADDRESS}::counter::increment`,
    functionArguments: []
  }
});

const senderAuth = aptos.transaction.sign({ signer: sender, transaction });
const feePayerAuth = aptos.transaction.signAsFeePayer({
  signer: feePayer,
  transaction
});

const pendingTx = await aptos.transaction.submit.simple({
  transaction,
  senderAuthenticator: senderAuth,
  feePayerAuthenticator: feePayerAuth
});
```

---

## Multi-Agent Transactions

```typescript
const transaction = await aptos.transaction.build.multiAgent({
  sender: alice.accountAddress,
  secondarySignerAddresses: [bob.accountAddress],
  data: {
    function: `${MODULE_ADDRESS}::escrow::exchange`,
    functionArguments: []
  }
});

const aliceAuth = aptos.transaction.sign({ signer: alice, transaction });
const bobAuth = aptos.transaction.sign({ signer: bob, transaction });

const pendingTx = await aptos.transaction.submit.multiAgent({
  transaction,
  senderAuthenticator: aliceAuth,
  additionalSignersAuthenticators: [bobAuth]
});
```

---

## Type Mappings: Move to TypeScript

| Move Type    | TypeScript Type        | Example                      |
| ------------ | ---------------------- | ---------------------------- |
| `u8`         | `number`               | `255`                        |
| `u16`        | `number`               | `65535`                      |
| `u32`        | `number`               | `4294967295`                 |
| `u64`        | `number \| bigint`     | `1000000`                    |
| `u128`       | `bigint`               | `BigInt("...")`              |
| `u256`       | `bigint`               | `BigInt("...")`              |
| `i8`         | `number`               | `-128` (Move 2.3+)           |
| `i16`        | `number`               | `-32768` (Move 2.3+)         |
| `i32`        | `number`               | `-2147483648` (Move 2.3+)    |
| `i64`        | `number \| bigint`     | Use `bigint` for large vals  |
| `i128`       | `bigint`               | `BigInt("...")` (Move 2.3+)  |
| `i256`       | `bigint`               | `BigInt("...")` (Move 2.3+)  |
| `bool`       | `boolean`              | `true`                       |
| `address`    | `string`               | `"0x1"`                      |
| `String`     | `string`               | `"hello"`                    |
| `vector<u8>` | `Uint8Array \| string` | `new Uint8Array([1,2,3])`    |
| `vector<T>`  | `T[]`                  | `[1, 2, 3]`                  |
| `Object<T>`  | `string`               | Object address as hex string |
| `Option<T>`  | `T \| null`            | Value or `null`              |

---

## Events

```typescript
const events = await aptos.getAccountEventsByEventType({
  accountAddress: MODULE_ADDRESS,
  eventType: `${MODULE_ADDRESS}::counter::IncrementEvent`,
  options: { offset: 0, limit: 25 }
});
```

---

## Gas Profiling

```typescript
// Profile gas usage of a transaction
const gasProfile = await aptos.gasProfile({
  sender: account.accountAddress,
  data: {
    function: `${MODULE_ADDRESS}::module::function_name`,
    functionArguments: []
  }
});
```

---

## Error Handling

```typescript
try {
  const result = await aptos.view({ payload: { ... } });
} catch (error) {
  if (error instanceof Error) {
    const msg = error.message;
    if (msg.includes("RESOURCE_NOT_FOUND")) { /* Resource doesn't exist */ }
    else if (msg.includes("MODULE_NOT_FOUND")) { /* Module not published */ }
    else if (msg.includes("ABORTED")) { /* Move abort */ }
    else if (msg.includes("OUT_OF_GAS")) { /* Ran out of gas */ }
  }
}
```

---

## Fungible Asset Transfers (v1.39+)

```typescript
// Transfer between FA stores directly
await aptos.transferFungibleAssetBetweenStores({
  sender: account,
  fungibleAssetMetadataAddress: metadataAddr,
  senderStoreAddress: fromStore,
  recipientStoreAddress: toStore,
  amount: 1000n
});
```

---

## Bun Runtime Compatibility

When using Bun instead of Node.js, disable HTTP/2 to avoid compatibility issues:

```typescript
const config = new AptosConfig({
  network: Network.TESTNET,
  clientConfig: { http2: false }
});
```

---

## References

- TypeScript SDK: https://aptos.dev/build/sdks/ts-sdk
- API Reference: https://aptos-labs.github.io/aptos-ts-sdk/
- GitHub: https://github.com/aptos-labs/aptos-ts-sdk
- Wallet Adapter: https://aptos.dev/build/sdks/wallet-adapter/dapp
