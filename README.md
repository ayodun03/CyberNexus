# CyberNexus (CBNX) — Neural Network Token Contract

A Clarity smart contract on the Stacks blockchain implementing the **CyberNexus (CBNX)** fungible token with built-in transfer cooldowns, a time-locked token cache system, and an on-chain protocol governance mechanism. All time-based logic is driven by an internal **processing cycle counter** rather than block height or wall-clock time.

---

## Table of Contents

- [Overview](#overview)
- [Token Details](#token-details)
- [Core Concepts](#core-concepts)
- [Public Functions](#public-functions)
- [Read-Only Functions](#read-only-functions)
- [Error Codes](#error-codes)
- [Data Structures](#data-structures)
- [Usage Examples](#usage-examples)
- [Security Considerations](#security-considerations)

---

## Overview

CyberNexus is a feature-rich fungible token contract with three main subsystems:

1. **Neural Transfer** — Token transfers with enforced cooldown periods between sends.
2. **Firewall Cache** — A time-locked escrow vault where tokens are locked for a defined number of processing cycles before they can be retrieved.
3. **Network Protocols** — An on-chain proposal system allowing users to submit and vote on governance protocols within a defined execution window.

---

## Token Details

| Property     | Value             |
|--------------|-------------------|
| Name         | CyberNexus        |
| Symbol       | CBNX              |
| Max Supply   | 55,000,000,000    |
| Standard     | SIP-010 Fungible Token |

---

## Core Concepts

### Processing Cycles

Rather than using block height directly, this contract maintains an internal `current-processing-cycle` counter. This counter must be manually advanced by calling `advance-processing-cycle`. All time-dependent logic — transfer cooldowns, cache lock durations, and protocol voting windows — is measured in units of this cycle counter.

> ⚠️ **Note:** Because `advance-processing-cycle` is permissionless (any principal can call it), cycle advancement is not tied to any specific real-world time interval. Integrators should be aware of this when designing off-chain tooling.

---

## Public Functions

### `advance-processing-cycle`
```
(advance-processing-cycle) → (ok uint)
```
Increments the internal processing cycle counter by 1 and returns the new value. Can be called by any principal.

---

### `neural-transfer`
```
(neural-transfer (amount uint) (destination principal)) → (ok bool)
```
Transfers `amount` CBNX tokens from `tx-sender` to `destination`.

**Cooldown rule:** The sender must wait at least **10 processing cycles** since their last transfer before sending again. Violating this returns `ERR-PROTOCOL-LOCKOUT`.

---

### `encrypt-in-firewall-cache`
```
(encrypt-in-firewall-cache (data-amount uint) (encrypt-duration uint)) → (ok bool)
```
Locks `data-amount` tokens into the contract's escrow (firewall cache) for `encrypt-duration` processing cycles. The tokens are transferred to the contract address and recorded with an unlock cycle (`current-cycle + encrypt-duration`).

> Each principal can hold only one active cache entry at a time.

---

### `decrypt-from-cache`
```
(decrypt-from-cache) → (ok bool)
```
Withdraws the caller's previously cached tokens, provided the current processing cycle has reached or passed the stored `decrypt-cycle`. On success, the cache record is deleted.

**Errors:**
- `u111` — No cache entry found for the caller.
- `u112` — The decrypt cycle has not yet been reached.

---

### `propose-network-protocol`
```
(propose-network-protocol (protocol-code (string-utf8 200)) (preparation-period uint)) → (ok uint)
```
Registers a new governance protocol on-chain. The protocol becomes executable after `preparation-period` cycles from the current cycle. Returns the newly assigned `protocol-id`.

---

### `sync-with-network-protocol`
```
(sync-with-network-protocol (protocol-id uint)) → (ok bool)
```
Registers a node's participation (sync) with an active protocol. Only succeeds if the current processing cycle is still within the protocol's execution window (i.e., before `execute-cycle`).

**Errors:**
- `u113` — Protocol not found.
- `u114` — Protocol execution window has closed.

---

## Read-Only Functions

### `get-processing-cycle`
```
(get-processing-cycle) → uint
```
Returns the current value of the processing cycle counter.

---

## Error Codes

| Code | Constant              | Description                                         |
|------|-----------------------|-----------------------------------------------------|
| `u100` | `ERR-ARCHITECT-ONLY`  | Reserved for architect-only operations              |
| `u101` | `ERR-BANDWIDTH-OVERLOAD` | Reserved for supply/bandwidth overflow           |
| `u102` | `ERR-PROTOCOL-LOCKOUT` | Transfer attempted before cooldown period ends     |
| `u111` | —                     | No firewall cache entry found for caller            |
| `u112` | —                     | Cache decrypt cycle not yet reached                 |
| `u113` | —                     | Network protocol not found                          |
| `u114` | —                     | Protocol execution window has already closed        |

---

## Data Structures

### `stream-last-cycle` (map)
Tracks the processing cycle of each principal's last `neural-transfer`.

```
principal → { last-stream-cycle: uint }
```

### `firewall-cache` (map)
Stores each principal's active token lock record.

```
principal → {
  data-amount: uint,
  encrypt-cycle: uint,
  decrypt-cycle: uint
}
```

### `network-protocols` (map)
Stores all proposed governance protocols.

```
{ protocol-id: uint } → {
  root-admin: principal,
  protocol-code: string-utf8,
  nodes-online: uint,
  nodes-offline: uint,
  is-active: bool,
  compile-cycle: uint,
  execute-cycle: uint
}
```

---

## Usage Examples

### Transfer tokens with cooldown
```clarity
;; Advance cycle first (or confirm enough cycles have passed)
(contract-call? .cybernexus advance-processing-cycle)

;; Transfer 100 CBNX (requires 10+ cycles since last transfer)
(contract-call? .cybernexus neural-transfer u100 'SP2...)
```

### Lock tokens in the firewall cache for 20 cycles
```clarity
;; Lock 500 CBNX for 20 processing cycles
(contract-call? .cybernexus encrypt-in-firewall-cache u500 u20)

;; After 20+ cycles have passed, retrieve them
(contract-call? .cybernexus decrypt-from-cache)
```

### Create and join a governance protocol
```clarity
;; Propose a protocol with a 50-cycle preparation window
(contract-call? .cybernexus propose-network-protocol u"upgrade-v2-params" u50)

;; Sync with the protocol (must be before execute-cycle)
(contract-call? .cybernexus sync-with-network-protocol u0)
```

---

## Security Considerations

- **Permissionless cycle advancement:** Any principal can call `advance-processing-cycle`. This means cooldowns and lock periods can be bypassed if the cycle counter is advanced rapidly. Production deployments should restrict this function or tie it to block production.
- **Single cache entry per user:** Each principal can have only one active firewall cache entry. A second `encrypt-in-firewall-cache` call will overwrite the existing entry's metadata without refunding the first deposit — tokens from the first lock may become permanently inaccessible.
- **`decrypt-from-cache` transfer direction:** The `as-contract` context sends tokens from `(as-contract tx-sender)` back to `tx-sender`. Ensure the contract holds sufficient balance before calling.
- **No minting function exposed:** The contract defines a max supply but does not include a visible mint function in this file. Minting logic should be reviewed in the full contract.
- **`nodes-online` / `nodes-offline` fields are never updated:** The `sync-with-network-protocol` function does not currently increment these counters, making them non-functional placeholders.