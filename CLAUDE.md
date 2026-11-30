# SeamlessHR GTM Context OS

This is the GTM Context OS for SeamlessHR (seamlesshr.com). It holds the context, research, and working files behind SeamlessHR's go-to-market work.

## Company
- SeamlessHR (corporate brand Seamless Technologies since July 2026): all-in-one, Africa-built HR and payroll platform for medium and large organisations across Nigeria, Kenya, Ghana and Uganda, with payroll financing (Nigeria and Kenya) and an AI layer, Samira. Sources: [context/docs/research/company.md](context/docs/research/company.md), [voice.md](context/docs/research/voice.md).
### Files produced so far
Every context/output file created to date (keep this list current):
- `context/docs/research/` — [company.md](context/docs/research/company.md), [customers.md](context/docs/research/customers.md), [competitors.md](context/docs/research/competitors.md), [market.md](context/docs/research/market.md), [signals.md](context/docs/research/signals.md), [voice.md](context/docs/research/voice.md)
- `context/icp/` — [icp.md](context/icp/icp.md), [personas.md](context/icp/personas.md), [signal-matrix.md](context/icp/signal-matrix.md)
- `context/positioning/` — [value-proposition.md](context/positioning/value-proposition.md), [positioning.md](context/positioning/positioning.md), [competitors.md](context/positioning/competitors.md)
- `context/messaging/` — [messaging.md](context/messaging/messaging.md), [facts.md](context/messaging/facts.md) (draft candidates, pending approval)
- `context/brand-kit/` — [brand.md](context/brand-kit/brand.md)
- `context/docs/` — [gtm-system.md](context/docs/gtm-system.md), [case-studies.md](context/docs/case-studies.md)
- `output/campaigns/` — [campaign-strategy.md](output/campaigns/campaign-strategy.md)
- `output/campaigns/hiring-hr/` — [workflow-spec.md](output/campaigns/hiring-hr/workflow-spec.md) (STRUCTURE-APPROVED; copy pending)

## How this folder works
- `context/icp/` — ideal customer profile definitions. Read when targeting or qualifying accounts.
- `context/positioning/` — positioning and differentiation. Read before any messaging or campaign work.
- `context/messaging/` — approved messaging, value props, proof points. Read when drafting copy.
- `context/brand-kit/` — voice, tone, visual and style rules. Read before producing any customer-facing asset.
- `context/docs/research/` — raw research and source material. Read when you need the evidence behind a claim.
- `knowledge-base/playbooks/` — repeatable GTM processes. Read before running a known play.
- `knowledge-base/learnings/` — what worked and what did not. Read before planning new work.
- `meetings/` — meeting notes and prep. Read before or after a meeting.
- `output/campaigns/` — finished and in-progress campaign deliverables. Read to reuse or review assets.
- `tools/` — scripts and utilities. Read when automating a task.
- `weekly-priorities/` — the plan for each ISO week. Read at the start of the week.
- `work-log/` — timestamped log of every change, one file per ISO week. Read and update as you work.

## Rules
- Cite a source for every company fact.
- Never invent numbers.
- No em dashes in any copy.
- Ask before sending or publishing anything.
- Log every change in this week's work log.

## Skills
Installed in `.claude/skills/` (from the gtm-starter-kit). Playbooks they draw on live in `knowledge-base/playbooks/`; their scripts live in `tools/`.
- `signal-matrix` — build ICP/signal matrices: segment buyers, map signals to find and reach them.
- `campaign-strategy` — generate 15-25+ cold outbound campaign ideas with targeting, value prop and priority.
- `build-workflow-spec` — turn one campaign idea into an approved workflow spec (the structure step, no copy).
- `campaign-contract` — write a Clay campaign's build sheet (contract.md) from an approved decision.
- `design-clay-table-json` — write the portable Clay table JSON blueprint from a contract.
- `import-clay-table` — import a table JSON into Clay, prove paid columns on sample rows, run within budget.
- `build-clay` — build, audit, repair or extend a production Clay outbound workbook.
- `clay-build-plan` — turn a workflow spec into a beginner step-by-step Clay build guide plus flow diagram.
- `save-clay-schema` — export an approved Clay table to the local registry and prove it re-imports.
- `prompt-builder` — build or repair a reusable per-row prompt for a Clay AI column or mass pipeline.
- `campaign-copy` — write/edit outbound copy (cold email + LinkedIn DM) against an approved spec, gated.
- `campaign-qa` — QA a Clay table or Instantly/PlusVibe campaign against its workflow spec.
- `calculate-costs` — report a Clay table's real dollar and credit spend by column and row.
- `workspace-cost-audit` — report a whole Clay workspace's monthly spend, read-only with consistency gates.
- `export-tables` — export one or more Clay tables to local CSV files.
- `inbox-placement-test` — run an end-to-end cold-email inbox placement test and score sender pools.
- `agent-browser` — browser automation: fill forms, click, extract from interactive pages, log in, screenshot.
- `crawl4ai` — crawl pages or whole sites into clean Markdown or JSON, free and local.
- `miro-gtm-flowchart` — draw a GTM system as an editable flow chart on a Miro board (needs Miro MCP).

## Tools
GTM stack I use:
- Clay — data enrichment and outbound list building.
- HubSpot — CRM.
- n8n — workflow automation.
- Notion — docs and knowledge management.

Local scripts installed in `tools/`: `agent-browser`, `crawl4ai`, `rex` (Clay API/cost tooling).
