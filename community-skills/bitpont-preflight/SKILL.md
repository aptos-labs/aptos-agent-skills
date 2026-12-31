---
name: bitpont-preflight
description:
  "Check whether an Aptos mainnet fungible asset balance covers an input amount. Read that balance and the APT gas
  balance at one ledger version using Bitpont's keyless third-party API."
metadata:
  author: bitpont
  category: tooling
  tags: ["aptos", "fungible-asset", "balances", "gas"]
---

# Check an Aptos input balance

Use this check when a wallet or dApp needs to distinguish an insufficient input balance from an unknown gas cost. It
reads mainnet balances only. It does not simulate, sign, or submit a transaction.

## Before the request

Explain that Bitpont will receive the public account address, asset metadata address, and proposed amount. Get the
user's permission before sending their data. If they decline, offer a native Aptos SDK lookup. Never request signing
material.

Use the [fungible asset metadata address](https://aptos.dev/build/smart-contracts/fungible-asset), not a wallet's store
address or a token ticker. Pass a positive integer in the asset's smallest units as a decimal string. Avoid
floating-point conversion. If the user supplies a display amount, confirm the asset's decimals before converting it.

## Read both balances

This Python 3 example requires curl. It uses the public framework account `0x1`, the APT metadata address `0xa`, and one
octa. No API key or wallet connection is needed. See the
[API reference](https://www.bitpont.com/developers/api-reference/) under `POST /api/v1/agent/swap/aptos/preflight`.

```python
import json
import subprocess

# The example uses public constants. Replace them only after the user opts in.
params = {"owner": "0x1", "token": "0xa", "amount": "1"}
# Send JSON through stdin so the values stay out of the command line.
response = subprocess.run(
    [
        "curl", "--silent", "--show-error", "--fail", "--max-time", "15",
        "-H", "Content-Type: application/json", "--data-binary", "@-",
        "https://www.bitpont.com/api/v1/agent/swap/aptos/preflight",
    ],
    input=json.dumps(params),
    text=True,
    capture_output=True,
)
if response.returncode:
    raise RuntimeError(response.stderr.strip() or "Balance check failed")
result = json.loads(response.stdout)

if result.get("state") != "available" or result.get("resource") != "agent.aptosPreflight":
    raise ValueError("No matching preflight result")
data = result["data"]
# Reject a mismatched chain or request, even on a successful HTTP response.
if data["chainId"] != 1 or any(data[k] != v for k, v in params.items()):
    raise ValueError("Unexpected network, owner, token, or amount")
if not str(data["ledgerVersion"]).isdigit():
    raise ValueError("Missing ledger version")
balance = int(data["balanceBaseUnits"])
gas_balance = int(data["gasBalanceBaseUnits"])
covered = balance >= int(params["amount"])
if data["coversInput"] is not covered:
    raise ValueError("Inconsistent coverage result")

print("Ledger version", data["ledgerVersion"])
print("Input balance in base units", balance, "covers input", covered)
print("APT balance in octas", gas_balance, "gas status", data["gasState"])
```

## Interpret the result

- Report the ledger version and whether the input was covered at that version. A later transfer can change the result.
- If the input is APT, both fields describe the same funds. Never add them together.
- When `gasState` is `simulation-required` or `networkFeeBaseUnits` is null, report the fee as unknown. Even with
  `coversInput: true`, the wallet may lack enough APT for gas. Use a separate simulation to estimate fees.
- On HTTP 400, recheck the two addresses and integer amount. On HTTP 429, respect `Retry-After`. On a timeout,
  unavailable response, or failed consistency check, report the balance as unknown and stop. Never substitute zero.
