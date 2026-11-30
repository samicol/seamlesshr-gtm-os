# SeamlessHR — Outbound GTM System (end to end)

The full signal-led outbound machine, built on `context/icp/` (icp.md, personas.md, signal-matrix.md) and the documented stack in CLAUDE.md: **Clay** (data/enrichment/orchestration), **HubSpot** (CRM), **n8n** (automation glue), **Notion** (docs). Sending tools from the skills: **Instantly / PlusVibe** (email). Anything outside the documented stack is marked **INFERRED**.

Principle (workflow-anatomy.md): **signal first, then ICP filter.** We do not build an ICP list and hunt for signals; the signal is the trigger. Date: 2026-11-30. Draft to validate.

Flow: `Context OS → Signal → Find companies → Enrich → ICP fit check → Route by segment → Find people → Find + verify email → Sequence (email + LinkedIn) → Reply handling → CRM → Weekly feedback loop → Context OS`

**Miro board (flow chart):** [SeamlessHR GTM System](https://miro.com/app/board/uXjVEIBFvf8=/)

---

## Step 1 — The Context OS (the brain)

**What happens:** The repo is the single source of truth every downstream step reads from. Signals, segments, personas, angles and proof points all come from here, so copy and targeting never drift from what's approved.
**Tool:** This git repo (+ Notion mirror for non-technical readers).
**Inputs it serves:** `context/icp/icp.md` (fit + not-a-fit), `personas.md` (3 personas, pains, objections), `signal-matrix.md` (segments S1–S4, Matrix 1 angles, Matrix 2 signals W1–W5), `context/docs/research/` (sourced proof points).

| Decision | Answers → leads to |
|---|---|
| Is the segment/angle approved in `context/icp`? | **Yes →** proceed to build the workflow. **No →** stop; add it via the signal-matrix / icp skills first. |
| Is there a sourced proof point for the claim? | **Yes (research/*) →** usable in copy. **No →** leave it out (CLAUDE.md rule: cite every company fact, never invent numbers). |

---

## Step 2 — Buying signals (the trigger)

**What happens:** An always-on watcher fires when a company shows a Matrix 2 signal. Each run starts from one mother intent, not from a static list.
**Tool:** n8n schedulers triggering Clay tables; Clay as the signal store.
**Signals (from signal-matrix.md), by velocity → run frequency:**

| Signal (W#) | Mother intent | Source / tool | Run |
|---|---|---|---|
| W1 Hiring HR/payroll roles | Hiring specific roles | LinkedIn Jobs / Indeed via Apify → Clay | Weekly |
| W2 Tax Act 2025 PAYE (NG) | Regulatory change | FIRS/state-IRS + news via Clay HTTP | Now, time-boxed (applied as angle over NG list) |
| W3 New HR/People leader <90d | New leadership | Apollo/LinkedIn job-change → Clay | Monthly |
| W4 Branch/country expansion | Hypergrowth/expansion | News + new-location job posts via Clay HTTP/Apify | Bi-weekly |
| W5 Multi-location count | Niche physical-world | Google Places API via Clay HTTP (INFERRED) | Quarterly |

| Decision | Answers → leads to |
|---|---|
| Did a signal fire this run? | **Yes →** create/append a company row in Clay. **No →** idle until next run. |
| Is it W2 (Tax Act, non-discriminating)? | **Yes →** it's a timing angle, not a discovery signal → apply over an existing NG firmographic list (Step 3b). **No →** use as a discovery signal (Step 3a). |

---

## Step 3 — Finding companies (from signal to accounts)

**What happens:** Turn the fired signal into a list of real companies.
**Tool:** Clay (Find Jobs / Find Organization / HTTP), Apify scrapers for job boards and news.

- **3a Discovery signals (W1, W3, W4, W5):** the signal search returns the companies directly (e.g. all companies posting an HR-manager role this week).
- **3b Overlay signal (W2):** start from a Nigeria firmographic account list (banks/insurers/pensions, 200+ staff) and overlay the Tax Act angle.

| Decision | Answers → leads to |
|---|---|
| Is the company already in HubSpot/Clay? | **Yes, open deal →** suppress, hand to owner (no cold touch). **Yes, dormant/closed-lost →** reactivation branch. **No →** new account, continue to enrich. |
| Does the company name resolve to a real domain? | **Yes →** enrich. **No →** drop (never fabricate; framework quality rule). |

---

## Step 4 — Enrichment (fill the company picture)

**What happens:** Hydrate each company with the firmographics and secondary signals needed for the fit check and for narrative routing (workflow-anatomy Layer 3: stack 2–4 secondary signals, no more).
**Tool:** Clay "Enrich Company" (Apollo/Clearbit providers); Clay HTTP for registries/news; crawl4ai (local) for scraping the company site cheaply.

Pulled: HQ country, employee count, industry, branch/location count, countries of operation, ERP/HRIS hints (from site/job specs, not BuiltWith — see Pillars), recent leadership, recent news.

| Decision | Answers → leads to |
|---|---|
| Did core firmographics resolve (country, size, industry)? | **Yes →** ICP fit check. **No →** send to a cheap re-enrichment waterfall once; still empty **→** park as "insufficient data", don't spend further. |
| Over-stacking? (>4 secondary signals) | **Yes →** trim to the 2–4 that route the narrative. **No →** proceed. |

---

## Step 5 — ICP fit check (qualify / disqualify)

**What happens:** Score the enriched company against `icp.md` five layers and the explicit not-a-fit list. This is the gate that protects deliverability and sales time.
**Tool:** Clay formula/lookup columns + one Clay "Use AI" column for the judgment call (built with the prompt-builder skill).

**Hard disqualifiers (icp.md "Who is NOT a fit") → Reject:**
- < ~20 employees · outside NG/KE/GH/UG · core ask is payroll financing outside NG/KE · pure self-serve/no-demo buyer.

| Decision | Answers → leads to |
|---|---|
| In an operating market (NG/KE/GH/UG)? | **Yes →** continue. **No →** Reject (no local compliance/financing value). |
| Size ≥ segment floor (200+ for S1–S3, 50+ for S4)? | **Yes →** continue. **No →** Reject or nurture-later. |
| Which segment does it match? | **One of S1–S4 →** route (Step 6). **None but still ICP →** S4 default. **Hard disqualifier →** Reject, log reason. |
| Multi-match (e.g. multi-country bank)? | **→** classify by first match (S1 before S3), per signal-matrix rule; flag for sales review. |

---

## Step 6 — Routing by segment (pick the angle)

**What happens:** The segment + the fired signal choose the Matrix 1 angle and which persona leads. One signal, different story per segment (framework: universal signal, non-universal angle).
**Tool:** Clay conditional/router columns → separate table views per segment.

| Segment | Lead persona | Angle (signal-matrix Matrix 1) | Lead product |
|---|---|---|---|
| S1 Fin-institutions NG | HR leader (champion); Finance on W2 | "Legacy HRIS not flexible enough; manual errors hit payroll/performance" / W2: "PAYE penalties ₦100k/mo" | HRMS + Payroll + Payroll Financing |
| S2 Frontline/shift | HR/Ops | "Track clock-ins, overtime, leave for hourly workers; reach them on WhatsApp" (INFERRED fit) | BWOP shift suite + EWA |
| S3 Multi-country | HR leader | "Run HR + payroll across 2+ African countries from one system" | Office suite (compliance) |
| S4 Mid-market office | HR leader | "One-stop shop for all HR as you grow past spreadsheets" | Core HRMS |

| Decision | Answers → leads to |
|---|---|
| Which signal fired? | **W2 →** Finance-led compliance angle. **W1/W3 →** HR-led efficiency/new-leader angle. **W4 →** expansion angle (route S1→S3 if now multi-country). **W5 →** frontline angle (S2). |
| Is the lead-persona angle INFERRED (finance column / S2)? | **Yes →** flag campaign as experimental, watch reply quality closely. **No →** standard launch. |

---

## Step 7 — Finding people (the right humans)

**What happens:** Attach real contacts in the lead + secondary personas for that segment (personas.md titles).
**Tool:** Clay "Find People" (Apollo/Prospeo providers); LinkedIn Sales Navigator via Clay.

Titles: **Champion** HR Manager/Lead/Head of HR/HRBP/Human Capital Manager/CPO · **Economic buyer** CFO/Finance Director/Head of Finance · **Influencer** Head of IT/Senior IT Officer/COO.

| Decision | Answers → leads to |
|---|---|
| Found a champion-persona contact? | **Yes →** continue. **No →** fall back to economic buyer, then influencer; none found **→** park account for LinkedIn-only or manual research. |
| How many contacts per account? | **1–3 (champion + 1 buyer + optional influencer) →** proceed. **Too many →** cap to avoid spamming one account (deliverability). |

---

## Step 8 — Finding and verifying emails

**What happens:** Get a deliverable work email for each contact; verification protects sender reputation (a core pillar).
**Tool:** Clay email-finding **waterfall** (stacked providers) → Clay email verification; catch-all handling via a verifier.

| Decision | Answers → leads to |
|---|---|
| Email found? | **Yes →** verify. **No →** LinkedIn-only track (Step 9b). |
| Verification result? | **Valid →** email + LinkedIn track. **Catch-all/risky →** LinkedIn-only or send on a separate warmed pool; cap volume. **Invalid →** drop email, LinkedIn-only. |
| Role-based/generic inbox (info@, hr@)? | **→** exclude from cold email; keep for later. |

---

## Step 9 — The sequence (email + LinkedIn)

**What happens:** A multi-touch sequence carries the routed angle. Copy is written with the campaign-copy skill against the approved spec (no em dashes; ask before anything sends).
**Tool:** **Instantly / PlusVibe** (email sending + warmed pools); **LinkedIn automation tool** (e.g. HeyReach — INFERRED, not in documented stack) for connect/DM; n8n syncs state between them and HubSpot.

- **9a Email + LinkedIn (verified email):** email step 1 (signal-specific line) → LinkedIn connect → email step 2 (proof point) → LinkedIn DM → email step 3 (break-up).
- **9b LinkedIn-only (no valid email):** connect → value DM → follow-up DM.

| Decision | Answers → leads to |
|---|---|
| Is copy approved against the spec? | **Yes →** schedule. **No →** gate; run campaign-copy + campaign-qa first (CLAUDE.md: ask before sending). |
| Reply mid-sequence? | **Yes →** pause all further steps for that contact → reply handling. **No →** continue cadence. |
| Hard bounce or spam complaint? | **→** stop contact, quarantine domain, feed deliverability log. |
| Sequence finished, no reply? | **→** mark no-response; eligible for re-entry only on a *new* signal (dedupe window). |

---

## Step 10 — Reply handling

**What happens:** Classify every reply and move it to the right place fast; humans own all outbound replies (CLAUDE.md: ask before sending).
**Tool:** Clay/n8n AI classification on inbound → HubSpot task + owner notification (Slack/email INFERRED). Drafts only; a human sends.

| Decision (reply type) | Answers → leads to |
|---|---|
| Positive / meeting interest | **→** create HubSpot deal, assign AE, draft reply for human to send. |
| Objection (price, support, migration — personas.md) | **→** route objection-handling snippet to AE; keep in sequence paused. |
| Referral ("talk to X") | **→** add X as new contact, re-route to correct persona. |
| Not now / later | **→** set HubSpot nurture date; suppress, re-enter on new signal. |
| Not interested / unsubscribe | **→** suppress permanently, honour opt-out, log reason. |
| Auto-reply / OOO | **→** reschedule next step; no human action. |

---

## Step 11 — The CRM (system of record)

**What happens:** HubSpot holds accounts, contacts, deals, the signal that sourced each, and every outcome. It is the join between outbound activity and revenue, and the source for the feedback loop.
**Tool:** HubSpot; n8n syncs Clay ↔ Instantly/PlusVibe ↔ HubSpot (contacted, replied, booked, won/lost + sourcing signal + segment).

| Decision | Answers → leads to |
|---|---|
| Contact already in HubSpot? | **Yes →** update, never duplicate; respect existing owner/suppression. **No →** create with segment + source signal stamped. |
| Deal outcome set? | **Won →** feeds win-pattern analysis + lookalike seed. **Lost →** feeds loss-reason analysis + objection library. **Open →** stays with AE. |
| Is the sourcing signal recorded on the deal? | **Yes →** usable in the weekly loop. **No →** backfill; without it we can't score signals. |

---

## Step 12 — Weekly feedback loop (back into the Context OS)

**What happens:** Once a week, read outcomes by signal/segment/angle from HubSpot and write the learning back into `context/` so the next week's targeting and copy improve. This closes the loop.
**Tool:** HubSpot export → analysis → commits to `knowledge-base/learnings/`, updates to `context/icp/signal-matrix.md` and `context/messaging/`; logged in `work-log/`.

| Decision | Answers → leads to |
|---|---|
| Signal reply/meeting rate vs benchmark? | **Above →** scale volume, promote in signal-matrix (e.g. a Tier-C heuristic earns promotion once win data backs it). **Below →** iterate copy once, then pause/kill the signal; document why (framework: kill what doesn't work). |
| New objection recurring in replies? | **→** add to personas.md objections + a rebuttal snippet in messaging. |
| New win pattern? | **→** seed a lookalike workflow; refine the segment definition. |
| Deliverability degrading (bounce/spam up)? | **→** tighten verification (Step 8), rotate/warm pools, slow volume. |
| INFERRED angle (finance column / S2) now has real data? | **→** replace INFERRED with evidenced copy; update personas.md/signal-matrix.md. |

---

## Check against the four pillars

| Pillar | How this system delivers it | Where it's weakest (watch) |
|---|---|---|
| **Clean data** | Email-finding waterfall + verification (Step 8); ICP fit gate rejects junk before sending (Step 5); HubSpot dedupe + suppression (Step 11); never fabricate names/numbers (Context OS rule). | Weak-data markets (NG/KE/GH/UG) — headcount/technographic fields are thin (signal-matrix.md); lean on hiring/leadership/news/physical-world signals instead. |
| **Always-on signals** | n8n schedulers run W1–W5 at matched velocities (Step 2); signal-first, then ICP (not static lists); re-entry only on a new signal. | W2 (Tax Act) is time-boxed, not perpetual — refresh with Kenya/Ghana/Uganda regulatory equivalents (market.md gap). |
| **Composable workflows** | Universal signals (W1/W3/W4) are one Clay build, replicated across S1–S4 by swapping keywords; per-segment table views + routed angles; one workflow spawns many campaigns (workflow-anatomy). | Niche signals (W2 regulatory, W5 Google Places) are separate builds — keep them modular, don't fork the universal engine. |
| **Tight feedback loops** | Weekly loop (Step 12) writes outcomes by signal/segment/angle back into `context/` and `knowledge-base/learnings/`; sourcing signal stamped on every deal; kill/scale/promote decisions are explicit. | Only works if the sourcing signal is recorded on every deal (Step 11) — if sales skips it, the loop goes blind. Enforce it. |

---

## Open questions / to validate
- LinkedIn automation tool and reply-notification channel are **INFERRED** (not in the documented stack) — confirm the real tools.
- Finance-persona angles (Step 6) and S2 frontline fit are INFERRED (personas.md, signal-matrix.md) — validate before scaling spend.
- Kenya/Ghana/Uganda regulatory-timing signals (W2 equivalents) are not yet researched (market.md gap).
- Volume at each stage is directional until measured in Clay/HubSpot.
