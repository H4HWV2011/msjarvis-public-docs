# Program Rules – Parameter Tables

> **Revision — December 13, 2026:** Institutional review edition. Phase 0 development is proceeding. Later financial functions require applicable qualification, legal authority and operational clearance.

> **Disciplinary Context: Appalachian Economic Commons**
> This document instantiates Polymathmatic Geography principles P1, P9, P16, and related axioms for the Appalachian economic commons:
> - **P1 – Every where is entangled / Leakage and enclosure:** Sections 1–7 treat EMS→M$ rates, caps, fees, reserve bands, and governance thresholds as one integrated instrument that shapes how value circulates and where leakage or enclosure pressures arise.
> - **P9 – Transparency and traceability:** The tabular parameters for conversion, reserve bands, internal buying power, fees, and limits make the "knobs" of the system inspectable, so communities can see exactly how rules translate into numeric constraints.
> - **P16 – Power accountable to place:** Governance thresholds, band-based permissions, and benefits-sensitive limits tie parameter changes and risk controls to explicit conditions in the West Virginia pilot, ensuring that institutional power responds to local reserves, usage, and sensitivity to benefits.
> - **Anti-leakage and closed-loop spending:** Conversion caps, reserve-ratio bands, internal phase schedules, and promo-pool limits collectively aim to keep value recirculating in the closed loop rather than spilling out via over-minting or unbounded cash-outs.
> - **Bounty and corrective programs:** Promo-pool parameters and governance thresholds encode how targeted bonuses or "bounty-like" incentives can be safely activated or throttled in response to reserve bands and community decisions.

**Version:** 3.2
**Date:** December 13, 2026
**Status:** DAO Governance Document — Structural Rewrite (securities framing + money-services relocation + connectivity allocation)
**Scope:** West Virginia Statewide (Phase 1 baseline; Phase 2 and Phase 3 parameters included)
**Related documents:** Phase 1 Specification, Phase 2 Specification, Phase 3 Specification, Program Rules, DAO Governance Charter, KPI Specification v3.0, EMS Securities Treatment — Counsel Prep, Money-Services Entity Relocation Map

> **DRAFT – LIVE PARAMETERS SUBJECT TO CHANGE**
> This document presents the revised design parameters for the West Virginia pilot. It is incorporated by reference into `Program Rules.md` and each Phase Specification. In case of conflict, the applicable Phase Specification and Terms and Conditions control.

 > **Entity Status Notice:** June 2026 records describe KTS as an individual trade name. The December public portfolio identifies separate KTS corporate records. Current formation, assignment and executed license status require documentary confirmation; no entity formation or transfer of rights is presumed.

> **Server Location Notice:** The operational server cluster and Ms. Allis / ALLIS node for H4H and MountainShares Commons is located at **704 Main Street, Mount Hope, West Virginia 25880** (Fayette County Community Arts Center).

 > **Money-Services Notice:** MountainShares, through the intended DUNA or approved regulated entity, is the proposed money-services operator, not H4H. Licensing, registration, custody, bond, AML and processor approval must be verified before regulated use; no present license or live cash-out is asserted.

> **EMS Conversion — Governing Rule:** Community EMS maintains a stable baseline exchange value. Phase-based buying-power expansion rates are **inactive** unless and until the Treasury Reserve achieves the applicable solvency threshold (300% at Phase 2; 500% at Phase 3), all Treasury Reserve-funded transition and formation costs have been paid, and no reversion event has occurred. These rates are conditional, revocable, and not vested, and are realized only through participant-elected conversion; no resident holds a vested or guaranteed right to any buying-power rate. EMS confers no equity, ownership, membership interest, or profit-sharing interest in H4H, the DUNA, KTS, or any entity. **The securities-law treatment of EMS, M$, and the phase-based conversion mechanism is under review by securities counsel; this document makes no representation as to whether any of these is or is not a security or investment contract.** Any appreciating founder-side instrument exists exclusively on the KTS side under separate, counsel-reviewed documentation.

---

## Structural Framework

This document operates within the three-box entity structure governing MountainShares.

| Entity | Role | Parameter Relevance |
|---|---|---|
| Harmony for Hope, Inc. (H4H) | 501(c)(3) charitable anchor; program sponsor | Receives 30% of fee revenue (Bucket 1); maintains **its own** nonprofit compliance (Form 990, WV SOS annual report, registered agent, charitable registration). **Not the money transmitter.** |
| MountainShares Commons / DUNA | Community-owned mutual-credit ledger and governance layer **and proposed regulated money-services function** | EMS→M$ rates, per-user caps, reserve band table, promo pool, governance thresholds; **intended licensee for WV MTL + FinCEN MSB; receives the money-services Treasury Reserve draw (Stream M)** |
| Kidd's Technical Services (KTS) | To-be-formed for-profit LLC/PBC; founder-owned commercial engine | Ms. Allis / ALLIS deployment at 704 Main Street; founder-side rights documented separately; no equity path through EMS or H4H; holds no money-services license |

---

## Changelog

| Version | Date | Summary |
|---|---|---|
| 1.0 | March 16, 2026 | Initial release — Phase 1 parameter tables, reserve bands, fee structure, governance thresholds |
| 2.0 | June 17, 2026 | **STRUCTURAL REWRITE:** Added three-box structural framework; added Phase 2 and Phase 3 parameter tables; replaced hardcoded Phase 3 rate ($34.70 / $36.14) with FVSR defined term; corrected dual reserve metric framework; added reversion cascade language; added KTS entity status notice; corrected server location to 704 Main Street |
| 3.0 | June 17, 2026 | **STRUCTURAL REWRITE:** Removed all "non-appreciating in the securities-law sense" assertions (own-the-appreciation decision; securities treatment placed under counsel review with no self-certified legal conclusion); relocated money-services licensing from H4H to the **MountainShares DAO / DUNA** as licensee of record; reframed Section 8 compliance draws into Stream N (H4H nonprofit) and Stream M (DUNA money-services); softened the EMS Recognition Bonus income/asset claim to benefits-counsel review |
| 3.1 | June 18, 2026 | Dedicated fee-allocation **Buckets 4 and 5 to Community Connectivity** — free public internet nodes (Wi-Fi and LoRa community mesh): Bucket 4 (15%) node operations, Bucket 5 (10%) node buildout. Removed education, mutual aid, cultural preservation, and member-initiated local projects as fee-funded purposes (these continue as EMS-earning activities and may be funded from H4H operations or grants). A combined 25% of fee revenue is now committed to free public internet |
| 3.2 | June 19, 2026 | **Amendment E/G:** Replaced "Federal Volunteer Service Rate / IRS-published standard rate / IRS-determined figure" in §3 table, §3 footnote, §9 graduation table, and Appendix A FVSR definition with **Independent Sector / Do Good Institute Value of Volunteer Time, BLS-derived, not a federal or IRS rate**; deleted "H4H Canonical Facts Sheet" from Related documents line |

---

## 1. EMS → M$ Conversion Parameters (All Phases)

### 1.1 Global Base Rate by Phase

| Phase | Global Base Rate Floor | Global Base Rate Ceiling | Activation Condition |
|---|---|---|---|
| **Phase 1** | 0.10 M$ / EMS hour | 1.00 M$ / EMS hour | Default launch phase |
| **Phase 2** | 0.50 M$ / EMS hour | 2.00 M$ / EMS hour | Operational Reserve Ratio ≥ 3.0 for 30+ consecutive days |
| **Phase 3** | 1.00 M$ / EMS hour | 3.00 M$ / EMS hour | Operational Reserve Ratio ≥ 5.0 for 30+ consecutive days; Treasury Reserve Solvency Ratio ≥ 500% |

Ms. Allis recalculates the reserve ratio daily and applies the appropriate band at the next epoch. Legacy internal rate bands require reconciliation with the phase-gated conversion schedule before implementation; they do not authorize monetary conversion in Phase 0/1 or substitute Phase 2/3 valuation.

### 1.2 Per-User Convertible Caps (Spendable M$ per Month)

Issuance is separate: maximum 12 verified physical and 8 verified digital hours per person per day (20 EMS combined). Tier caps govern eligible spendable conversion, not lifetime recognition. Phase 0/1 EMS remains vaulted; listed legacy base-rate bands are not independent monetary conversion authority. Reconcile their relationship to $10/FVSR before deployment.

#### Phase 1 — Historical planning caps; no EMS conversion

The following figures are retained for traceability and do not authorize Phase 1 monetary conversion.

| Tier | Description | Monthly Cap (M$) | Weekly Guidance | Daily Guidance |
|---|---|---|---|---|
| **Tier 1** | General commons participants | 40 M$ | ≈ 10 hrs | ≈ 1–2 hrs |
| **Tier 2** | Verified EMS (caregiving, high-need roles; geo+UEI validated) | 80 M$ | ≈ 20 hrs | ≈ 4 hrs |

#### Phase 2

| Tier | Description | Monthly Cap (M$) | Weekly Guidance | Daily Guidance |
|---|---|---|---|---|
| **Tier 1** | General commons participants | 80 M$ | 20 hrs | 3–4 hrs |
| **Tier 2** | Verified EMS, caregiving, high-need community roles (geo+UEI validated) | 160 M$ | 40 hrs | 8 hrs |
| **Tier 3** | Regional Champion, governance leadership, data stewardship anchor (DAO-confirmed) | 240 M$ | 60 hrs | 12 hrs |

#### Phase 3

| Tier | Description | Monthly Cap (M$) | Weekly Guidance | Daily Guidance |
|---|---|---|---|---|
| **Tier 1** | General commons participants | 120 M$ | 30 hrs | 6 hrs |
| **Tier 2** | Verified EMS, caregiving, high-need community roles (geo+UEI validated) | 240 M$ | 60 hrs | 12 hrs |
| **Tier 3** | Regional Champion, governance leadership, data stewardship anchor (DAO-confirmed) | 360 M$ | 90 hrs | 18 hrs |

> Weekly and daily hour values are historical guidance derived from legacy base rates, not valid conversions at $10 or FVSR. Before monetary activation, approve a single cap specification covering monetary limits, hour equivalents, rounding, aggregation across channels, BSA restrictions and founder installments. Until approval, do not enable conversion on the basis of these tables alone. No cap changes the daily issuance ceiling or erases lifetime contribution history.

---

## 2. Reserve Ratio Bands and Automatic Adjustments

### 2.1 Reserve Metrics

**Prospective reserve test:** `E_p = r_p × (outstanding ordinary EMS + outstanding founder EMS) + outstanding PMS principal`; `F_2 = 3 × E_2` at $10/EMS; `F_3 = 5 × E_3` at the Phase 3 activation-date FVSR. Eligible liquid treasury excludes separately protected PMS backing, held bond security and loan principal; maintain 100% PMS principal backing separately. Treasury solvency is eligible treasury divided by the applicable dollar exposure, not a sum of hours and dollars. Operating liquidity and statutory permissible-investment tests remain separate; legal definitions and zero-exposure handling require approval.

**Operational Reserve Ratio** governs day-to-day continuity of service, per-user caps, and phase commerce feature unlocks:

```
Operational Reserve Ratio = eligible operating liquidity / outstanding spendable PMS (USD equivalent)
Separately reconcile customer principal and eligible treasury; no double-counted assets.
```

**Treasury Reserve Solvency Ratio** governs EMS buying-power expansion and is the primary conversion gate:

```
Treasury Reserve Solvency Ratio = eligible liquid Treasury Reserve / applicable prospective dollar exposure
```

Both metrics are specified for daily calculation by Ms. Allis, dashboard publication and Phase Management Controller enforcement, subject to implementation qualification. A zero denominator is reported as undefined/not applicable, not as proof of phase eligibility; approved zero-exposure handling and all other qualification gates are required before activation. Reconcile ordinary EMS, locked and released founder EMS, permanent recognition, spendable PMS principal, eligible treasury, operating liquidity and restricted funds separately at each measurement.

### 2.2 Phase 1 Band Table

| Band | Operational Reserve Ratio | Base Rate Range (M$/EMS hr) | Tier 2 Cap (M$/mo) | Promo State | Governance Permissions |
|---|---|---|---|---|---|
| **A** | ≥ 1.50 | 1.00 | up to 120 | Enabled | May propose limited increases |
| **B** | 1.00 – 1.49 | 0.50 – 0.80 | 80 – 100 | Reduced | May adjust upward if trend stable |
| **C** | 0.75 – 0.99 | 0.20 – 0.40 | 40 – 80 | Paused | May hold steady only |
| **D** | < 0.75 | 0.10 | 20 – 40 | Frozen | No increases; automatic tightening |

### 2.3 Phase 2 Band Table

| Operational Reserve Ratio | Treasury Reserve Solvency Ratio | Global Base Rate | Tier 1 Cap | Tier 2 Cap | Tier 3 Cap | Stage 3 Commerce | EMS Buying-Power Status | Action |
|---|---|---|---|---|---|---|---|---|
| ≥ 3.0 | ≥ 300% | 1.5–2.0 M$/hr (DAO vote) | 80 M$/mo | 160 M$/mo | 240 M$/mo | Fully unlocked | Conditionally active — 1 EMS = $10 | DAO may vote to increase rate toward 2.0 |
| 2.0 – 2.99 | ≥ 300% | 1.0–1.5 M$/hr | 80 M$/mo | 120 M$/mo | 180 M$/mo | Unlocked (monitored) | Conditionally active | DAO can vote to hold or increase if trend stable |
| 1.5 – 1.99 | ≥ 300% | 0.5–1.0 M$/hr | 80 M$/mo | 100 M$/mo | 140 M$/mo | Stage 2 only | Conditionally active | DAO can vote to hold steady; Stage 3 gated |
| < 1.5 | Any | Phase 1 thresholds reactivate | Phase 1 caps | Phase 1 caps | Tier 3 paused | Stage 2 only | Suspended | Auto-revert to Phase 1 safety rules |
| Any | < 300% | Phase 1 thresholds reactivate | Phase 1 caps | Phase 1 caps | Tier 3 paused | Stage 2 only | **Reverted to Phase 1** | Automatic reversion; no vote required |

### 2.4 Phase 3 Band Table

| Operational Reserve Ratio | Treasury Reserve Solvency Ratio | Global Base Rate | Dividend Clock | EMS Buying-Power Status | Compliance Draws | Action |
|---|---|---|---|---|---|---|
| ≥ 5.0 | ≥ 500% | 2.0–3.0 M$/hr (DAO vote) | Running | Conditionally active — 1 EMS = IS/DGI Volunteer Time Value | Available per Phase 3 §7A | DAO may vote to increase rate toward 3.0; surplus accumulates |
| 4.0 – 4.99 | ≥ 500% | 1.5–2.0 M$/hr | Paused | Conditionally active | Queued per deferral rules | No new distributions; DAO notified |
| 3.0 – 3.99 | ≥ 500% | Phase 2 rates reactivate | Paused + alert | Conditionally active (P2 rate) | Queued per deferral rules | Phase 2 thresholds govern; emergency review |
| < 3.0 | Any | Phase 1/2 recovery rules | Paused + emergency | Phase 2 or P1 reversion | Emergency session required | Full emergency protocol |
| Any | < 500% | Phase 2 rates reactivate | Paused | **Reverted to Phase 2** | Queued | Automatic reversion; no vote required |
| Any | < 300% | Phase 1 rates reactivate | Paused + emergency | **Reverted to Phase 1** | Emergency session required | Automatic reversion; full emergency protocol |

---

## 3. EMS Buying-Power Expansion Schedule (Phase-Gated)

> The schedules below are reserve-gated, deferred, conditional, and subject to automatic reversion. No resident holds a vested conversion right prior to threshold clearance, and EMS confers no equity or ownership interest. The securities-law treatment of EMS and the phase-based conversion schedule is under review by securities counsel; this document makes no representation as to whether it is or is not a security or investment contract.

| Phase | EMS Buying-Power Rate | Activation Gate | Reversion Trigger |
|---|---|---|---|
| **Phase 1** | 1 EMS = $1.00 USD equivalent (baseline) | Default | N/A |
| **Phase 2** | 1 EMS = $10.00 USD equivalent (10×) | Treasury Reserve Solvency Ratio ≥ 300% + all formation fees paid | Ratio drops below 300% → automatic reversion to Phase 1 rate |
| **Phase 3** | 1 EMS = **IS/DGI Volunteer Time Value** in effect on Phase 3 activation date | Treasury Reserve Solvency Ratio ≥ 500% + all prior-phase transition costs paid | Ratio drops below 500% → automatic reversion to Phase 2 rate; below 300% → automatic reversion to Phase 1 rate |

> **Volunteer Time Value Rate (FVSR):** The Independent Sector / Do Good Institute Value of Volunteer Time — a BLS-derived rate published annually by Independent Sector and the Do Good Institute. This is not a federal or IRS-published rate. The Phase 3 EMS buying-power rate is the rate in effect on the date the DAO formally activates Phase 3 — not the rate at document publication. The April 2026 preliminary national reference for 2025 is **$36.14**. If Phase 3 activates in a later year, the applicable rate is that year's published Independent Sector value. Ms. Allis surfaces the current rate on the dashboard each calendar year. The DAO does not vote on this rate — it is an externally published, BLS-derived figure.

**Reversion cascade (automatic, no DAO vote required):**
- If Treasury Reserve Solvency Ratio falls below 500%: Phase 3 buying-power expansion reverts to Phase 2 rate ($10) immediately
- If Treasury Reserve Solvency Ratio falls below 300%: all buying-power expansion reverts to Phase 1 baseline ($1) immediately
- No resident loses their principal EMS balance in any reversion scenario
- The system re-advances to the higher rate only after the applicable threshold is restored for two consecutive quarters
- Each reversion is logged to the durable audit trail with timestamp, triggering metric, and applicable restored parameters

---

## 4. Fees and Promo Pool

### 4.1 Standard Fees

| Fee Type | Rate | Applies To |
|---|---|---|
| PMS load | 2.55% (2.00% standard + 0.55% direct reserve) | Authorized paid loads |
| Online purchase | 2.55% (2.00% standard + 0.55% direct reserve) | Authorized online sales, Phase 0 limited tests and Phase 1+ |
| In-person POS | 1.85% standard | Phase 2+ only |
| Internal transfer | 0.25% standard | Eligible transfers, when separately enabled |
| ATM withdrawal | $1.25 flat, direct to reserve before costs | Phase 2+ only, where authorized |

### 4.2 Promo / Bonus Pool

| Parameter | Value / Range | Notes |
|---|---|---|
| Promo pool source | % of monthly processed volume | Allocated from fees / treasury |
| Promo pool target range | 2% – 5% of monthly volume | Phase 2 and Phase 3 upper bound raised to 5%; exact % set by DAO within safety limits |
| Monthly promo cap (M$) | Set by DAO per region | Hard cap to prevent overspend |
| Promo state per reserve band | Enabled / Reduced / Paused / Frozen | As per applicable phase band table (Sections 2.2, 2.3, 2.4) |

Bonuses pause automatically:
- Phase 1: when Operational Reserve Ratio < 0.75
- Phase 2: when Operational Reserve Ratio < 2.0
- Phase 3: when Operational Reserve Ratio < 4.0 or Treasury Reserve Solvency Ratio < 500%

### 4.3 Fee Revenue Allocation

#### 4.3.1 Allocation Table

| Account | Share of shared net receipts |
|---|---:|
| Harmony for Hope, Inc. | 30.00% |
| MSDUNA Treasury Reserve | 30.00% |
| Development | 14.75% |
| Developer | 0.25% |
| Community Programs | 10.00% |
| Community Projects | 15.00% |
| Total | 100.00% |

Shared net receipts are standard fees less applicable external funding, settlement and withdrawal costs, plus retained net non-fee earnings where authorized. Direct reserve receipts are tracked separately before costs; reconcile each external cost once. Customer backing, seller proceeds, direct reserve receipts, restricted gifts and loan principal are excluded. The 0.55% component of loads and online purchases and the $1.25 ATM receipt go directly to the reserve before costs; no second assessment on POS. Negative net fee routes must be funded, not treated as profit. Existing free-public-connectivity commitments remain public-good obligations; the proposed redistribution of their dedicated 25% allocation requires express approval, budget and restricted-fund reconciliation. Developer compensation requires related-party review and lawful terms.

#### 4.3.2 Treasury Reserve Funding Sources

Thirty percent of shared net receipts, direct load/online assessments, direct ATM receipts and approved investment net income. Separate capital and restricted receipts follow their own terms. No fee on protected principal itself is counted twice.

#### 4.3.3 Governance and Adjustability

These allocation percentages are Program Rules parameters and may be adjusted through the DAO governance process defined in the MountainShares DAO Governance Charter, subject to:

- A minimum Treasury Reserve allocation of 20% (floor, not subject to ordinary DAO vote)
- A minimum H4H Operations allocation of 20% (floor, required for nonprofit sustainability)
- Any changes requiring a super-majority (66%) DAO vote and Board of Directors ratification
- Changes disclosed to Users per Section 10.3 of the Terms and Conditions (minimum 30 days notice)

---

## 5. PMS Load and Cash-Out Limits

> Exact figures to be set in consultation with payment partners and compliance counsel. The KYC tier structure below is the governing framework; numeric values are placeholders pending regulatory guidance. Cash-out is operated under the DUNA's licensed money-services rails.

| Limit Type | Tier / KYC Level | Phase 1 Value | Phase 2 Value | Phase 3 Value |
|---|---|---|---|---|
| Min load per transaction | All | $10 USD | $10 USD | $10 USD |
| Max load per transaction | Basic / Advanced / High | $200 / $1,000 / $5,000 | $500 / $2,500 / $10,000 | $1,000 / $5,000 / $25,000 |
| Max total load per month | By KYC tier | To be defined | To be defined | To be defined |
| Max PMS cash-out per transaction | By KYC tier | To be defined | To be defined | To be defined |
| Max PMS cash-out per month | By KYC tier | To be defined | To be defined | To be defined |

**Benefits-Sensitive Accounts:** PMS cash-out is disabled by default regardless of general limits. Exceptions are documented case-by-case. Phase 3 adds a 60-day advance notice requirement and EMS Recognition Bonus election option before any distribution event.

---

## 6. Benefits-Sensitive Account Thresholds

BSA is voluntary and private; no safe-harbor benefit claim. Permanent recognition is separate from convertible EMS and creates no redemption right; no automatic award or surrender. All earning limits apply.

| Parameter | Phase 1 | Phase 2 | Phase 3 | Description |
|---|---|---|---|---|
| Balance warning threshold | 200 M$ | 400 M$ | 600 M$ | UI warns user to check impact on benefits |
| Hard soft-cap (throttle point) | 400 M$ | 800 M$ | 1,200 M$ | EMS earning slows or pauses above this level |
| PMS load allowed | No (default) | No (default) | No (default) | Exceptions documented case-by-case |
| EMS conversion timing | Disabled (vaulted) | Participant-controlled, subject to gates and BSA safeguards | Participant-controlled, subject to gates and BSA safeguards; 60-day advance notice before distribution events |
| Distribution form | N/A | N/A | Informed election only: approved PMS, USD or permanent nonfinancial badge; no automatic monetary election |

> County-level variations may apply where legal counsel determines the statewide threshold is insufficient for a specific county benefit program mix. County-level variations are published in this table and reviewed quarterly. Because the phase-based conversion rates increase realizable value, whether a vaulted-but-convertible balance is a countable resource or income for benefits purposes is under benefits-counsel review and should be confirmed before reliance.

---

## 7. Governance Thresholds

| Parameter | Phase 1 | Phase 2 | Phase 3 | Description |
|---|---|---|---|---|
| Governance eligibility | 10 EMS hours + 30 days | 10 EMS hours + 30 days | 10 EMS hours + 30 days | Existing delegated program voting eligibility, not a Phase 4 membership requirement; one eligible person, one vote. See [Phase 4 DUNA Transition Specification](MountainShares%20Phase%204%20-%20DUNA%20Transition%20Specification.md). |
| Quorum for key proposals | 30% of eligible UEIs | 35% of eligible UEIs | 40% of eligible UEIs | For rate/cap changes, phase transitions |
| Simple majority | 50%+1 | 50%+1 | 50%+1 | Standard DAO confirmation votes |
| Super-majority threshold | 66% | 66% | 66% | For structural or high-impact changes |
| Super-super-majority | N/A | N/A | 75% | Phase 3 only: surplus retention, phase initiation, distribution interval extension |
| County-scoped proposals | N/A | Active UEIs in that county only | Active UEIs in that county only | Only UEIs with verified presence in a county vote on single-county proposals |
| Tier 3 proposal submission | N/A | No co-sponsor required | No co-sponsor required | All other tiers require 2+ co-signers |
| Hard trigger overrides | Not permitted at any threshold | Not permitted at any threshold | Not permitted at any threshold | Hard triggers are automatic and non-overridable by any vote |

> All numeric values above are subject to revision via governance, within the bounds of the applicable Phase Specification and Terms and Conditions.

---

## 8. Compliance Draw Thresholds (Two Streams, All Phases)

> Compliance funding runs in two streams. **Stream N — H4H Nonprofit Compliance:** Form 990, WV SOS annual report, registered agent, charitable registration; funded from H4H's 30% operational allocation; exception draws only. **Stream M — DUNA Money-Services Licensing:** WV MTL, surety bond, FinCEN MSB, BSA/AML program; the **MountainShares DAO / DUNA is the intended licensee, subject to approval and the applicant**, funded from the Treasury Reserve to the DUNA. The draw-size governance thresholds below apply to both streams. The reserve floor against which draws are calculated changes by phase (3.0 at Phase 2; 5.0 at Phase 3). Full draw process and eligible expenditure categories are defined in Section 7A of each Phase Specification.

| Draw Amount | Comment Window | Approval Required | Reserve Floor Check |
|---|---|---|---|
| ≤ $10,000 | 72-hour community comment window | No vote required if no objection passes | Ms. Allis verifies floor is maintained after draw |
| $10,001 – $50,000 | 7-day community comment window | Simple majority DAO confirmation vote | Ms. Allis verifies floor is maintained after draw |
| > $50,000 | 14-day community comment window | 66% super-majority DAO vote | Ms. Allis verifies floor is maintained after draw |
| Any — floor breach | N/A — draw deferred automatically | Deferred to deferral queue | Ms. Allis queues draw; fires automatically when floor is maintainable |

> Annual Budget Pre-Approval: If the DUNA's Annual Money-Services Compliance Budget (Stream M) is DAO-approved, individual draws within approved categories and amounts may proceed through the 72-hour window regardless of size, provided Ms. Allis verification passes. H4H's Stream N nonprofit compliance is funded from its 30% operational allocation.

---

## 9. Phase Graduation Criteria (Summary)

Controlling phase references: Phase 1 §10.2 for Phase 2 entry; Phase 2 §11 for Phase 3 entry. Resolve the legacy 20% EMS opt-in criterion expressly; no forced conversion. Preserve all stricter operating, legal, county, security and voting requirements until approved.

> Full binding criteria are defined in each Phase Specification. This table is a navigation aid only.

| Criterion | Phase 1 → Phase 2 | Phase 2 → Phase 3 |
|---|---|---|
| Operational Reserve Ratio | ≥ 1.25 stable for 60+ consecutive days | ≥ 3.0 stable for 90+ consecutive days |
| Treasury Reserve Solvency Ratio | ≥ 300% for 2+ consecutive quarters | ≥ 500% for 2+ consecutive quarters |
| Prior-phase formation fees paid | Yes — required before Phase 2 EMS rate activates | Yes — required before Phase 3 IS/DGI Volunteer Time Value rate activates |
| Active UEIs | ≥ 2,000 (Phase 1 §10.2; legacy 500/3-county summary requires reconciliation) | ≥ 10,000 across ≥ 10 counties |
| Monthly processed volume | ≥ $200,000 | ≥ $2M USD statewide |
| Data stewardship layer | ≥ 500 place records at ≥ 60% recency | ≥ 5,000 place records at ≥ 65% recency |
| Stage 3 commerce | N/A | Active and operating without systemic incidents |
| DAO governance quorum | ≥ 30% on key votes | ≥ 40% on key votes |
| Regulatory standing | DUNA money-services registrations current; H4H nonprofit standing current | DUNA money-services registrations current; H4H nonprofit standing current; no deferred compliance draws unresolved |
| DAO advisory vote | Simple majority (advisory) | Simple majority (advisory; binding criteria above govern) |

---

## Appendix A: Definitions

- **Operational Reserve Ratio:** eligible operating liquidity ÷ outstanding spendable PMS (USD equivalent), as defined in §2.1; separately reconcile customer backing and treasury assets without double counting. Governs day-to-day continuity of service, per-user caps, and phase commerce feature unlock.
- **Treasury Reserve Solvency Ratio:** eligible liquid Treasury Reserve ÷ prospective dollar exposure (see Parameter Tables §2.1). Governs EMS buying-power expansion and is the primary conversion gate.
- **FVSR (Volunteer Time Value Rate):** The Independent Sector / Do Good Institute Value of Volunteer Time — a BLS-derived rate published annually by Independent Sector and the Do Good Institute. Not a federal or IRS rate. The Phase 3 EMS buying-power rate is the rate in effect on the date the DAO formally activates Phase 3 — not the rate at document publication. The current rate (2026) is $36.14. If Phase 3 activates in a later year, the applicable rate is that year's published Independent Sector value. Ms. Allis surfaces the current rate on the dashboard each calendar year. The DAO does not vote on this rate — it is an externally published, BLS-derived figure.
- **EMS Buying-Power Expansion:** The conditional, reserve-gated schedule by which 1 EMS hour carries increasing USD-equivalent buying power as the commons matures through phases. Conditional, revocable, and not vested; subject to automatic reversion cascade. Securities treatment under counsel review.
- **Reversion Cascade:** The automatic, no-vote-required process by which EMS buying-power expansion reverts to a prior phase's rate when the Treasury Reserve Solvency Ratio falls below the applicable phase threshold.
- **Community Connectivity Nodes:** MountainShares free public internet nodes (Wi-Fi and LoRa community mesh) deployed at trailheads, civic sites, libraries, and community anchors across West Virginia. The historical dedicated 25% connectivity allocation (Bucket 4 operations; Bucket 5 buildout) and existing restricted commitments require reconciliation with the proposed Community Programs and Community Projects allocations in §4.3. Keep designated public nodes open as a public good, never metered or paywalled. Do not redirect restricted funds or count the same receipts in both allocation schedules; document existing obligations and obtain express approval of a funded transition budget before changing their funding source.
- **Compliance Draw:** Governed, transparent, bounded draw for documented and verified compliance costs; Stream N (H4H nonprofit) or Stream M (DUNA money-services); governed by Section 7A of each Phase Specification.
- **Deferral Queue:** Ms. Allis-managed queue of approved but reserve-floor-constrained Compliance Draws that fire automatically when the treasury can accommodate them without breaching the applicable floor.
- **Benefits-Sensitive Account (BSA):** A voluntarily designated, private account with enhanced protections; receipt of means-tested benefits need not be established or disclosed to enroll. PMS cash-out disabled by default; conversion timing participant-controlled; Phase 3 adds advance notice and EMS Recognition Bonus election option.
- **EMS Recognition Bonus:** A voluntary permanent nonfinancial PNG/GIF badge and service-history entry, separate from outstanding convertible EMS, with no redemption right. Election in lieu of monetary benefits requires informed consent and lawful treatment; no automatic surrender or guaranteed benefit exclusion.
- **Hard Trigger:** A system rule enforced automatically by Ms. Allis and the Phase Management Controller that cannot be overridden by any DAO vote at any threshold. Hard triggers protect the structural integrity of the commons.
- **Stage 3 Full Commerce:** Amazon-style full-commerce feature set of The Commons platform, unlocked when Operational Reserve Ratio ≥ 3.0 for 30+ consecutive days. Locks automatically if ratio drops below 2.0 for 7 consecutive days.
- **WV Money Transmitter License (MTL) / FinCEN MSB Registration:** Distinct state licensing and federal registration requirements as applicable to the actual operator. The intended DUNA may assume the regulated role only after qualification; no present license is asserted.

---

*Program Rules – Parameter Tables — Version 3.2*
*Harmony for Hope, Inc. | MountainShares DAO / DUNA | 704 Main Street, Mount Hope, WV 25880*
*Draft — Subject to H4H board review, DAO governance, and legal counsel approval before reliance*

---

**End of Program Rules – Parameter Tables v3.2**
