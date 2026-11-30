# Hiring HR — Workflow Spec

**Status:** STRUCTURE-APPROVED 2026-11-30 · copy pending

Lead instance: **S1 — Nigerian regulated financial institutions.** `[ENGINE]` travels to other segments; `[ICP]` is what you swap. Built with build-workflow-spec from `context/icp/` and `context/docs/gtm-system.md`. No em dashes.

## 1. Mother Intent (Trigger) `[ENGINE]`
A company is **posting one or more open roles for HR, payroll or people-operations staff.** (Catalog: Hiring specific roles.)

## 2. Inclusion / Exclusion `[ICP]`
**Include:**
- ICP box (icp.md): HQ/operating in Nigeria (this instance); 200+ employees; regulated financial institution (bank, insurer, pension/asset manager, MFB).
- Trigger definition: an open role posted <=30 days whose title/description matches HR/payroll/people keywords (`HR`, `Human Resources`, `People`, `People Operations`, `Payroll`, `HRBP`, `HRIS`, `Talent`, `Compensation & Benefits`, `Head of HR`, `HR Manager`).
- Recipient (personas.md champion): the senior HR leader who owns that team (Head of HR / HR Director / CPO / HR Manager). Not the junior role advertised. For a leadership-role opening, recipient falls back to the hiring executive above HR (COO/CEO) or an existing HR leader.

**Exclude & why:** existing customers + open HubSpot deals (suppression); HR/payroll software vendors and competitors; staffing/recruitment agencies and HR outsourcers (hire HR roles for clients); under size floor; outside operating market; generic inboxes.

## 3. Sources `[ENGINE]`
- Trigger: LinkedIn Jobs + Indeed via Apify -> Clay "Find Jobs at Company".
- Firmographics/ICP gate: Clay "Enrich Company" (Apollo); crawl4ai for site.
- Recipient: Clay "Find People" (Apollo/Prospeo).
- Context: recipient start-date (tenure); ops-countries / branch count; recent news (Clay HTTP).

## 4. Signals table `[ENGINE]`

| # | Signal | Role | How it's read | Output |
|---|---|---|---|---|
| 1 | Open HR/payroll/people role posted <=30 days | trigger | keyword/regex match on title+desc via Clay Find Jobs | boolean + `{{role_title}}` |
| 2 | In operating market (NG) | trigger (ICP gate) | country enrichment in {NG} | boolean |
| 3 | Size >= 200 employees | trigger (ICP gate) | employee-count enrichment | boolean |
| 4 | Senior HR-leader contact exists | trigger (contact gate) | Clay Find People returns a senior HR title | boolean + `{{first_name}}`, `{{hr_leader_title}}` |
| 5 | Role type | router | enum on `{{role_title}}`: payroll/HRIS/compensation/benefits -> systems; HRBP/generalist/officer/coordinator -> generalist; head of HR/HR director/CPO/HR manager -> leadership | enum {systems, generalist, leadership} |
| 6 | HR hiring breadth | router | count of concurrent open HR/payroll roles | cluster: 1 / 2+ |
| 7 | New HR leader tenure <12mo | context-clause | recipient start-date enrichment | boolean (color) |
| 8 | Multi-country / branch count | context-clause | ops-countries or location count | count (color in S1) |
| 9 | Recent funding / expansion news | context-clause | news enrichment | boolean (color) |

Clusters: Role type {systems, generalist, leadership}; Breadth {1, 2+}.

## 5. Routing matrix WITH angles `[ENGINE]`
2 routers: **3 role-types x 2 breadth = 6 cells.** Angles are meaning, not copy. Every cell has `{{role_title}}` (trigger) and breadth count. Context-clauses add color only.

| Cell | Deterministic read | Inferred situation | Angle it earns |
|---|---|---|---|
| systems x 1 | one systems role (payroll/HRIS) | one person being hired to run payroll/HR systems, likely by hand | A hire alone doesn't fix a manual system; a platform reduces the by-hand work that role would carry |
| systems x 2+ | systems role + others | HR/payroll function scaling while staffing manual processes | As you add people, one platform lets fewer of them run payroll accurately at scale |
| generalist x 1 | one generalist/officer role | filling an HR gap; the hire inherits manual admin | Give the new generalist one system, not spreadsheets, so their time goes to people not data entry |
| generalist x 2+ | multiple HR roles | HR team expanding to keep up with workforce growth | Growing HR headcount signals rising admin load; a platform scales with the workforce (Wema pattern) |
| leadership x 1 | one senior HR leadership role | bringing in an HR leader, often with a modernise mandate | Equip the incoming leader with a platform as the quick win they will be looking for |
| leadership x 2+ | leadership role + others | a real HR build-out is underway | A build-out is the moment to standardise on one HR and payroll system before headcount locks in old habits |

Cells are exhaustive (every triggered lead has a role-type and a breadth), so no fallback route.

## 6. Variables contract `[ENGINE]`

| Variable | Source field | Exists in branches |
|---|---|---|
| `{{first_name}}` | Clay Find People (recipient) | all |
| `{{company_name}}` | Clay Enrich Company | all |
| `{{hr_leader_title}}` | Clay Find People (recipient title) | all |
| `{{role_title}}` | Clay Find Jobs (captured open role) | all |
| `{{open_hr_role_count}}` | Clay Find Jobs (count aggregation) | breadth 2+ (and =1 in breadth 1) |
| `{{social_proof}}` | facts.md authorized names | all (static, matched to S1) |
| `{{new_leader_flag}}` | recipient start-date | context only |
| `{{branch_count}}` | location enrichment | context only |
| `{{funding_flag}}` | news enrichment | context only |

Data-must-exist: copy may reference only variables present in that branch.

## 7. Cadence & channel `[ENGINE]`
Always-on, run weekly (job-post velocity). Channel: both. Sequence: 3 emails + 2 LinkedIn DMs (empty connect, DM1 question, DM2 context). Follow-up spacing default 3 and 7 days; same subject thread.
