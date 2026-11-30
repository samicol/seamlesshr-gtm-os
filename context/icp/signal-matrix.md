# SeamlessHR — Signal Matrix

Built with the signal-matrix skill from `context/icp/icp.md`, `context/icp/personas.md`, and `context/docs/research/`. Method: `knowledge-base/playbooks/signal-matrix-framework.md` + `workflow-anatomy.md`. Date: 2026-11-30.

**Status: work-in-progress draft.** Validate segments, angles and signals with sales/leadership before building. Every claim traces to a research file; anything the research does not support is marked **INFERRED**.

**Market reality:** SeamlessHR sells in Nigeria, Kenya, Ghana, Uganda (company.md) — weak-digital-footprint markets. Per the framework, favour hiring/leadership/news/physical-world/regulatory signals; funding and backend technographics are unreliable here and are killed below with reasons.

---

## Segment definitions (Matrix 1 rows)

Observable, filterable target definitions. Where a company fits two, classify by the segment listed first. "Fit anchors" are real customers from the research (customers.md), used as proof of fit, not as prospects — live prospect lists require Clay research with the stated filters.

| # | Segment | Target definition (filterable) | Fit anchors (customers.md) | Priority |
|---|---|---|---|---|
| S1 | Regulated financial institutions — Nigeria | Banks, insurers, pension/asset managers, microfinance banks; HQ Nigeria; 200+ staff; multi-branch | Sterling, Wema, Investment One, Coronation, Access Pensions, LAPO MFB, International Energy Insurance | **High** — proven, heaviest-represented segment |
| S2 | Large frontline / shift-workforce employers | Manufacturing, retail chains, logistics, energy, facilities/security; 200+ hourly/daily-rate workers; multi-site | Beam Energy, Pinnacle Oil & Gas, Ampersand (energy) | **Med** — fits BWOP shift suite; newer, less proven (INFERRED fit) |
| S3 | Pan-African / multi-country enterprises | HQ in NG/KE/GH/UG, operating in 2+ African countries; any industry; 200+ staff | eTranzact ("two countries"), Special Olympics (dispersed) | **Med** — cross-border compliance angle |
| S4 | Mid-market office-based employers | Professional services, fintech/payments, healthcare, NGOs; 50–500 staff; single country | Grant Thornton, ISN Medical, Venture Garden Group, Pollicy | **Low/Med** — broad, smaller TAM per account |

---

## Matrix 1 — Segments × Personas (angle per cell)

Columns are the three personas from personas.md. Each cell = the message angle. Angles trace to pains in personas.md/research; **INFERRED** marks angles the research does not evidence (notably the finance/economic-buyer column, which personas.md flags as the least-evidenced).

| Segment | Champion — HR leader | Economic buyer — Finance leader | Influencer — IT / Ops leader |
|---|---|---|---|
| **S1 Fin-institutions NG** | "Your legacy HRIS 'isn't flexible enough' for a regulated multi-branch bank; manual data errors are hitting payroll and performance." (customers.md — Sterling) | "Tax Act 2025 reconfigured PAYE; miss a filing and it's ₦100k/month. Run compliant payroll and unlock payroll financing." (market.md; company.md) **partly INFERRED** (no finance-buyer voice) | "One secure source of truth across branches; ISO 27001 / GDPR, integrates with your SAP/Oracle/Sage ERP." (company.md) |
| **S2 Frontline/shift** | "Track clock-ins, overtime and leave for hundreds of hourly workers; reach them on WhatsApp, not noticeboards." (company.md — shift suite) **INFERRED fit** | "Pay hourly/daily-rate workers right every time; cut overpayment leakage and offer earned wage access." (company.md — EWA) **INFERRED** | "One worker record from onboarding to exit across sites; ID verification and attendance by geo-location." (company.md) **INFERRED fit** |
| **S3 Multi-country** | "Run HR and payroll across 2+ African countries from one system as you expand." (customers.md — eTranzact; company.md) | "One platform keeps every country's payroll compliant as you scale; consolidate vendors." (company.md) **INFERRED** | "Centralise HR data across countries; integrate with existing ERP; enterprise-grade security." (company.md) |
| **S4 Mid-market office** | "A 'one-stop shop for all HR processes' as you grow past spreadsheets." (customers.md — Pollicy quote) | "Quote-based plan sized to you; automate payroll accuracy and reporting." (company.md) **INFERRED** | "Robust, easy-to-use system for a young workforce; reliable support." (customers.md — Coronation) |

---

## Matrix 2 — Buying signals per segment

For each signal: the **mother intent** (workflow-anatomy.md catalog), **data source**, **tool to detect**, and a score on the four tests from workflow-anatomy.md ("Choosing a Mother Intent"): **Reason** (clear buying reason), **Volume**, **Data** (can you get it), **Story** (natural narrative). Scale: High / Med / Low. **U** = universal (build once, swap keywords across segments). **N** = niche-specific.

| Signal | Type | Mother intent | Applies to | Data source | Tool to detect | Reason | Volume | Data | Story |
|---|---|---|---|---|---|---|---|---|---|
| **Nigeria Tax Act 2025 PAYE reconfiguration** (timing/angle, applied across the Nigeria ICP list) | N | Regulatory change | S1, S3(NG), S4(NG) | Tax Act 2025 / FIRS / state IRS news (market.md) | Clay HTTP + news monitoring; applied as angle over a Nigeria firmographic list | High | High (all NG employers) | High (public, universal) | High |
| **Hiring HR / payroll / people-ops roles** | U | Hiring specific roles | S1–S4 | LinkedIn Jobs, Indeed, local job boards (signals.md) | Clay "Find Jobs" / Apify job scrapers | High | High | Med (NG/KE job boards usable) | High |
| **New HR / People leader (CHRO, CPO, Head of HR) < 90 days** | U | New leadership | S1–S4 | LinkedIn / Apollo (signals.md INFERRED) | Clay "Find People" + job-change tracking | High | Med | Med (LinkedIn works for NG/KE contacts) | High |
| **Branch / country expansion** (new site or new-market hiring) | U | Companies in hypergrowth / expansion | S1, S3 | Company news; job posts in a new city/country; LinkedIn locations (customers.md — Wema, eTranzact) | Clay HTTP / Apify / news | High | Med | Low–Med (harder to detect reliably — PARTIAL) | High |
| **Multi-location count** (physical-world: counting sites/branches) | N | Niche-specific (physical-world) | S2, S1 | Google Places / Maps location count (INFERRED — framework "alpha in weak-data markets") | Google Places API via Clay HTTP | Med | Med | Med | Med |
| **Headcount growth / hiring velocity** | U | Hypergrowth (headcount) | S1–S4 | Apollo / LinkedIn headcount delta (signals.md INFERRED) | Clay "Enrich Company" snapshots | Med | Med | Low (weak-data market — PARTIAL) | Med |
| **New funding / M&A** | U | Fundraising | S4 fintech only | Crunchbase (signals.md INFERRED) | Clay "Find Organization" | Med | Low | Low — **KILLED** for S1/S2/S3: banks/enterprises aren't VC-backed (framework guardrail) | Med |
| **Legacy HRIS technographic detection** | U | Companies using specific software | — | BuiltWith / Bloomberry | Clay technographic | Low | Low | Low — **KILLED** as standalone: HR/payroll is backend, not web-detectable (framework); compound-only | Low |

---

## Top signals to build first (3–5)

1. **Hiring HR / payroll / people-ops roles (U).** Highest volume, best data availability in these markets, and universal: one Clay build replicates across S1–S4 by swapping keywords (the compounding insight). Clear reason, natural story. *Build first.*
2. **Nigeria Tax Act 2025 PAYE timing (N).** The strongest and only time-boxed reason a Nigerian buyer moves now (₦100k/month penalties, live 1 Jan 2026). Applied as an angle over a Nigeria firmographic list rather than a discovery signal, so pair with S1/S3/S4 ICP filters. Build now — the window closes as the first 2026 filing cycles pass. (market.md)
3. **New HR / People leader < 90 days (U).** New leaders re-evaluate systems in their first quarter; universal, strong narrative, workable LinkedIn data. (signals.md)
4. **Branch / country expansion (U).** Directly matches the research's real buying trigger (Wema, eTranzact) and routes S1→S3. Detection is only partial, so build after 1–3. (customers.md)
5. **Multi-location count via Google Places (N, INFERRED).** Physical-world "alpha" signal for the frontline/shift segment (S2) where digital data is thin. Experimental; validate detectability before committing. (framework)

**Why these:** three are universal (build once, run many) and rank High/Med on all four tests with data you can actually get in NG/KE; the Tax Act signal is time-sensitive and uniquely strong on buying reason. Funding and technographics are killed/deprioritised because the data does not exist reliably for these buyers in these markets.

---

## Matrix 3 — Workflow tracker (pre-filled, Planned)

| W # | Status | Workflow name | Mother intent |
|---|---|---|---|
| W1 | Planned | Hiring HR/payroll roles | Hiring specific roles |
| W2 | Planned | Tax Act 2025 PAYE compliance (NG) | Regulatory change |
| W3 | Planned | New HR/People leader < 90 days | New leadership |
| W4 | Planned | Branch / country expansion | Hypergrowth / expansion |
| W5 | Planned | Multi-location frontline (Google Places) | Niche-specific (physical-world) |

---

## Open questions / to validate
- Finance/economic-buyer angles (S1–S4 middle column) are largely INFERRED — no finance-buyer voice in the research (personas.md). Validate in discovery calls.
- S2 (frontline/shift) fit is INFERRED from the BWOP product, not from case studies; confirm real wins before prioritising.
- Segment overlap (a multi-country bank fits S1 and S3): the classify-by-first-match rule is a placeholder; confirm with sales.
- Volume estimates are directional, not measured — confirm in Clay before committing build time.
- Kenya/Ghana/Uganda regulatory timing signals (equivalents of the NG Tax Act) are not yet researched (market.md gap).
