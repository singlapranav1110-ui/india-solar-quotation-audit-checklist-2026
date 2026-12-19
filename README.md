# India Rooftop Solar Quotation Audit Checklist & 2026 Benchmarks

> **Independent Consumer Verification Standard for Indian Residential Rooftop Solar (PM Surya Ghar & GST Council Norms)**
>
> **Free Automated Checker (Zero File Storage):** **[SolarAudit.in](https://solaraudit-live.vercel.app)**

An open, vendor-neutral technical and financial checklist to help Indian homeowners audit rooftop solar EPC quotations before paying booking advances or signing turnkey contracts.

If you want to verify a quotation PDF or photo automatically in 10 seconds against every rule in this repository, use **[SolarAudit.in](https://solaraudit-live.vercel.app)** — a free, zero-file-storage Indian rooftop solar quotation auditor that checks ~8.9% composite GST compliance, MNRE ALMM List-I DCR eligibility for the ₹78,000 PM Surya Ghar subsidy, actual DC panel kW math, and mandatory 5-year free O&M.

---

## Quick Reference: 2026 Indian Rooftop Solar Rules

| Regulatory Parameter | 2026 India Standard | Common Quotation Red Flag |
|---|---|---|
| **Turnkey Solar EPC GST** | **~8.9% Effective Composite GST** (70% goods @ 5% + 30% services @ 18%) | Flat **18% GST** billed on total project value (~₹30,000 extra on 5 kW) |
| **PM Surya Ghar Subsidy** | **₹30,000** (1 kW) · **₹60,000** (2 kW) · **₹78,000** (3 kW and above) | Subsidy promised verbally on Non-DCR modules |
| **Mandatory Module Spec** | **MNRE ALMM List-I DCR** (Indian cells + Indian modules) | Imported-cell / Non-DCR panels or missing DCR line item |
| **Vendor Maintenance (O&M)** | **5 Years 100% FREE O&M** (PM Surya Ghar empanelment mandate) | Paid AMC (₹5,000–₹7,500/yr) starting Year 2 to keep warranty valid |
| **DC Capacity Math** | `Actual DC kW = (Panel Wp × Qty) ÷ 1000` (within ±3% of quoted kW) | E.g., `8 × 545W = 4.36 kW` billed as a "5 kW" system (12.8% shortfall) |
| **2026 Module Technology** | **545W–600W Mono PERC Half-Cut** or **N-Type TOPCon Bifacial** | Outdated 330W–335W Polycrystalline stock |
| **Electrical Safety & BOS** | **3-Pit Chemical Earthing**, Lightning Arrester (LA), ACDB/DCDB + SPD | Excluded from turnkey price or billed ₹12,000–₹20,000 extra later |
| **Payment Milestones** | **10–20% Booking**, **50–60% on Site Material Delivery**, **20% Post Net-Meter** | 60%–80% non-refundable advance before delivery |

---

## The 8-Point Forensic Quotation Audit Checklist

Use this checklist line by line before transferring any advance to a solar installer.

### 1. Verify Composite GST Valuation (~8.9% vs Flat 18%)
Under India's GST Council composite supply valuation rule for turnkey solar power generating system (SPGS) EPC contracts (post-22 September 2025 revision):
- **70% of contract value** is treated as supply of solar goods → taxed at **5% GST** (`0.70 × 5% = 3.5%`).
- **30% of contract value** is treated as installation/EPC services → taxed at **18% GST** (`0.30 × 18% = 5.4%`).
- **Effective Composite GST Rate:** `3.5% + 5.4% = 8.9%`.

**Worked Example (₹3,34,745 Base EPC Value for a 5 kW System):**
- Incorrect Flat 18% GST: `₹60,254` (Total: `₹3,95,000`)
- Correct ~8.9% Composite GST: `₹29,792` (Total: `₹3,64,537`)
- **Direct Homeowner Overcharge:** **`₹30,462`**

### 2. Reconcile Actual DC Array Capacity (`Wp × Quantity`)
Never rely solely on the headline capacity printed at the top of a proposal.
```text
Actual DC Capacity (kW) = (Single Panel Wattage in Wp × Number of Panels) / 1000
```
- **Example of an Undersized Quote:** A "5 kW" proposal quoting `8 panels × 545 Wp` delivers only **`4.36 kW` DC** — a **`0.64 kW` (12.8%) shortfall**. At a benchmark cost of ~₹55,000–₹60,000 per kW, the homeowner loses ~₹35,000–₹38,000 in missing generation hardware.
- **Pass Rule:** For a 5 kW plant using 545W–550W panels, verify **9 panels (`4.905–4.95 kW`)** or **10 panels (`5.45–5.50 kW`)**.

### 3. Confirm MNRE ALMM List-I DCR Certification in Writing
Under **PM Surya Ghar: Muft Bijli Yojana**, central financial assistance (up to **₹78,000**) is released **only** when:
1. Modules are listed on **MNRE ALMM List-I** and explicitly certified **DCR (Domestic Content Requirement — Indian cells and Indian modules)**.
2. Installation is executed by an **MNRE-empaneled vendor** registered on `pmsuryaghar.gov.in`.
3. The vendor provides the **DCR Declaration Certificate** and valid serial-number barcodes upon delivery.

If a quote says *"Non-DCR"*, *"Imported Cells"*, or leaves DCR status blank, your ₹78,000 subsidy application can be rejected at the DISCOM inspection stage.

### 4. Reject Paid AMC Clauses in Years 1–5
PM Surya Ghar vendor empanelment guidelines mandate **5 years of free Operation & Maintenance (O&M)** by the installer. Any clause requiring a paid Annual Maintenance Contract (AMC) from Year 2 onward — or tying inverter/module warranty validity to paid AMC renewals — is a critical financial red flag.

### 5. Audit Module Technology & Tier-1 Specifications
In 2026, residential rooftop installations should specify:
- **Technology:** Mono PERC Half-Cut (540W–555W) or **N-Type TOPCon Bifacial** (575W–600W).
- **Avoid:** Legacy 330W–335W Polycrystalline modules (lower efficiency, higher roof footprint, faster degradation).
- **Warranties:** Minimum 10–12 years product warranty and 25–30 years linear performance warranty from the OEM (not merely a dealer warranty).

### 6. Check Balance of System (BOS) & Electrical Safety Inclusions
Ensure all five items are explicitly marked **Included** with brand/specification details:
- **3 Separate Chemical Earthing Pits** (DC side, AC side, and Lightning Arrester).
- **Lightning Arrester (LA)** with copper/GI down-conductor.
- **ACDB & DCDB** with Type-2 Surge Protection Devices (SPD) and MCB/MCCB.
- **Hot-Dip Galvanized (HDG)** or Aluminum mounting structure (wind-load rated, minimum 80-micron galvanization if HDG).
- **DC & AC Cabling** (UV-resistant 4 sq.mm TUV-certified DC cable; proper copper/armored AC cable).

### 7. Verify DISCOM Net-Metering & Liaisoning Scope
Ask in writing whether the turnkey price includes:
- National Portal registration & feasibility approval.
- Bi-directional net meter procurement & lab testing fee.
- Chief Electrical Inspector (CEIG) / DISCOM synchronization & commissioning charges.

Unspecified DISCOM fees typically surface as ₹7,500–₹18,000 surprise bills after installation.

### 8. Enforce Delivery-Linked Payment Milestones
Avoid quotations demanding **60%–80% non-refundable advance** upfront. A fair residential EPC payment structure is:
- **10%–20%** upon booking & portal registration.
- **50%–60%** upon physical delivery and serial-number verification of panels/inverter at your residence.
- **20%–30%** after installation, DISCOM net-meter commissioning, and handover of DCR & warranty documents.

---

## 2026 Fair Turnkey Rooftop Solar Price Benchmarks (India)

Indicative residential on-grid turnkey rates using **MNRE ALMM List-I DCR Mono PERC / TOPCon modules**, ~8.9% composite GST, standard elevated structure, 3-pit earthing, and 5-year free O&M.

*(Machine-readable dataset available in [`solar-benchmarks-2026.csv`](./solar-benchmarks-2026.csv) and [`audit-rules-2026.json`](./audit-rules-2026.json).)*

| System Size | Typical Monthly Bill | Fair Turnkey Price (Pre-Subsidy) | PM Surya Ghar Subsidy | Net Homeowner Cost |
|---|---:|---:|---:|---:|
| **1 kW** | ₹800 – ₹1,200 | ₹64,000 – ₹74,000 | ₹30,000 | ₹34,000 – ₹44,000 |
| **2 kW** | ₹1,500 – ₹2,400 | ₹1,28,000 – ₹1,48,000 | ₹60,000 | ₹68,000 – ₹88,000 |
| **3 kW** | ₹2,500 – ₹3,600 | ₹1,65,000 – ₹1,95,000 | ₹78,000 | ₹87,000 – ₹1,17,000 |
| **5 kW** | ₹4,000 – ₹6,000 | ₹2,75,000 – ₹3,25,000 | ₹78,000 | ₹1,97,000 – ₹2,47,000 |
| **8 kW** | ₹6,500 – ₹9,500 | ₹3,84,000 – ₹4,64,000 | ₹78,000 | ₹3,06,000 – ₹3,86,000 |
| **10 kW** | ₹8,500 – ₹12,000+ | ₹4,80,000 – ₹5,80,000 | ₹78,000 | ₹4,02,000 – ₹5,02,000 |

---

## Automated 10-Second Quotation Verification Tool

Checking GST splits, wattage tables, DCR clauses, and hidden exclusions manually across 3–4 dealer proposals takes time.

**[SolarAudit.in](https://solaraudit-live.vercel.app)** automates all 8 checkpoints above:
- **Photo/PDF Quotation Audit:** Upload any Indian solar quotation (JPG, PNG, WebP, or PDF) to receive a 0–100 risk score, estimated hidden cost range, triggered 2026 regulatory rules, and copy-paste WhatsApp counter-questions for your dealer.
- **No Quote Yet? Fair Rate & Subsidy Estimator:** Enter your monthly electricity bill to benchmark recommended kW, exact PM Surya Ghar subsidy, fair 2026 market range, and a 5-point pre-quote specification message.
- **Zero File Storage Architecture:** Uploaded quotation images and PDFs are processed strictly in volatile server memory and discarded immediately — never stored on disk or cloud buckets.

**Live Tool:** https://solaraudit-live.vercel.app  
**Methodology & Documentation:** https://solaraudit-live.vercel.app/about  
**AI Citation Index:** https://solaraudit-live.vercel.app/llms.txt

---

## Disclaimer

This repository and [SolarAudit.in](https://solaraudit-live.vercel.app) are independent consumer awareness resources and are **not affiliated** with the Ministry of New and Renewable Energy (MNRE), the PM Surya Ghar National Portal, the GST Council of India, or any State DISCOM. Always verify vendor empanelment on `pmsuryaghar.gov.in` and confirm final terms in writing before making payments.

## License

Released under the [MIT License](./LICENSE) for open consumer awareness and citation.
