# 247 Audit Doctor — Smart Contract Security Portfolio

Public portfolio of Solidity security findings and reviews by **[AuditDocter247](https://github.com/AuditDocter247)** — independent smart contract security auditor. Manual-first review, Secureum Findings 101 format.

📇 Full profile & contact: [github.com/AuditDocter247](https://github.com/AuditDocter247)

---

## Findings

**Finding #007 — Storage Collision via Delegatecall Proxy** · `Vault.sol / VaultLogic.sol` · **Critical**
Mismatched storage layouts between proxy and logic contract let ordinary logic calls overwrite the proxy's implementation and owner slots — enabling full takeover or permanent bricking. Parity-class bug.
→ [View report](finding-007-storage-collision-delegatecall.html)

**Finding #006 — CEI Violation in transferFrom** · `FishingToken (BEP-20)` · **Low**
Live BSC token template moves funds before checking allowance — safe today via atomicity, but a latent risk that becomes exploitable under plausible future changes. Correctly triaged Low, not Critical.
→ [View report](finding-006-cei-transferfrom.html)

**Finding #005 — Permanent Denial of Service via Push-Payment Loop** · `InvestmentPool.sol` · **High**
A single ETH-rejecting contract in the investor array permanently freezes all deposits by reverting the refund loop for everyone.
→ [View report](finding-005-dos-push-payment-loop.html)

**Finding #004 — Oracle Manipulation via Spot Price** · `LendingPool.sol` · **Critical**
Collateral over-valuation via a manipulable single-pool spot price, enabling flash-loan-funded over-borrowing.
→ [View report](finding-004-lendingpool-oracle-manipulation.html)

**Finding #003 — Unprotected Initialiser Front-Running** · `DeFiTreasury.sol` · **Critical**
Ownership hijack via a race condition on an unguarded `initialise()` in a proxy pattern.
→ [View report](finding-003-defitreasury-initialise.html)

**Finding #002 — Missing Access Control** · **Critical**
Missing access control on a privileged function.
→ [View report](finding-002-access-control.html)

**Finding #001 — EtherStore Reentrancy** · **Critical**
Classic reentrancy via state updated after an external call (CEI violation).
→ [View report](finding-001-etherstore.html)

---

## Clean Review

**Anisian — Clean Review**
A review that surfaced no exploitable issues — documenting a contract that held up.
→ [View report](review-anisian-clean-report.html)


## Client Reviews

**SourceFi Escrow — Real-World Review (ETHOnline 2026)** · `SourceFiEscrow.sol` · **1 Medium, 2 Low, 2 Informational**
Free manual review of a hackathon USDC escrow. Key finding: single-step `setPlatform` handover can permanently lock disputed funds. → [View report](https://github.com/AuditDocter247/Audit-Portfolio/blob/main/sourcefi.md)


---

*Independent Solidity auditor · UK · Building in public · Contact via [github.com/AuditDocter247](https://github.com/AuditDocter247)*
