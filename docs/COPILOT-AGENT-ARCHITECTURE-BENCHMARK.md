# Copilot Agent Architecture Benchmark

> **Goal.** Deploy a Copilot agent that answers user questions grounded in
> **ServiceNow** + **SharePoint**, on a **M365 / Copilot / Azure** stack.
> This document benchmarks every viable architecture from no-code to
> full-code, with licensing, pricing and audience fit.
>
> Prices are **US list, August 2026**, USD, excluding tax and EA discounts.
> See §9 for source confidence — some 2026 SKUs are industry-reported, not
> Microsoft-published.

---

## 1. The answer in 30 seconds

| Users | Recommended architecture | Monthly run cost (est.) |
|---|---|---|
| < 300 | **Option 3** — Copilot Studio declarative agent, Standard harness | $150 – $600 |
| 300 – 3,000 | **Option 4** — Copilot Studio + MCP server for ServiceNow | $600 – $8,000 |
| > 3,000 | **Option 6/7** — M365 Agents SDK / Foundry Agent Service, custom engine | $6,000 – $15,000 + eng |
| Already on ServiceNow Prime | **Option 8** — Now Assist in Teams | Custom quote |

**Three rules that drive every number below:**

1. **Never buy Microsoft 365 Copilot seats to make one bot cheaper.** At $30/user/month,
   seats cost ~10× what consumption billing costs for a single agent. Buy Copilot for
   Copilot's own value; *if the seats already exist, the agent rides for free*.
2. **Interactive use by a licensed M365 Copilot user is zero-rated.** Generative answers,
   Graph grounding and connector actions consume no credits when a licensed user talks to
   the agent inside Teams / Copilot Chat / SharePoint. Autonomous runs, external channels
   and unlicensed users always consume credits.
3. **Build the ServiceNow integration as an MCP server, whatever architecture you pick.**
   It is the only component that survives a migration from Option 3 → 4 → 6 → 7.
   *This repo's `mcp_server/` is already that component.*

---

## 2. Building blocks — what the pieces actually are

| Block | What it is | Where it fits |
|---|---|---|
| **Microsoft 365 Copilot** | The $30/user/mo seat. Gives Copilot Chat + the Standard harness in Copilot Studio + zero-rated agent use. | The licence, not the product you build. |
| **Microsoft Copilot Chat** | Free enterprise-data-protected chat included with eligible M365 subs. Admins can enable metered agents on top without licensing every user. | The cheap front door. |
| **Declarative agent** | Copilot's own model + orchestrator, customised by instructions, knowledge and actions. No model choice, no custom reasoning. | Options 1–3. |
| **Custom engine agent** | You bring the model, the orchestrator and the security stack; Copilot/Teams is only the surface. | Options 4–7. |
| **Copilot Studio** | Low-code maker surface. Builds both agent types. Bills in Copilot Credits. | Options 3–5. |
| **Copilot connectors** (ex-Graph connectors) | Index external content into the Microsoft Graph so Copilot can ground on it. Prebuilt **ServiceNow Knowledge** and **ServiceNow Catalog** connectors exist. | Read-only ServiceNow. |
| **Microsoft 365 Agents SDK** | Pro-code SDK (.NET / Python / JS) for custom engine agents. Successor to the archived Bot Framework SDK. Model/orchestrator agnostic. | Options 6–7. |
| **Microsoft Agent Framework 1.0** | GA April 2026. Merger of Semantic Kernel + AutoGen. The orchestration layer inside Options 6–7. | Orchestration. |
| **Foundry Agent Service** | Azure-hosted agent runtime. **No service charge** — you pay tokens + tools only. | Option 7. |
| **Azure Bot Service** | Channel + hosting plumbing. Standard channels free; premium channels (Teams) ~$1 / 1,000 messages. | Options 6–7. |
| **MCP** | Model Context Protocol. GA in Copilot Studio; ServiceNow ships its own MCP Server via the Admin Center MCP Console (OAuth). | ServiceNow integration, all options. |
| **Now Assist** | ServiceNow's own GenAI, sold in Foundation / Advanced / Prime tiers + "assists" consumption. | Option 8. |

---

## 3. The nine architectures

### Option 1 — SharePoint agent (no code)
Create an agent scoped to a SharePoint site or document library, straight from the site.
Zero build. Zero ServiceNow. Good as a 1-day proof that grounded Q&A helps at all.

- **Grounding:** that SharePoint site only.
- **ServiceNow:** none.
- **Cost:** free for M365 Copilot licensed users; **12 credits ($0.12) per interaction** for
  unlicensed users (2 generative answer + 10 tenant graph grounding).
- **Verdict:** a pilot, not the destination.

### Option 2 — Agent Builder declarative agent + ServiceNow Copilot connectors (no code)
Build in Copilot Chat's agent builder; ground on SharePoint plus the **prebuilt ServiceNow
Knowledge and Catalog connectors** deployed from the M365 admin center. Connectors enforce
ServiceNow roles (admin, knowledge manager, knowledge admin) so trimming is correct.

- **ServiceNow:** read-only, indexed, near-real-time — KB articles and catalog items.
- **Cannot:** open an incident, read *this user's* open tickets, or write anything.
- **Cost:** connectors are free; index quota 50M items included, **$1,000 per additional
  million items per month**. Interactions zero-rated for licensed users, ~12 credits otherwise.
- **Verdict:** the fastest path to a real answer for "how do I request X / what does KB say".

### Option 3 — Copilot Studio declarative agent, Standard harness (low code) ⭐
The default recommendation under ~300 users. Copilot Studio gives you topics, real
instructions, multiple knowledge sources and **actions**, while still riding Copilot's
orchestrator and model.

- **Grounding:** SharePoint + Copilot connectors + public sites + uploaded files.
- **ServiceNow:** live read/write via the Power Platform **ServiceNow connector** (premium),
  exposed to the agent as actions.
- **Licensing subtlety:** premium-connector and Power Automate use **is included** when a
  licensed M365 Copilot user triggers it interactively. A separate Power Apps Premium
  ($20/u/mo) or Power Automate Premium ($15/u/mo) seat is needed only when the same flow or
  app is consumed *outside* the agent.
- **Cost:** ~15 credits (~$0.15) per grounded interaction with an occasional SN action, for
  unlicensed users; zero-rated for licensed ones.
- **Verdict:** best effort-to-capability ratio on the whole board.

### Option 4 — Copilot Studio custom engine agent + MCP for ServiceNow (low code +) ⭐
Same maker surface, but you choose the model, add your own orchestration, publish to
multiple channels, and integrate ServiceNow through **MCP** instead of point connectors —
either ServiceNow's own MCP Server or one you host (this repo's `mcp_server/`).

- **Why MCP over the connector:** typed, curated, versioned tools; testable outside Copilot;
  reusable verbatim by Options 6 and 7 later.
- **Cost:** credits, plus premium-model surcharge if you select a reasoning model
  (100 credits / 10 responses on the premium tier).
- **Verdict:** the sweet spot for 300–3,000 users, and the natural Phase-2 target for this repo.

### Option 5 — Copilot Studio front door + Azure AI Foundry back end (hybrid)
Copilot Studio stays the maker/governance surface and the Teams channel; heavy reasoning,
custom RAG and multi-agent work is delegated to Foundry agents wired in as connected agents
or tools.

- **Buys you:** model choice and evaluation rigour without rebuilding the Teams packaging,
  auth and admin story.
- **Costs you:** two platforms to operate, two billing meters (credits **and** Azure tokens).
- **Verdict:** the pragmatic escape hatch when Studio's orchestrator hits a wall on one
  scenario but the rest of the estate is fine.

### Option 6 — M365 Agents SDK + Agent Framework, hosted on Azure (pro code)
A real application, in .NET / Python / JS, published into Microsoft 365 Copilot and Teams as
a custom engine agent. Agent Framework 1.0 (GA April 2026) supplies orchestration,
OpenTelemetry, Entra ID auth and CI/CD.

- **Grounding:** whatever you build — Azure AI Search over SharePoint, direct Graph calls,
  ServiceNow via MCP.
- **Cost:** Azure hosting + model tokens + Bot Service premium channel. **No Copilot Credits**
  for the agent's own reasoning.
- **Effort:** 40–70 person-days for a defensible v1 (RAG, tools, auth, evals, Teams packaging).
- **Verdict:** correct above ~3,000 users, or when the answer quality bar exceeds what a
  fixed orchestrator delivers.

### Option 7 — Foundry Agent Service + Foundry IQ / Azure AI Search (full code)
Maximum control. Foundry Agent Service is free as a runtime; you pay tokens and tools. Own
retrieval pipeline, own eval harness, own guardrails, surfaced through the Agents SDK, a
custom web UI, or both.

- **Cost drivers:** tokens (~$0.016–0.02 per interaction at GPT-4o-class rates: $2.50 / 1M
  input, $10 / 1M output), Azure AI Search **S1 ~$250/mo** (+ ~$0.025/GB vector storage,
  realistically $250–$980/mo), app hosting, observability.
- **Verdict:** best unit economics at scale, worst time-to-first-answer. Do not start here.

### Option 8 — ServiceNow-led: Now Assist / AI Agents surfaced in Teams
Invert the direction. The agent lives in ServiceNow; Teams is a channel via ServiceNow's
Conversational Integration / Teams spoke.

- **Strength:** ServiceNow-native actions, approvals and CMDB context are already there.
- **Weakness:** SharePoint grounding is the hard part, exactly the inverse of the Microsoft path.
- **Cost:** Now Assist is bundled into the Foundation / Advanced / Prime AI tiers (April 2026
  restructure), priced as **seat subscription + "assists" consumption** — ~25 assists for a
  summary, ~150 for a large agentic action. **Custom quoted, no public price list.**
  Requires IntegrationHub for the spokes. Autonomous AI agents need **Prime**.
- **Verdict:** right answer only if ServiceNow is already the system of engagement and the
  Prime tier is already funded.

### Option 9 — ISV / middleware retrieval layer (buy)
CData Connect AI, Glean, eesel and similar sit between Copilot and the sources, providing a
schema-aware, governed data layer that Copilot Studio consumes.

- **Strength:** fastest multi-source coverage; no index engineering.
- **Weakness:** a third vendor, a third bill, a third data-residency conversation, and
  lock-in on the layer that matters most.
- **Verdict:** consider only when sources far exceed ServiceNow + SharePoint.

---

## 4. Master benchmark table

Code level: ① no-code · ② low-code · ③ hybrid · ④ pro-code · ⑤ full-code

| # | Architecture | Code | Build effort | SharePoint grounding | ServiceNow read | ServiceNow write | Model choice | Orchestration control | Channels | Billing meter | Best audience size |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | SharePoint agent | ① | hours | Native, per-site | ✗ | ✗ | ✗ | ✗ | SharePoint, Copilot Chat | Credits (12/interaction) or zero-rated | Pilot, any size |
| 2 | Agent Builder + ServiceNow Copilot connectors | ① | 1–3 days | Native | Indexed (KB + Catalog), role-trimmed | ✗ | ✗ | ✗ | Copilot Chat, Teams | Credits or zero-rated + index quota | < 500 |
| 3 | **Copilot Studio declarative agent** | ② | 1–3 weeks | Native + connectors | Indexed **and** live via connector | ✓ via actions | ✗ | Limited (topics) | Copilot, Teams, SharePoint | Credits or zero-rated | **< 300 ⭐** |
| 4 | **Copilot Studio custom engine + MCP** | ② | 3–6 weeks | Native + connectors | Live via MCP tools | ✓ typed tools | ✓ | Partial | Copilot, Teams, web, voice | Credits (+ premium model rate) | **300 – 3,000 ⭐** |
| 5 | Copilot Studio + Foundry back end | ③ | 5–9 weeks | Either path | Either path | ✓ | ✓ | ✓ | Copilot, Teams, web | Credits **and** Azure tokens | 500 – 5,000 |
| 6 | **M365 Agents SDK + Agent Framework** | ④ | 8–14 weeks | You build (AI Search / Graph) | Live via MCP / REST | ✓ | ✓ | ✓ full | Copilot, Teams, any | Azure only (tokens + hosting + bot) | **> 3,000 ⭐** |
| 7 | Foundry Agent Service + AI Search | ⑤ | 10–16 weeks | You build | Live via MCP / REST | ✓ | ✓ | ✓ full | Any (you build the surface) | Azure only | > 5,000 |
| 8 | ServiceNow Now Assist in Teams | ② | 2–5 weeks | Weak / custom | Native | ✓ native | ✗ (SN models) | Limited | Teams, SN portal | SN seats + assists | ServiceNow-first estates |
| 9 | ISV middleware under Copilot | ②/③ | 2–4 weeks | Via ISV | Via ISV | Depends | Depends | Vendor's | Copilot, Teams | ISV + credits | Many-source estates |

### 4b. The same table, on the criteria a sponsor asks about

| # | Architecture | Time to first answer | Answer quality ceiling | Governance / DLP story | Vendor lock-in | Skills needed | Ops burden |
|---|---|---|---|---|---|---|---|
| 1 | SharePoint agent | Hours | Low | Native M365 | High (MS) | None | None |
| 2 | Agent Builder + connectors | Days | Low–Medium | Native M365, SN roles honoured | High (MS) | M365 admin | Very low |
| 3 | Copilot Studio declarative | 1–3 weeks | Medium | Native + Purview + DLP | High (MS) | Maker / Power Platform | Low |
| 4 | Copilot Studio + MCP | 3–6 weeks | Medium–High | Native + DLP + MCP auth | Medium | Maker + light dev | Low–Medium |
| 5 | Studio + Foundry | 5–9 weeks | High | Two planes to govern | Medium | Maker + Azure dev | Medium |
| 6 | Agents SDK | 8–14 weeks | High | You implement (Entra, Purview APIs) | Low | .NET/Python team | High |
| 7 | Foundry Agent Service | 10–16 weeks | Highest | You implement, fully | Lowest | AI eng team | Highest |
| 8 | Now Assist | 2–5 weeks | Medium–High (SN domain) | ServiceNow-native | High (SN) | SN developer | Medium |
| 9 | ISV middleware | 2–4 weeks | Medium–High | Third-party DPA required | High (ISV) | Integration | Low |

---

## 5. Licensing and pricing reference

| Item | Price (US list, Aug 2026) | Model | Confidence |
|---|---|---|---|
| Microsoft 365 Copilot (Enterprise) | **$30 / user / month**, annual | Add-on; requires qualifying M365 base plan | Verified (microsoft.com) |
| Microsoft 365 Copilot Business (≤ 300 users) | $18 promo / $21 list per user/month | Add-on, promo window in 2026 | Reported |
| E7 Frontier Suite (E5 + Copilot + Agent 365 + Entra Suite) | $99 / user / month | Bundle, from July 2026 | Reported |
| Microsoft Copilot Chat | **$0** with eligible M365 commercial subs | Agents on top are metered in credits | Verified |
| Copilot Studio — prepaid capacity pack | **$200 / month per 25,000 credits** ($0.008/credit) | Pooled tenant-wide, stackable, PAYG overflow | Verified (microsoft.com) |
| Copilot Studio — pay-as-you-go | **$0.01 / credit** | Azure subscription required, no commitment | Verified (microsoft.com) |
| Copilot connectors (incl. ServiceNow Knowledge / Catalog) | $0 | Free; consume index quota | Verified |
| Graph connector index overage | **$1,000 / million items / month** | Beyond the included 50M-item service plan | Reported (MS Learn excerpt) |
| Power Apps Premium | $20 / user / month | Only if consumed outside the agent | Reported |
| Power Automate Premium | $15 / user / month | Only if consumed outside the agent | Reported |
| Foundry Agent Service | **$0 service charge** | Pay model tokens + tools invoked | Verified (azure.com) |
| GPT-4o-class tokens | ~$2.50 / 1M input · ~$10 / 1M output | Per-token, region-dependent | Reported |
| Azure AI Search (Standard S1) | ~**$250 / month** + ~$0.025/GB vectors | Per service, per month | Reported |
| Azure Bot Service | Standard channels free; premium (Teams) ~$1 / 1,000 msgs | Per message | Reported |
| ServiceNow Now Assist | **Custom quote** — Foundation / Advanced / Prime | Seat subscription + "assists" consumption | Verified (no public price list) |
| ServiceNow IntegrationHub | Custom quote | Required for Teams spokes | Reported |

### Copilot Credit rate card

| Feature billed | Credits | Unit |
|---|---|---|
| Classic answer | 1 | per response |
| Generative answer | 2 | per response |
| Agent action | 5 | per action |
| Tenant graph grounding | 10 | per message |
| Agent flow actions | 13 | per 100 actions |
| Text & gen-AI tools — basic | 1 | per 10 responses |
| Text & gen-AI tools — standard | 15 | per 10 responses |
| Text & gen-AI tools — premium (reasoning models) | 100 | per 10 responses |
| Content processing | 8 | per page |

**1 Copilot Credit = $0.01 PAYG / $0.008 prepaid.**

A typical grounded ServiceNow+SharePoint answer:
`2 (generative) + 10 (graph grounding) + 5 × 0.5 (SN action on half of questions) ≈ 15 credits ≈ $0.15`

---

## 6. Cost model

**Assumptions.** 20 interactions per user per month (~1 per working day). 15 credits per
interaction. Prepaid packs where they fill; PAYG for the remainder. Excludes people costs.

| | 100 users | 1,000 users | 10,000 users |
|---|---|---|---|
| Interactions / month | 2,000 | 20,000 | 200,000 |
| Credits / month | 30,000 | 300,000 | 3,000,000 |
| **Options 1–4 — credits, PAYG** | $300 | $3,000 | $30,000 |
| **Options 1–4 — prepaid packs** | $250 (1 pack + overflow) | $2,400 (12 packs) | $24,000 (120 packs) |
| **Options 1–4 — if M365 Copilot seats already exist** | **$0** | **$0** | **$0** |
| M365 Copilot seats bought *for this bot* | $3,000 | $30,000 | $300,000 |
| **Options 6–7 — Azure infra** | ~$640 | ~$1,120 | ~$5,600 |
| ↳ tokens @ ~$0.02/interaction | $40 | $400 | $4,000 |
| ↳ Azure AI Search | $250 | $250 | $600 |
| ↳ hosting + observability | $350 | $450 | $800 |
| ↳ Bot Service premium channel | ~$2 | ~$20 | ~$200 |
| **Options 6–7 — engineering carry** | +$4,000–5,000/mo (0.3–0.5 FTE + amortised build) | same | same |

### Where the crossover sits

Credits scale linearly with users; custom-code costs are mostly fixed. Setting
`credit spend − Azure infra = engineering carry`:

```
savings(N) ≈ N × 20 × ($0.12 − $0.02) − $1,000  =  $2.0N − $1,000
break-even against ~$5,000/mo of engineering carry  →  N ≈ 3,000 users
```

- **Below ~3,000 users:** Copilot Studio wins on total cost *and* on time to value. Building
  custom loses money twice.
- **Above ~3,000 users:** custom-engine economics take over — at 10,000 users the delta is
  roughly **$18,000/month saved** before engineering, ~**$13,000/month after**.
- **The dominant variable is not headcount, it is interactions per user.** A 500-user
  service desk at 200 interactions/user/month behaves like a 5,000-user estate. Measure
  this in the pilot before committing to an architecture.

---

## 7. Four ways into ServiceNow

| Path | Direction | Latency | Write? | Permission trimming | Cost | Portable across options |
|---|---|---|---|---|---|---|
| **Copilot connector** (prebuilt Knowledge / Catalog) | Indexed into Graph | Sync lag (minutes–hours) | ✗ | ✓ honours SN roles | Free + index quota | Options 1–5 only |
| **Power Platform ServiceNow connector** (premium) | Live REST | Real-time | ✓ | Per connection identity | 5 credits/action, or included interactively | Options 3–5 |
| **MCP server** (SN's own, or self-hosted) ⭐ | Live, typed tools | Real-time | ✓ | OAuth per user or service | Hosting only | **Options 3–7 — all of them** |
| **Direct REST / custom connector** | Live | Real-time | ✓ | You implement | Hosting only | Options 4–7 |

**Recommendation:** combine **Copilot connector for knowledge** (cheap, indexed, well-trimmed
recall over KB articles) with an **MCP server for actions and live records** (my tickets,
open incidents, create request). That split is the highest-quality/lowest-cost combination,
and the MCP half moves unchanged from Option 3 to Option 7 if the project outgrows Studio.

> **Repo tie-in.** `mcp_server/` in this repository is already the MCP half of that pattern,
> built against the `mock-api/` FastAPI mock. Swapping the mock for the ServiceNow Table API
> is a connector change, not an architecture change — which is precisely the point of
> choosing MCP as the integration seam.

---

## 8. Decision guide

```
Are M365 Copilot seats already deployed to the audience?
├─ Yes → agent interactions are free. Start at Option 3, grow to Option 4.
└─ No
   ├─ Audience < 300 and questions are mostly "what does the KB say"
   │    → Option 2 (connectors) then Option 3. Copilot Chat + PAYG credits, no seats.
   ├─ Audience 300–3,000, needs to open/read tickets
   │    → Option 4. MCP server for ServiceNow. Prepaid packs.
   ├─ Audience > 3,000, or > 50,000 interactions/month
   │    → Option 6, with Option 7 retrieval if answer quality is the binding constraint.
   ├─ ServiceNow Prime already funded, SharePoint secondary
   │    → Option 8.
   └─ More than five source systems in scope
        → Option 9, re-evaluate at renewal.
```

**Suggested sequencing, whatever the end state:** Option 2 as a 1-week proof → Option 3 as
the production v1 → measure interactions/user/month → re-decide 4 vs 6 with real numbers.
Every step reuses the previous step's knowledge configuration and MCP tools.

---

## 9. Confidence and caveats

- `learn.microsoft.com` was unreachable from this environment (egress-blocked), so Microsoft
  Learn figures — the credit rate card, the index-quota overage, the zero-rating rules — come
  from search excerpts of those pages plus a mirrored rate table, not from direct reads.
  **Re-verify before contract.**
- Prices marked *Reported* come from licensing-analyst publications, not a Microsoft price
  list. The 2026 SKU changes (Copilot Business $18/$21, E7 Frontier $99, Agent 365) are the
  least certain rows in §5.
- ServiceNow publishes no price list at any tier. Every Now Assist number is a negotiation
  input, not a quote.
- All credit maths assumes fair-use interactive patterns. Autonomous/scheduled runs,
  external-facing channels and computer-use (CUA) are **always** metered, including for
  licensed users.
- EA/CSP discounting typically moves these list prices by 10–25%; model both.

## 10. Sources

Microsoft Copilot Studio pricing · Foundry Agent Service pricing · Azure AI Bot Service
pricing · MS Learn: Copilot Studio billing & rates, cost considerations for extensibility,
ServiceNow Knowledge/Catalog connector overviews, custom engine agents · ServiceNow
Community: Copilot Studio agent with SN MCP Server · industry licensing analyses
(CloudZero, SAMexpert, Kesslernity, Redress Compliance, The Negotiation Experts, EPC Group).
