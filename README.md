# 🔐 itejozizow37-droid

**Security Researcher · Pentester · Blockchain Auditor**

---

## 📋 Recent Work

### [Vena Protocol — Comprehensive Security Audit](https://github.com/itejozizow37-droid/vena-security-audit)

Full-stack audit of Vena Protocol on Robinhood Chain (chainId 4663).

**Findings:**
- **HIGH** — MiningV2 idle-pool retroactive reward accrual (conditional, requires `totalPower == 0`)
- **HIGH** — Single admin EOA controls all protocol contracts
- **MEDIUM** — Strapi CMS exposes 18 user PII records unauthenticated
- **MEDIUM** — `fundRewards()` transfers before `_updatePool()` — retroactive rate-cap application
- **INFO** — 31,037,430 VENA burned by admin EOA across 5 transactions

**Scope:** Smart contract bytecode reverse engineering, storage-based state machine analysis, MEV sandwich simulation, Strapi CMS recon, OSINT

**Tech:** EVM `eth_call` state overrides, calldata spies, `symevm` symbolic analysis, `eth_getStorageAt` mapping slot brute-force

---

## 🛠️ Skills

`Solidity` · `EVM Bytecode` · `Python` · `JavaScript` · `Web3.py/Ethers.js` · `Strapi` · `OSINT` · `Network Recon`

---

*No unauthorized access. All findings are based on on-chain data analysis and OSINT.*
