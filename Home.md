# 🛡️ Welcome to the BlocTag (`locktrace-blockchain`) Wiki

**BlocTag (BCT)** — *Developed by LockTrace* — is a high-throughput, non-custodial **Layer-1 Blockchain** combining **Hybrid Proof-of-Work (PoW) + 2/3 Quorum Validator Attestation + Observer Staking**, **3-Phase Atomic CAS Sequencing**, **On-Chain SocialFi (Space & Protocol Rooms)**, **Decentralized Naming (`.bct` BNS)**, and a **Cross-Chain Base L2 Bridge (`wBCT`)**.

> **Current Production Release:** `v2.19.0`  
> **Live Mainnet Explorer & Web App (PWA):** [https://www.locktrace.space](https://www.locktrace.space)  
> **Official Repository:** [LodosLawson/locktrace-blockchain](https://github.com/LodosLawson/locktrace-blockchain)  
> **Official Socials:** X: [@bloctag](https://x.com/bloctag) · Telegram: [@LOCKTRACESPACE](https://t.me/LOCKTRACESPACE) · Instagram: [@bloctag](https://www.instagram.com/bloctag)

---

## 📌 Quick Navigation

1. [Project Status & Live Mainnet Addresses](#-1-project-status--live-mainnet-addresses)
2. [Core Architecture & Consensus (50/40/10)](#-2-core-architecture--consensus-504010)
3. [Tokenomics, Fees & Royalty Distribution](#-3-tokenomics-fees--royalty-distribution)
4. [Non-Custodial Staking & Slashing Model](#-4-non-custodial-staking--slashing-model)
5. [On-Chain SocialFi: Space, Protocol Rooms & Provenance](#-5-on-chain-socialfi-space-protocol-rooms--provenance)
6. [2-Step Recipient-Consent Asset Transfers](#-6-2-step-recipient-consent-asset-transfers)
7. [Cross-Chain Bridge (Base L2 `wBCT`)](#-7-cross-chain-bridge-base-l2-wbct)
8. [Security Architecture & Cryptographic Guarantees](#-8-security-architecture--cryptographic-guarantees)
9. [Running a Node / Miner](#-9-running-a-node--miner)
10. [Protocol Roadmap & Version History](#-10-protocol-roadmap--version-history)

---

## 🟢 1. Project Status & Live Mainnet Addresses

| Component | Status | Reference / Address |
| :--- | :---: | :--- |
| **Layer-1 Mainnet (`v2.19.0`)** | 🟢 Live | `https://www.locktrace.space` |
| **Total Supply** | Fixed | `1,000,000,000,000 BCT` (1 Trillion, 8 decimal atomic units $10^8$) |
| **Target Block Time** | Active | `20.0 seconds` (LWMA 20-block difficulty window) |
| **Treasury Vault (L1)** | Active | `BCT_HAZINE_0000000000000000000000000000000000000000` |
| **Validator Stake Vault (L1)** | Active | `BCT_STAKE_VAULT_00000000000000000000000000000000` |
| **Bridge Proof-of-Reserve Vault (L1)** | Active | `BCT_BRIDGE_VAULT_000000000000000000000000000000000` |
| **Burn Address (L1)** | Active | `BCT0000000000000000000000000000000000000000` |
| **Base L2 `wBCT` Contract** | 🟢 Live | [`0xCa6152Ae0E785F90ED65cd706B386E5B83D0EB28`](https://basescan.org/token/0xCa6152Ae0E785F90ED65cd706B386E5B83D0EB28) |
| **Genesis Release Authority** | Verified | `BCT885bc383a03ebed0aa11cedfbfac0d52be3d4080` |

---

## ⚙️ 2. Core Architecture & Consensus (50/40/10)

BlocTag uses a **Hybrid Consensus & 3-Phase Atomic CAS Sequencer**:

- **Tri-Tier Block Reward Split (`0.05 BCT` fixed Treasury subsidy + network fees):**
  - **50%** → PoW Block Proposer (Miner)
  - **40%** → Active Validator Quorum (`>= 1,000 BCT` staked + live ECDSA block attestations within 3-block rolling window; $2/3$ Quorum Finality)
  - **10%** → Passive Observer Staking Pool (`100 – 100,000 BCT` staked; pro-rata accrual with automatic batched payout at `>= 0.25 BCT` to prevent dust)
- **Storage & Sync Engine:**
  - SQLite **WAL mode** with O($\Delta$) incremental delta state loading (`load_delta_state`) and O(1) amortized in-memory atomic-unit ledger indexing (immune to IEEE-754 float drift).
  - **Compact Block Relay (BIP-0152 style)** (~90% P2P bandwidth reduction) and **State Snapshot Sync** (1,000-block verification window).
  - **Anti-Stall Emergency Difficulty Drop** after `120s` (6× target block time) and **RBF Mempool Eviction** (`MAX_PENDING_TX = 5,000`).

---

## 💰 3. Tokenomics, Fees & Royalty Distribution

All protocol fees are governed by a single source of truth (`config.py`):

| Action | Protocol Fee | Revenue / Royalty Split |
| :--- | :---: | :--- |
| **Standard Transfer** | `1%` (`min 0.001 BCT`) | Miner / Validator / Observer consensus pool (`min tx: 0.01 BCT`, `max: 10,000,000 BCT`) |
| **Space Post (`space_post`)** | `0.10 BCT` | `80%` Treasury · `20%` Miner/Validator |
| **Space Like (`space_like`)** | `0.01 BCT` | `20%` Post Owner Royalty · `70%` Treasury · `10%` Miner/Validator |
| **Space Comment (`space_comment`)** | `0.02 BCT` | `20%` Post Owner Royalty · `70%` Treasury · `10%` Miner/Validator |
| **Space Follow (`space_follow`)** | `1.00 BCT` | `50%` Creator · `30%` Miner/Validator · `20%` Treasury |
| **Single Post Ownership Transfer** | `0.50 BCT` | `50%` Treasury · `50%` Miner/Validator *(max 3 transfers / 365 days per post)* |
| **Bulk Post Ownership Transfer (All)** | `1,000.00 BCT` | `50%` Treasury · `50%` Miner/Validator *(atomic; skips 3/yr-capped posts)* |
| **`.bct` BNS Registration** | `100 / 50 / 10 BCT` | `100% Burn` (3-char: `100 BCT`, 4-char: `50 BCT`, 5+ char: `10 BCT`) |
| **Protocol Room Creation** | `50 / 25 / 10 BCT` | Tiered anti-squatting pricing (3–4 / 5–8 / 9+ chars) |
| **Room Avatar Seal (One-Time)** | `2.00 BCT` | Consensus-immutable permanent room avatar |
| **Room Ownership Transfer** | `0.50 BCT` | `50%` Treasury · `50%` Miner/Validator |
| **Room Topic (`room_topic`)** | `0.25 BCT` | `30%` Room Owner · `50%` Treasury · `20%` Miner/Validator |
| **Room Reply (`room_reply`)** | `0.05 BCT` | `20%` Topic Author · `20%` Room Owner · `40%` Treasury · `20%` Miner |
| **Room Upvote (`room_upvote`)** | `0.01 BCT` | `20%` Topic Author · `70%` Treasury · `10%` Miner/Validator |

> **Burned-Wallet Royalty Redirection:** If a wallet is permanently burned (`wallet_burn`), all future Space and Protocol Room royalties directed to that address are automatically redirected at consensus level to the Protocol Treasury (`TREASURY`).

---

## 🥩 4. Non-Custodial Staking & Slashing Model

- **Observer Tier:** `100.00 – 100,000.00 BCT` cumulative cap per wallet (supports `>= 1.00 BCT` top-ups; partial unstake dust guard blocks leaving `< 100 BCT`).
- **Active Validator Tier:** `>= 1,000.00 BCT` locked in `VALIDATOR_STAKE_VAULT` + active authenticated node attestations.
- **Anti-Flash-Staking Lockup:** Mandatory **1-hour (`STAKE_LOCKUP_SECONDS = 3600`)** minimum lockup after deposits + per-wallet stake/unstake cooldowns.
- **Equivocation Slashing:** Double-signing conflicting blocks/attestations triggers a **100% stake slash** and permanent blacklisting.
- **Transparent Vault Accounting:** `/api/v1/staking/participants` exposes:
  $$\text{Vault Total} = \text{Active Staked} + \text{Slashed / Forfeited}$$
  reconciling 1:1 with the System page's `VALIDATOR_STAKE_VAULT` balance.

---

## 🌐 5. On-Chain SocialFi: Space, Protocol Rooms & Provenance

- **Dual-Mode UI (Pro Mode & Simple Mode):**
  - Full-featured desktop/power-user **Pro Mode** and mobile-first **Simple Mode** with Reels/Snap feed, unified **Your Account · Kontrol Merkezi**, and Zero-FOUC instant boot splash.
- **Full Space Post Ownership & Provenance (`Detaylar`):**
  - Transferring a post transfers both `author` and `royalty_owner` while permanently preserving immutable `original_author` and every transfer hop (`from → to`, block height, fee tier, TX hash) in the on-chain **Post Journey** timeline (`history` icon).
- **Protocol Rooms & Room Provenance (`Geçmiş`):**
  - Public Reddit-style on-chain communities with unique IDs (`RM-XXXXXXXX`), immutable avatars, nested replies, creator royalties, and full **Room Journey** provenance history (`original_creator`, avatar seal, verification, and every ownership transfer).
- **Soulbound Genesis Animal Avatars:**
  - 13 custom pixel-art companions (`ANM-001`–`ANM-013`) with on-chain color Variant IDs and a `+25%` bonding curve.

---

## 🤝 6. 2-Step Recipient-Consent Asset Transfers

To prevent unsolicited asset dumping (spamming unwanted rooms, `.bct` handles, or posts onto another user's profile), **all asset ownership transfers require mandatory 2-step ECDSA consent (`propose → accept / reject / cancel`)**:

1. **Sender Proposes:** Signs a 7-day durable proposal (persisted in SQLite). **Zero fee is charged** and ownership does not change yet.
2. **Recipient Inspects & Decides:** Via the **Profile Incoming Transfer Approvals** panel or **Your Account · Kontrol Merkezi** (in both Pro and Simple Mode), the recipient can inspect the asset/sender and either:
   - **Accept (ECDSA Sign):** Executes the on-chain transfer atomically and deducts the protocol fee.
   - **Reject:** Declines with `0 BCT` cost.
3. **Sender Cancel:** The sender may cancel any unaccepted proposal before acceptance.

---

## 🌉 7. Cross-Chain Bridge (Base L2 `wBCT`)

- **L1 → Base L2 (Bridge-In):** Native BCT is locked in `BCT_BRIDGE_VAULT`; relayers verify finality and mint 1:1 `wBCT` on Base Mainnet.
- **Base L2 → L1 (Bridge-Out):** Burning `wBCT` on Base (verified with minimum **12 EVM confirmations** + canonical `blockHash` check) unlocks equivalent native BCT on L1.
- **DEX Liquidity:** Integrated with **Uniswap v4** on Base Mainnet (`wBCT / ETH`, `wBCT / USDC`) with EIP-6963 & MetaMask SDK native mobile signing.

---

## 🔐 8. Security Architecture & Cryptographic Guarantees

- **100% Non-Custodial Client-Side Signing:** BIP-39 mnemonics, AES-256-GCM encrypted PIN Vault, and deterministic RFC 6979 SECP256k1 ECDSA signing in the browser. Private keys never leave the user's device.
- **On-Chain Signed Frontend Integrity & Strict CSP/SRI:** Every release of `index.html`, `sw.js`, and `simple-mode.js` is SHA-256 hashed, pinned with strict CSP script hashes + SRI integrity attributes (`unsafe-inline` removed from `script-src`), and ECDSA-signed on-chain by the Release Authority.
- **Defense-in-Depth API Hardening (`v2.19.0`):**
  - ECDSA-authenticated Web Push (`subscribe`, `unsubscribe`, and `test-push` with replay protection).
  - Global `/api/v1/` GET rate limiting (`300/min`), per-endpoint write & heavy-query limits, adaptive abuse-jail shield, Tor exit write filtering, SSRF peer endpoint validation, and strict `safe_int` / `safe_float` input sanitization.
  - Isolated Guest Shared Preview Mode: shared profile/post/block links stay strictly sandboxed without leaking into the full app without PWA/login.

---

## 🖥️ 9. Running a Node / Miner

```bash
git clone https://github.com/LodosLawson/locktrace-blockchain.git
cd locktrace-blockchain
pip install -r requirements.txt
python node_runner.py
```

- Supports **CPU & OpenCL/CUDA GPU mining**, automated P2P Compact Block sync, and Active Validator Quorum attestations (requires `>= 1,000 BCT` staked in `VALIDATOR_STAKE_VAULT`).
- See [README.md](https://github.com/LodosLawson/locktrace-blockchain/blob/master/README.md) for Linux, macOS, Windows, and systemd VPS guides.

---

## 🗺️ 10. Protocol Roadmap & Version History

- **v1.0 – v2.9 (Completed):** Mainnet Genesis, Tri-Tier 50/40/10 PoW + Validator Quorum + Observer Staking, SQLite WAL + O($\Delta$) Sync, Compact Blocks, State Snapshots, `.bct` BNS, and On-Chain Frontend Integrity Sealing.
- **v2.10 – v2.12 (Completed):** Base L2 `wBCT` Multi-Relayer Bridge, Uniswap v4 DEX integration, MetaMask SDK Direct Mobile Signing, Simple Mode PWA, and Concurrency/Deadlock Hardening.
- **v2.13 – v2.15 (Completed):** Protocol Rooms (`RM-...`), Immutable Room Avatars, Permanent Wallet Burn (`wallet_burn`), Burned-Wallet Royalty Redirection to Treasury, and Single/Bulk Space Post Royalty Transfers.
- **v2.16 (Completed):** 7-Point Staking & Locked Collateral Security Hardening (`reserved_obs_u`, 1-hour lockup, 100k cumulative cap, `< 100 BCT` dust guard) + Unified `Your Account · Kontrol Merkezi`.
- **v2.17 (Completed):** Mandatory 2-Step Recipient-Consent Asset Transfers (`propose → accept / reject / cancel`) + Profile Incoming Approvals UI.
- **v2.18 (Completed):** Full Space Post Ownership Transfer (`author` + `royalty_owner`) & On-Chain Post Provenance Journey (`Detaylar`).
- **v2.19 (Current Production Release):** ECDSA-authenticated `test-push`, global `/api/v1/` GET & heavy-route rate limits, `safe_int` crash guards, revision-keyed `/api/v1/stats` TTL cache, Zero-FOUC Boot Shield, Staking `Vault Total` & `Slashed` parity, Protocol Room Provenance Journey (`Geçmiş`), and strict Guest Shared Link isolation.
- **v3.0+ (Planned Research):** Optional zk-SNARK shielded transfers, E2EE direct messaging (ECDH over SECP256k1), and native cross-chain HTLC atomic swaps.

---

*For full mathematical proofs and protocol specifications, see the [Technical Whitepaper (v2.19.0)](https://github.com/LodosLawson/locktrace-blockchain/blob/master/docs/WHITEPAPER.md).*