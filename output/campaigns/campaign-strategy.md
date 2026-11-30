# SeamlessHR — Outbound Campaign Strategy

Generated with the campaign-strategy skill from `CLAUDE.md`, `context/` (icp, personas, signal-matrix, positioning, messaging, case-studies, research) and `workflow-anatomy.md`. No em dashes. Date: 2026-11-30.

**Core value proposition:** All-in-one HR and payroll built for Africa, with local compliance, payroll financing (NG/KE) and enterprise-grade security. (positioning.md)
**Differentiators:** Africa-built compliance across NG/KE/GH/UG; payroll financing + earned wage access; WhatsApp frontline self-service; ERP integrations; ISO 27001 / GDPR. (positioning.md)

> **Volume note:** monthly volumes are rough INFERRED estimates to confirm in Clay, not measured figures (CLAUDE.md: never invent numbers). Difficulty reflects weak-digital-footprint markets (NG/KE/GH/UG).

---

## Customer discovery analysis (from case-studies.md)
- **Most common industries:** banking and financial services (Sterling, Wema, Investment One, Coronation, Access Pensions, LAPO MFB), then insurance, energy, real estate, fintech, non-profit.
- **Sizes:** enterprise and mid-market (Sterling ~5,000 staff; Wema 149+ branches).
- **Roles that bought:** HR leaders (champion), IT/Operations (influencer); finance implied by compliance/financing, not evidenced.
- **Best lookalike seeds:** Sterling Bank, Wema Bank, Investment One (NG financial institutions 200+).
- **ICP challenge:** case studies also span energy, retail (Furniture Palace), agri-finance (Juhudi Kilimo) and tech (Venture Garden) — the product sells beyond banks to any 200+ employer with manual/legacy HR.

---

## Ranked campaign ideas
Ranked by **signal strength × ease of getting the data** (Tier 1 first). Mother intents from the catalog.

| # | Campaign | Mother intent | Tier | Segment + persona | Signal + data source | Angle | Vol/mo (est.) | Difficulty |
|---|---|---|---|---|---|---|---|---|
| 1 | Hiring HR/payroll roles | Hiring specific roles | T1 (abundant data, high vol, fast) | S1–S4; HR leader | Open HR/payroll role ≤30d; LinkedIn Jobs/Indeed via Apify→Clay | You're building your HR team; who owns the system they'll work in? | High (100s across S1–S4) | Low–Med |
| 2 | Tax Act 2025 PAYE compliance | Regulatory changes | T1 (public data, strongest reason, time-boxed) | S1/S3/S4 Nigeria; Finance leader | NG employer list + Tax Act timing; FIRS/news via Clay HTTP + Apollo list | Reconfigure PAYE for the six bands; avoid ₦100k/mo filing penalties | High (bounded NG list) | Low to run |
| 3 | Lookalike: NG banks & insurers | Lookalike of customers | T1 (clean firmographics, proven fit) | S1; HR/Finance | Companies like Sterling/Wema (NG fin-institutions 200+); Clay/Apollo lookalike | Banks like you run HR and payroll on SeamlessHR | Med | Low–Med |
| 4 | Creative use cases (REQUIRED: Creative Ideas) | Niche-specific play | T1 (no signal, instant build) | All ICP (lead S1); HR leader | None; AI reads their website via crawl4ai | "I had an idea for {{company}}" + 3 specific HR/payroll wins | High (whole ICP) | Low |
| 5 | New HR/People leader <90d (REQUIRED: New Hire) | New leadership (past 90d) | T1 (reliable start dates, steady) | S1–S4; the new HR leader | HR exec started <90d; Apollo/LinkedIn job-change via Clay | New-leader quick win: fix manual HR in your first quarter | Med (tens) | Med |
| 6 | Branch / country expansion | Hypergrowth (expansion) | T2 (partial detection) | S1/S3; HR leader | New branch/market; news + new-location job posts via Clay HTTP/Apify | Your HR tools strain as you expand across locations (Wema story) | Med | Med |
| 7 | Multi-country African employers | Have team offshore | T2 (mid data) | S3; HR/IT | Operations in 2+ of NG/KE/GH/UG; office-location enrichment | One system across African jurisdictions (eTranzact story) | Low–Med | Med |
| 8 | Frontline hiring at scale | Hypergrowth (hiring velocity) | T2 (job data ok) | S2; Ops/HR | Multiple open hourly/field roles; job boards via Apify | Scaling a shift workforce: manage attendance and payroll for hourly teams | Med | Med |
| 9 | Creative (non-ICP): HR consultants, payroll bureaus, channel partners (REQUIRED: Creative non-ICP) | Niche-specific play (partner/channel) | T2 (adjacent, uncontested) | Adjacent; firm principal/partner | HR/payroll consultancies & accounting firms serving SMEs; Apollo industry + site scrape | Offer SeamlessHR to your clients; join Channel Partners | Med | Med |
| 10 | ERP users (integration angle) | Companies using specific software | T2 (detection caveat) | S1/S3; IT/Ops | Runs SAP/Oracle/Sage/Microsoft (from job specs/site, not BuiltWith) | Integrate HR with your ERP; one secure source of truth | Med | Med |
| 11 | Earned wage access for frontline | Niche-specific play | T2 | S2 retail/manufacturing; HR/Finance | Large hourly workforce in high-turnover sector; firmographic + sector | Retain frontline staff with earned wage access (NG/KE) | Med | Med |
| 12 | Champion / user migration | Champion/user migration | T2 (needs CRM) | Any; the person | Contact who used a SeamlessHR customer, now at a new company; CRM export + LinkedIn via Clay | You ran SeamlessHR at {{prev_company}}; here it is at your new one | Low | Med |
| 13 | Frontline via Google Places (STRETCH) | Niche-specific play (physical-world) | T3 (experimental, INFERRED) | S2; HR/Ops | Site/branch count via Google Places API through Clay HTTP | Hundreds of hourly workers across sites: track clock-ins, pay right, reach on WhatsApp | Med | Med–High |
| 14 | Headcount hypergrowth | Hypergrowth (headcount) | T3 (weak in-market data) | S1/S4; HR | 20%+ headcount growth; Apollo headcount delta via Clay | Scaling fast: your HR will strain without one system | Med | Med–High |
| 15 | Legacy HRIS displacement | Companies using specific software | T3 (keyword only) | S1/S4; HR/IT | Legacy HRIS named in job specs/site; keyword scrape via crawl4ai/Clay | Outgrowing a rigid legacy HRIS (Sterling story) | Low | Med |
| 16 | Funded fintechs | Companies fundraising | T3 (narrow; killed for banks) | S4 fintech only; HR/Finance | Recent round; Crunchbase via Clay | New capital, growing team: set up HR and payroll right | Low | Low (fintech only) |

**Tier 1 (build first):** #1 Hiring HR roles, #2 Tax Act compliance, #3 Lookalike banks, #4 Creative use cases, #5 New HR leader.

---

## No-AI campaign
**"Best HR software for banks in Nigeria."**
- **Why it works without AI:** the segment is tight enough (NG banks/insurers, 200+) that the value prop lands with no personalization; SeamlessHR already publishes a "Best HR Software for Banks in Nigeria" angle (research). Mother intent: Lookalike of customers. Persona: HR leader.
- **Core message:** one short, static email: banks like Sterling and Wema run HR and payroll on SeamlessHR; compliant, integrated, secure. CTA: quick demo. (Only facts authorized in facts.md may name customers in live copy.)

## Front-end offer suggestions
1. **Tax Act 2025 PAYE readiness check** — a short compliance self-assessment for NG employers; delivers value before the pitch and rides the #2 signal. (market.md)
2. **Payroll accuracy / time audit** — benchmark their payroll time against the AfyaCare "50% less time" result. (customers.md)
3. **HR system health check** — a quick scorecard on manual-process exposure (data errors, multi-branch gaps) mirroring the Sterling/Wema pains. (customers.md)

---

## Required types check
- Creative Ideas: #4. New Hire: #5. Lookalike: #3. Creative (non-ICP): #9. All present, plus stretch ideas (#12, #13) and a no-AI campaign.

## Next step
Build one, not all: run `/build-workflow-spec` on a Tier 1 idea (the hiring-HR spec is already in progress). Then `/campaign-copy`. Pause if sending inboxes are not warmed or the list/data is not yet accessible.
