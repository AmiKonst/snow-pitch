# Strategic Architecture & Technical Specification: Institutional Teams, WaaS & Compliant Privacy for Snow (`snowsign.io`)

**Document ID:** RFC-SNOW-INST-01  
**Target Scope:** Snow Core Engineering, Product & Leadership (`snowsign.io`)  
**Status:** Phased Institutional Expansion & Compliant Privacy Blueprint  
**Reference Benchmarks:** Vultisig (Open-Source Multi-Device MPC) & THORWallet / Fiat24 (Card & IBAN Off-Ramp Pattern)

---

## 1. Executive Summary: Building on What Snow Already Has Live

Snow (`snowsign.io` / `app.snowsign.io`) has already solved **pre-sign safety** for personal self-custody:
* Production **2-of-2 split-key MPC** (Silence Laboratories DKLs23 + EdDSA) between **Snow Signer** (Android) and Snow’s co-signer.
* **Pre-sign Policy Engine:** spending caps, address-book allow-lists, EVM transaction simulation, decoded phone signing, cooling delays, and an instant web freeze switch.
* **Built-in Multi-Chain DeFi OS (39 chains):** native swaps (`NEAR Intents, THORChain, KyberSwap, Velora, OpenOcean, LI.FI`), native bridges (`Circle CCTP, Chainlink CCIP, LayerZero`), lending/yield, a **policy-bound AI agent**, and **Hyperliquid perps** via a segregated trading key with vault-locked withdrawals.

**What is still missing for Snow’s *Teams & Institutional (Coming Soon)* roadmap—and for B2B / Fund adoption:**
1. **On-Chain Confidentiality:** Snow stops drainers and mistakes *before* signing, yet every transaction broadcast on-chain remains 100% public—exposing fund positions, trading desk rebalancing, employee salaries, and vendor pricing to competitors and MEV bots.
2. **Multi-Approver Team Governance (`m-of-n`) & Single-Co-Signer Removal:** Personal `2-of-2` relies on one phone and Snow’s single co-signer server. Institutional desks, DAOs, and WaaS partners require **`m-of-n` named approver quorums**, iOS Secure Enclave parity, ERP audit exports, and an eventual path to **decentralized co-signing**.

This blueprint outlines a **stage-gated 3-phase expansion** built strictly on top of Snow’s existing live stack:
1. **Phase 1 (Months 1–3, `$85k–$120k` Delta): Snow Teams, Desk Governance & WaaS SDK:** Extends Snow’s live `2-of-2` DKLs23 & Policy Engine into **`m-of-n` Team Quorums**, iOS Snow Signer parity, role-based permissions (*initiators, approvers, viewers*), Hyperliquid/AI desk governance, QuickBooks/Xero ERP exports, and a **WaaS SDK + ERC-4337 Paymaster**—monetizing Day 1 via SaaS + existing clean swap/routing margins (`25–40 bps`).
2. **Phase 2 (Months 4–9, `$325k–$480k`, Customer-Gated): Compliant L2 ZK-Privacy & ReadOnly `sk_view`:** Unlocked **only** after Stage-Gate #1 (`2–3` paying B2B/fund pilots or LOIs). Deploys an audited MIT L2 ZK-Shielded Pool (Base / Arbitrum) featuring a **0-of-N `ReadOnly Share (sk_view)`** for corporate auditors/ERPs, **`m-of-n` / `2-of-3` isolated BabyJubJub EdDSA quorum**, and **Hidden Gateway Registry (`G_root`)** + **Clean Association Set (`ASP_root`)** verification.
3. **Phase 3 (Months 10–13, `$115k–$165k`): Decentralized Co-Signer, Paymaster & Shuttle Network (Dual-Mode Economics):** Eliminates single-server co-signer reliance for institutional & WaaS clients. Supports **both** a **Tokenless Pure-USDC SLA model** (zero token required) and an **Optional Protocol Token layer** (revenue buybacks, fee-discount locks, and bonded operator slashing).

---

## 2. The Institutional Gap: Pre-Sign Safety ≠ On-Chain Privacy

### 2.1 Why Public Ledgers Block Snow’s *Teams & Institutional* Tier
While retail users primarily fear phishing and drained wallets (which Snow already prevents), institutional treasuries, DAOs, and trading funds face a second structural barrier:

| Vulnerability | Consequence on Public Ledgers (Safe, Fireblocks, Public EOA) | Business & Fund Impact |
| :--- | :--- | :--- |
| **Public Payroll & Vendor Rates** | Salaries and discounted supplier invoices are traceable per address. | Talent poaching, internal friction, loss of vendor pricing leverage. |
| **Desk & Fund Rebalancing** | Treasury-to-Hyperliquid funding links, L2 rotations, and OTC fills are traceable in real time. | Front-running by MEV bots, copy-trading of cold reserves, premature market panic. |
| **Single Co-Signer Dependency** | Pure `2-of-2` (Phone + Snow Server) puts liveness and censorship questions on one co-signer. | Enterprise risk committees require `m-of-n` device quorums and decentralized fallback. |

### 2.2 Target Verticals & Cold-Start Anonymity Sizing
Snow already holds an advantage over greenfield privacy protocols: **active personal users across 39 chains, built-in bridge/swap rails, and Hyperliquid flows** can seed resting L2 USDC liquidity and cover volume before Phase 2 ZK opens:
1. **Trading Desks, Funds & DAOs (Immediate Fit for Snow):** Segregate cold reserves, DeFi yield, and Hyperliquid perp desks into separate policy-governed accounts, adding shielded L2 settlement so competitors cannot link cold treasuries to trading addresses or track L2 rebalancing.
2. **Distributed Web3 Teams & Payroll Platforms:** Pay 20–200 remote contributors in USDC without leaking salaries on Arbiscan/Basescan, while exporting **`ReadOnly (sk_view)`** journals directly to QuickBooks/Xero/NetSuite.
3. **Neobank / Fintech WaaS & PSP Partners:** White-label Snow’s DKLs23 + Policy Engine + 39-chain routing via `@snow/waas-sdk` to eliminate the `80%+` seed-phrase onboarding drop-off.

#### Anonymity-Set Sizing & Payday Decorrelation
* **Organic Cover Traffic from Snow’s Base:** With `500–1,000+` daily verified retail transfers/swaps/card top-ups on Base/Arbitrum (subsidized at `~$5–$10/day` in L2 gas from B2B SaaS budgets), 2-hour batch windows reach **`k ≥ 40–80`** without cold-start isolation.
* **Two-Mode Payouts & Temporal Decorrelation:** Internal shielded-to-shielded payroll (`Note_Company -> Note_Employee`) leaks zero amounts; employees spend or swap natively inside Snow (or via partner card rails) instead of dumping 100% onto CEXs on the 1st/15th. Public EOA exits enforce **quantized denominations (`$100–$5,000`)** with randomized jitter across a `4,096`-root ring buffer.

---

## 3. Regulatory & Legal Shield: Immune to Both Tornado & Samourai Vectors

Adding ZK-privacy must not turn Snow into a money transmitter or expose the team to enforcement risk. The architecture neutralizes both precedent vectors by design:

```
┌─────────────────────────────────────────────────────────────┐
│          ACCREDITED REGIONAL GATEWAY / ASP (US / EU / UAE)  │
│  - Licensed VASP / CASP / FinCEN MSB / Reusable KYC Issuer  │
│  - Executes KYB / KYC & Sanctions Screening                 │
│  - Curates ASP_root (Proof of Innocence) & G_root (Epochs)  │
└──────────────────────────────┬──────────────────────────────┘
                               │
           [ Reusable Attestation (EAS / ZK-Pass / NFT) ]
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│             PERMITTED L2 ZK-SHIELDED POOL (MIT FORK)        │
│  - Immutable non-custodial smart contracts (Base / Arbitrum)│
│  - 0% Protocol Withdrawal Tax (Samourai-immune!)            │
│  - Flat per-slot bundler gas fee ($0.75–$2.00, any amount)  │
└──────────────────────────────┬──────────────────────────────┘
                               ▲
                [ MPC Co-Sign + Local ZK Proof ]
                               │
┌──────────────────────────────┴──────────────────────────────┐
│                 SNOW CLIENT & TEAM QUORUM                   │
│  - Non-custodial key shares (Snow never holds full key)     │
│  - Pre-sign Policy Engine + EVM Simulation + Cooling Delays │
│  - ReadOnly sk_view exported to Auditors / ERP only         │
└─────────────────────────────────────────────────────────────┘
```

1. **Anti-Tornado Defense (Clean Association Sets & Gateways):** Deposits require a verifiable on-chain attestation from accredited gateways or reusable KYC credentials (e.g., Coinbase Verifications EAS, Sumsub Reusable IDs, Fiat24 NFTs). Independent **Association Set Providers (ASPs)**—separate from Snow and separate from relayers—maintain `ASP_root`. Snow never touches PII or unilaterally curates sanctions lists.
2. **Anti-Samourai Defense (`0%` Private Withdrawal Toll):** DOJ targeted Samourai Wallet for extracting a percentage coordinator fee on private routing. **Snow charges `0%` on shielded deposits, internal private transfers, and private withdrawals.** Monetization remains strictly clean: **Teams/Institutional SaaS subscriptions, WaaS API licenses, and standard `25–40 bps` swap/bridge/FX routing**.
3. **Unhosted Software + Flat Bundlers:** Under FinCEN Guidance `FIN-2019-G001` and EU MiCA Recital 22, non-custodial software tools and amount-agnostic flat ERC-4337/Shuttle bundlers (`$0.75–$2.00` per batch slot, identical for `$500` or `$500,000`) carry zero MSB/CASP custody liability.

---

## 4. Deep Technical Architecture: Extending Snow’s DKLs23 & EdDSA Stack

### 4.1 Bridging Snow’s Current `2-of-2` to Team `m-of-n` + ZK Quorum
Snow already runs Silence Laboratories’ **DKLs23 (ECDSA)** and **EdDSA** libraries. In Phase 1, Snow’s non-ZK multi-chain signing extends from `2-of-2 (Phone + Snow)` to **`m-of-n` Team Quorums** (multiple named Android/iOS Snow Signers + Snow Policy Co-Signer).

When Phase 2 ZK unlocks on EVM L2s, **DKLS ephemeral nonces cannot derive static ZK keys**, and deriving a single `sk_spend` on one device would collapse multi-device security into `1-of-N`. Therefore, the ZK layer strictly separates **Viewing**, **Nullifier**, and **Quorum Spend** keys:

1. **Static `ReadOnly Share (sk_view)` — `0-of-N` Spend Power:**
   * Derived deterministically at vault creation via a separate `view_seed` or Threshold Diffie-Hellman (OPRF) without spending authority:
     $$PRK_{view} = \text{HKDF-Extract}(\text{Salt}=\text{"Snow-ZK-View-V1"}, \text{view\_seed\_or\_OPRF})$$
     $$sk_{view} = \text{HKDF-Expand}(PRK_{view}, \text{"VIEWING\_KEY"}, 32), \quad pk_{view} = sk_{view} \cdot G_{\text{BabyJubJub}}$$
   * Exporting `sk_view` to PwC, internal CFOs, or QuickBooks/Xero connectors grants 100% historical visibility with **zero** ability to spend funds or forge approvals.
2. **Hardware-Isolated BabyJubJub EdDSA Keys (`2-of-3` / Policy-Merkle ZK Quorum — Zero Monolithic `sk_spend`):**
   * While Phase 1 off-chain DKLs23/EdDSA supports arbitrary **`m-of-n`** team quorums, Phase 2 on-chain ZK notes bind to a compact `2-of-3` device set (or a threshold policy-Merkle root for larger desks) using hardware-isolated BabyJubJub EdDSA keypairs $(sk_{ed,i}, pk_{ed,i})$ inside Android KeyStore / iOS Secure Enclave. Device keys never leave hardware enclaves.
   * Nullifier secret `sk_nullifier` is derived separately and committed via $pk_{nullifier} = \text{Poseidon1}(sk_{nullifier})$ inside the note’s policy hash:
     $$\text{quorum\_hash} = \text{Poseidon4}(pk_{ed,1}, pk_{ed,2}, pk_{ed,3}, pk_{nullifier})$$
   * Spending requires independent EdDSA signatures $(\sigma_a, \sigma_b)$ verified **in-circuit** (`EdDSAPoseidonVerifier`), preventing both single-device compromise and nullifier-grinding double spends.

### 4.2 Dual-Recipient Encryption & Hidden Gateway Registry (`G_root`)
* Using BabyJubJub ECDH + Poseidon sponge AEAD (5–10x fewer constraints than ElGamal), every shielded note emits two equivalent ciphertexts:
  * **$C_{rec}$:** Encrypted for the recipient/auditor (`sk_view`).
  * **$C_{comp}$:** Encrypted for the epoch-rotated compliance gateway key `pk_gateway_epoch`.
* **Hidden `pk_gateway_epoch` (`G_root`):** `pk_gateway_epoch` is **never** a Public Input. The circuit proves membership of `(gateway_id, epoch, pk_gateway_epoch)` inside an on-chain Merkle root $G_{root}$ as a **Private Input**. Chain analytics cannot strip retail cover traffic (`C_comp` uses the same shape and `G_root`) from corporate flows.
* **Mobile Proving:** Native C++/Rust `rapidsnark` (or Noir/UltraHonk) paired with Snow Signer delivers `< 3s` mobile proving on Android and iOS.

---

## 5. Dual-Mode Economics (Tokenless Pure-USDC vs. Optional Token Layer)

Because Snow has not announced a token—and `snowsign.io` currently positions Personal as free forever with *Teams & Institutional* as the commercial tier—this architecture supports **both** economic models without changing the core product:

### 5.1 Core Revenue Engine (Identical in Both Models — Stage 1 onward)
| Revenue Stream | Pricing Structure | Target Segment |
| :--- | :--- | :--- |
| **1. Snow Teams & Institutional SaaS** | `$400 – $1,500 / mo` per organization/desk + seat & ERP (`sk_view`) audit add-ons | DAOs, funds, trading desks, distributed companies |
| **2. Turnkey WaaS & Policy API** | `$2,000 – $5,000 / mo` base license + `$0.10 – $0.20 / MAU` above free tier | Regional neobanks, fintechs, PSPs |
| **3. Clean Swap / Bridge / Desk Routing** | **`25 – 40 bps`** routing/FX spread across Snow’s existing multi-provider stack (BTC/SOL/EVM) | Treasuries, cross-border PSPs, Hyperliquid desks |

* **Unit Math:** On `$100M/mo` clean swap/rebalancing volume, `30 bps` yields `$300k/mo` (`3x` a risky `0.10%` ZK withdrawal cut) with zero *Samourai* exposure.

### 5.2 Stage 3 Decentralization: Tokenless vs. Tokenized Paths
Once transaction density reaches critical mass, Stage 3 opens **Co-Signer, ERC-4337 Paymaster & Shuttle Batcher** infrastructure to external operators:

| Dimension | **Path A: Tokenless (Pure USDC / SLA)** | **Path B: Optional Protocol Token Layer** |
| :--- | :--- | :--- |
| **Corporate / Partner UX** | 100% USD/USDC billing; zero token friction. | Pure USDC default; **optional** token lock (`50k–100k`) for swap/SaaS fee discounts. |
| **Surplus Value Flow** | Retained treasury margin + R&D / ecosystem growth. | `25%` of net SaaS + routing USDC surplus executes programmatic buybacks (`$240k → $2.95M/yr`). |
| **Stage 3 Node Operators** | Federated/whitelisted infra partners post **USDC SLA escrow** under Timeout Proof slashing; earn flat Paymaster spreads (`$0.03–$0.05/tx`), Co-signer SLA fees & flat batch slots (`$0.75–$2.00`). | Permissionless operators (`100–220` nodes at scale) post **token bonds** under deterministic **Timeout Proof slashing** (`7–14d` jail + burn) to earn the exact same flat USDC fees. |
| **Private Withdrawal Tax** | **`0%`** (Flat bundler slot fee only). | **`0%`** (Flat bundler slot fee only). |

### 5.3 Projected Trajectory (M6 → M15 → M24)
* **Month 6 (Stage 1 Live — Pre-ZK / Pre-Nodes):** `3` WaaS (`60k` MAU) + `15` Teams/Desks + `$20M/mo` clean swap volume → **`$80,000 / mo`** (`$20k` SaaS + `$60k` routing).
* **Month 15 (Base Case — ZK Live + Stage 3 Infra):** `12` WaaS (`300k` MAU) + `60` Teams/Desks + `$85M/mo` volume → **`$350,000 / mo`** (`$4.2M / yr`). External operator pool: `~$65k / mo` in flat USDC gas/SLA spreads.
* **Month 24 (Scale Case):** `30` WaaS (`1M` MAU) + `180` Teams/Desks + `$280M/mo` volume → **`$985,000 / mo`** (`$11.8M / yr`). External operator pool: `~$215k / mo`.

---

## 6. Stage-Gated 13-Month Roadmap & Lean Delta Budget

Because Snow already has `2-of-2` DKLs23, Policy Engine, 39 chains, AI agent, Hyperliquid trading key, and swap/bridge aggregators in production, **Phase 1 avoids rebuilding core infrastructure**:

| Phase | Timeline | Budget Scope | Core Deliverables (Delta on Snow’s Live Stack) |
| :--- | :--- | :--- | :--- |
| **Phase 1: Teams, iOS & WaaS** | Months 1–3 | **`$85k – $120k`** (Upfront) | `m-of-n` team quorums, **iOS Snow Signer** parity, roles & policy audit log, QuickBooks/Xero ERP export, `@snow/waas-sdk`, ERC-4337 USDC Paymaster & review. **Stage-Gate #1:** `2–3` paying pilots (`$40k+/mo`) or binding LOIs. |
| **Phase 2: Compliant ZK-Pool** | Months 4–9 | **`$325k – $480k`** (Gated; co-funded by Stage 1 + Grants) | `2-of-3` / policy-Merkle EdDSA + `pk_nullifier` + hidden `G_root` circuits, `4,096`-root MIT pool (Base/Arb), Veridise/Trail of Bits audit, `<3s` native `rapidsnark`/Noir & 2–3 accredited gateways/ASPs. |
| **Phase 3: Decentralized Co-Signers** | Months 10–13 | **`$115k – $165k`** | Timeout Proof slashing contract (USDC escrow or optional token bond), Go/Rust Co-signer/Paymaster/Shuttle daemons & operator SLA stress-testing. |
| **Total 3-Phase Stack** | **13 Months** | **`$525k – $765k`** | Only **`$85k–$120k`** at risk prior to Stage-Gate #1 validation. |

* **Post-Mainnet R&D Horizon (Out of Core Budget): Hardware Zero-Trust Identity**
  * Extend Snow Signer’s phone enclave beyond transactions into **Anti-Deepfake Voice/Video verification** (ephemeral nonce signing for Zoom/Slack) and **Threshold-Encrypted Enterprise Data Vaults**.

---

## 7. Reference Ecosystem Cases (Architectural Benchmarks)

Rather than reinventing external components, this blueprint incorporates lessons from two adjacent MPC/multi-chain architectures:

1. **Vultisig (Reference: Pure Open-Source Multi-Device `m-of-n` MPC):**
   * *What it validates:* Proves that Silence Laboratories’ DKLs23 scales across BTC, SOL, and EVM with multi-device `m-of-n` quorums (`2-of-3`, `3-of-4`) and zero banking-partner dependency.
   * *How Snow differentiates:* Snow adds a built-in web DeFi OS, pre-sign Policy Engine + EVM simulation, cooling delays, segregated Hyperliquid execution, and a policy-bound AI agent—then adopts the `m-of-n` quorum and WaaS packaging for its Teams/Institutional tier.
2. **THORWallet + Fiat24 / Unblock (Reference: Card & Swiss IBAN Off-Ramp Pattern):**
   * *What it validates:* Demonstrates how regulated Arbitrum KYC credentials (**Fiat24 Account NFTs**) and live Mastercard/Swiss IBAN off-ramps solve the **1st/15th payday CEX dump** leak while keeping issuing banks compliant via automated **`ReadOnly (sk_view)`** Source-of-Funds verification.
   * *How Snow can leverage this pattern:* If Snow integrates card/IBAN partners in the future, reusing existing on-chain KYC NFTs/EAS attestations provides instant, zero-PII retail cover traffic and compliant employee spend directly out of the shielded pool.
