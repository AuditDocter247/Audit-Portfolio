# Security Review: SourceFiEscrow.sol

**Reviewer:** 247 Audit Doctor (@AuditDocter247)
**Contact:** AuditDocter247@proton.me
**Portfolio:** auditdocter247.github.io/Audit-Portfolio/
**Reviewed:** 10 September 2026 | **Issued:** 2 December 2026
**Repo:** github.com/Ubaidreak/sourcefi-arc-escrow (`contracts/SourceFiEscrow.sol`, `main` branch, 150 lines)

## Disclaimer

This is a free, time-boxed manual review carried out to build my track record. It is not a full audit and does not guarantee the absence of vulnerabilities. Scope was the single contract file above. I did not review the test suite, deployment scripts, the frontend or Circle integration, or verify that the Arc Testnet deployment matches this source.

## Summary

SourceFiEscrow is a compact USDC escrow with buyer confirmation, platform-arbitrated disputes and a permissionless auto-release timeout. I found no way for an external attacker to steal escrowed funds or double-release an order. The findings below are almost all about the trusted `platform` role and a few edge cases around it.

| ID | Title | Severity |
|----|-------|----------|
| M-01 | `setPlatform` is single-step, and a bad address permanently locks disputed orders | Medium |
| L-01 | `setAutoReleasePeriod` has no bounds (zero removes buyer protection, huge values halt funding) | Low |
| L-02 | Caller-chosen `orderId` can be squatted | Low |
| I-01 | Arbitration is fully centralised | Informational |
| I-02 | USDC blacklisting can block a release path | Informational |

## What's done well

- Checks-effects-interactions is followed correctly. `confirmDelivery`, `resolveDispute` and `autoRelease` all set the new status before calling `safeTransfer`.
- `nonReentrant` is applied to every function that moves funds.
- `SafeERC20` is used throughout, and the token address is `immutable`.
- The `Status` enum gates every transition properly. Each order reaches `Released` or `Refunded` exactly once, and I found no path that pays out twice.
- Custom errors are used instead of revert strings.
- The deadline is stored per order at funding time, so changing `autoReleasePeriod` later does not retroactively alter existing orders.

## Findings

### [M-01] `setPlatform` is single-step, and a bad address permanently locks disputed orders

**Severity:** Medium (high impact, low likelihood)
**Location:** `setPlatform` (L134-139), `resolveDispute` (L110-120)

`platform` is the only address that can call `resolveDispute`, and the only address that can call `setPlatform`. `setPlatform` takes effect immediately with a zero-address check only. If it is ever called with a mistyped, wrong-network or otherwise inaccessible address, nobody can call `setPlatform` again to fix it, and nobody can resolve any order in `Disputed` status. Those funds are locked in the contract permanently. There is also no timeout, so a platform key that is simply lost or unresponsive has the same effect.

**Recommendation:** Use a two-step handover: `proposePlatform(newPlatform)` followed by `acceptPlatform()` called from the new address (the `Ownable2Step` pattern). Consider also adding a dispute timeout after which a fallback applies, for example refunding the buyer or allowing buyer and supplier to settle by mutual agreement, so a dead platform key cannot freeze funds.

### [L-01] `setAutoReleasePeriod` has no bounds

**Severity:** Low
**Location:** `setAutoReleasePeriod` (L141-145), `fundOrder` (L72), `autoRelease` (L126)

`platform` can set `autoReleasePeriod` to any `uint256`, which has two failure modes:

1. **Zero.** New orders get `deadline = block.timestamp`, so `autoRelease` (callable by anyone) passes immediately after funding. The buyer's window to inspect delivery, confirm or dispute effectively disappears, which defeats the purpose of the escrow.
2. **Very large values.** `block.timestamp + autoReleasePeriod` overflows and reverts under Solidity 0.8 checked arithmetic, so `fundOrder` stops working for everyone until the value is corrected. Large values that do not overflow leave supplier funds locked for an impractically long time unless the buyer acts.

This needs the platform to act maliciously or by mistake, hence Low.

**Recommendation:** Add constants and a bounds check, for example `MIN_PERIOD = 1 days` and `MAX_PERIOD = 90 days`, and revert if `newPeriod` falls outside them.

### [L-02] Caller-chosen `orderId` can be squatted

**Severity:** Low
**Location:** `fundOrder` (L67-86)

`orderId` is supplied by the caller and is first-come, first-served. Anyone who sees a pending `fundOrder` transaction, or can predict the ID, can fund that ID first with their own supplier address. The legitimate transaction then reverts with `OrderAlreadyExists`. The attacker's funds are recoverable (they can name themselves as supplier and confirm), so the grief is cheap. Practical risk depends on how the app generates IDs and how visible pending transactions are on Arc.

**Recommendation:** Key orders on `keccak256(abi.encode(msg.sender, orderId))`, derive the ID on-chain from a per-buyer nonce, or have the platform register order IDs before funding.

### [I-01] Arbitration is fully centralised

`resolveDispute` lets `platform` send the funds to either party with no on-chain evidence check, appeal or delay. This matches the stated design ("platform-arbitrated"), but it should be made explicit to buyers and suppliers, since the platform key is effectively the trust root for every disputed order.

### [I-02] USDC blacklisting can block a release path

If the supplier or buyer address is blacklisted by the token, `safeTransfer` to that address reverts. `confirmDelivery` and `autoRelease` to a blacklisted supplier would then fail. The buyer can still raise a dispute and the platform can refund, so funds are not lost, but the recovery path depends on the platform acting.

## Closing note

This is a well-structured contract for a hackathon build. Fixing M-01 and adding bounds for L-01 are small changes with a large effect on how far users have to trust a single admin key. I'm happy to re-check the fixes.

If this review was useful, a short testimonial (a line or two on what it helped with, and whether I can quote it) would mean a lot as I build my track record. Thanks for building in the open.