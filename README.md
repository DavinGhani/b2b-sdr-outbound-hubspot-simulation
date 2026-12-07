# B2B SaaS SDR Outbound Simulation: Hybrid Prospecting & HubSpot CRM Pipeline

> **Portfolio Disclaimer:** This project is an end-to-end Sales Development Representative (SDR) workflow simulation built for portfolio demonstration purposes. All email addresses were sanitized into safe dummy domains (`*.simulasi@*.id`), and no live unsolicited emails or phone calls were sent to real individuals.

## 1. Project Overview & Scenario
* **Role Simulated:** Sales Development Representative (SDR)
* **Product:** **KerjaSync HR** — A cloud-based B2B SaaS HRIS platform designed for multi-branch and shift-based businesses (50–200 employees), specializing in GPS/selfie attendance tracking, automated shift scheduling, and one-click payroll calculation.
* **Objective:** Build a repeatable outbound prospecting engine from scratch by combining real-world B2B lead intelligence (**Apollo.io**) with programmatic data enrichment and synthetic data generation (**Python**), then execute multi-touch outreach tracking and funnel reporting inside **HubSpot CRM**.

---

## 2. Ideal Customer Profile (ICP) & Lead Tiering
To prioritize outreach effort based on account fit and operational complexity, prospects were segmented into two tiers:

| Attribute | Tier 1 — High Fit (15 Accounts) | Tier 2 — Medium Fit (25 Accounts) |
| :--- | :--- | :--- |
| **Data Source** | Apollo.io Free (Real Indonesian Companies) | Python `Faker('id_ID')` Synthetic Dataset |
| **Company Size** | 50 – 200 Employees | 50 – 200 Employees |
| **Target Industries** | Healthcare & Hospitals, Food & Beverages, Business Consulting | Retail, Food & Beverages, Logistics & Supply Chain, Hospitality |
| **Decision Makers** | Head of HR, HR Manager, HRGA Manager, People Operations | HR Manager, HRGA Manager, People Operations Specialist |
| **Primary Pain Point** | 24/7 nurse/staff shift rotations and manual overtime reconciliation across branches | Multi-store fingerprint syncing and high hourly worker turnover |

---

## 3. Hybrid Prospecting & Data Hygiene Workflow
1. **Tier 1 Lead Sourcing (Apollo.io):** Filtered Indonesian mid-market organizations by headcount (`51–200`) and HR leadership titles, exporting 15 target accounts.
2. **Data Cleaning & Enrichment (Python / Pandas):**
   * Standardized inconsistent job titles and industry labels, resolved missing name fields, and replaced live contact emails with safe dummy addresses to enforce strict simulation hygiene.
   * Engineered industry-specific `Pain Point Note` fields to enable personalized outbound messaging.
3. **Tier 2 Lead Generation (Python Faker):** Generated 25 localized Indonesian B2B records (`Faker('id_ID')`) matching the exact 9-column CRM schema, producing a clean 40-prospect master dataset (`data/hris_prospects_40.csv`).

![Contacts ICP Segmentation](assets/01-contacts-icp-segmentation.png)

---

## 4. Custom CRM Architecture & 3-Touch Outbound Cadence
Inside **HubSpot CRM**, the default sales environment was reconfigured to mirror an SDR qualification workflow:
* **Custom Properties:** Created `ICP Tier` (Dropdown) and `Pain Point Note` (Multi-line text) on Contact records, plus `Target Industry` on Company records.
* **Custom Deal Pipeline:** Configured 7 stages with weighted probabilities:
  `Target Identified (10%)` → `Outreach Started (20%)` → `Engaged / Replied (40%)` → `Discovery Call Booked (60%)` → `SQL - Handed Off to AE (80%)` → `Closed Won (100%)` / `Closed Lost (0%)`.
* **3-Step Email Cadence (HubSpot Templates + Tasks):**
  * **Touch 1 (Day 1 — Initial Hook):** Highlighted manual shift/overtime bottlenecks specific to the prospect's industry with a low-friction diagnostic question.
  * **Touch 2 (Day 3 — Value Follow-up):** Shared a concise benchmark case study (reducing monthly payroll reconciliation from 4 days to under 2 hours) offering a 1-page summary instead of pushing immediately for a meeting.
  * **Touch 3 (Day 7 — Polite Break-up):** Closed the loop respectfully while keeping the door open for future budget cycles.

---

## 5. Simulated Pipeline Execution & Conversion Metrics
Out of the 40 imported prospects, **20 prioritized accounts** (all 15 Tier 1 accounts + 5 high-potential Tier 2 accounts) were converted into active Deals, with detailed multi-channel activity logs (*Notes, Logged Emails, Discovery Calls, and Follow-up Tasks*) recorded across 10 key accounts.

| Pipeline Stage | Deal Count | Tier Breakdown | Estimated ACV (IDR) |
| :--- | :---: | :--- | :---: |
| **Target Identified** | 2 | 2 Tier 2 | IDR 36,000,000 |
| **Outreach Started** | 4 | 2 Tier 1, 2 Tier 2 | IDR 78,000,000 |
| **Engaged / Replied** | 4 | 3 Tier 1, 1 Tier 2 | IDR 94,000,000 |
| **Discovery Call Booked** | 3 | 3 Tier 1 | IDR 79,000,000 |
| **SQL - Handed Off to AE** | 4 | 4 Tier 1 | IDR 122,000,000 |
| **Closed Won** | 1 | 1 Tier 1 | IDR 36,000,000 |
| **Closed Lost** | 2 | 2 Tier 1 (`Using Competitor`, `No Budget`) | IDR 46,000,000 |
| **Total Active Funnel** | **20** | **15 Tier 1 + 5 Tier 2** | **IDR 483,000,000** |

### Visual Documentation
* **Kanban Sales Pipeline View:**
  ![Deals Kanban Pipeline](assets/02-deals-kanban-pipeline.png)
* **Account Activity Timeline & Task Execution:**
  ![Contact Activity Timeline](assets/03-contact-activity-timeline.png)
* **HubSpot Sales Reporting Dashboard:**
  ![Sales Reporting Dashboard](assets/04-sales-reporting-dashboard.png)

---

## 6. Key Takeaways
* **Technical Leverage in Sales:** Automating data cleaning and lead enrichment via Python eliminates CRM import errors and frees up SDR capacity for high-value discovery conversations.
* **Tiered Account Prioritization:** Concentrating multi-channel follow-ups on `Tier 1 - High Fit` healthcare and multi-branch F&B accounts drove 100% of the simulated SQL hand-offs.
* **Structured Disqualification:** Documenting clear `Closed Lost` reasons (*Using Competitor* with 9-month renewal reminders and *No Budget* for next-quarter nurturing) preserves long-term pipeline hygiene.
