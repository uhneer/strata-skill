# Codebase UI/Workflow Investigation Pattern

Concrete technique for extracting what a product actually does from React component code. Use when a STRATA Research lane targets a codebase.

## Evidence Hierarchy

For understanding user workflows, read in this order:
1. **React component JSX** — defines exactly what the user sees (labels, buttons, cards, modals)
2. **Route definitions** — page structure, URL patterns, protected vs public
3. **Form/input components** — exact filter options, slider ranges, dropdown values
4. **API call payloads** — what data each card/section fetches and sends
5. **State management** — loading, empty, error, success states the UI cycles through
6. **Schema DDL** — only after understanding the UI; schema alone tells you nothing about workflow
7. **Architecture documents** — last resort; they're summaries written by agents, not source of truth

## Fan-Out Decomposition

Split the codebase investigation into independent scopes. Minimum 4 subagents for a SaaS product; expand to 10 for exhaustive workflow extraction.

### Standard 4-Agent Fan-Out (Minimum)

| Agent | Surface | Key Files | Model |
|-------|---------|-----------|-------|
| Admin Workspace | Lead cards, queue, filters, sidebar | LeadCard.tsx, LeadsQueue.tsx, Sidebar.tsx, ProSidebar.tsx | GLM 5.2 |
| Lead Generation | Filter config, pricing, scrape flow | GenerateLeadsModal.tsx, PricingSelector.tsx | GLM 5.2 |
| Landing Page | Marketing site, sections, CTAs | LandingPage.tsx, HeroSection.tsx, PricingSection.tsx | DS V4 Pro Max |
| Customer Flow | Post-purchase dashboard, account setup | ClientDashboard.tsx, AccountSetup.tsx, Celebration.tsx | DS V4 Pro Max |

### Exhaustive 10-Agent Fan-Out (Full Workflow Extraction)

| Agent | Surface | Key Files | Model | Why |
|-------|---------|-----------|-------|-----|
| 1 | Landing Page | All `nuco-landing2/*.tsx` | DS V4 Pro Max | Component-tree read, mostly flat sections |
| 2 | Auth Flow | Login.tsx, AccountSetup.tsx, Celebration.tsx, ProtectedRoute.tsx | DS V4 Pro Max | Form fields + redirect logic |
| 3 | Lead Generation Sidebar | ProSidebar.tsx, GenerateLeadsModal.tsx, FilteredLeadsModal.tsx, PricingSelector.tsx | GLM 5.2 | Complex filter state, keyword expansions, pricing logic |
| 4 | Lead Card (HIGHEST COMPLEXITY) | LeadCard.tsx (ALL lines), types/admin.ts, lib/hours.ts | GLM 5.2 | 10+ conditional card states, 5 call outcomes, hours widget, trial countdown |
| 5 | Call Script (CRITICAL) | CallScriptWindow.tsx (ALL lines), hooks/useKeyboardNavigation.ts | GLM 5.2 | The actual sales words, 8 objection handlers, personalization variables |
| 6 | Site Pipeline | GenerateLeadsModal.tsx (stageSingleLead function), aiPipeline.service.ts | GLM 5.2 | 6-step progress UI, toast messages, error handling, retry logic |
| 7 | Leads Workspace | LeadsQueue.tsx, LeadsPipeline.tsx | DS V4 Pro Max | Filter tabs, grid layout, bulk actions |
| 8 | Dashboard | Dashboard.tsx (ALL lines) | DS V4 Pro Max | Metric cards, charts, revenue calculations |
| 9 | Client Management | Clients.tsx, CustomerSiteEditor.tsx, ClientDashboard.tsx | GLM 5.2 | Paid client lifecycle, expanded details, status badges |
| 10 | Customer Account | AccountSettings.tsx (ALL lines) | DS V4 Pro Max | Settings sections, domain/embed/billing, danger zone |

### Model Assignment Rules

- **GLM 5.2**: Any surface with 5+ conditional states, dropdowns with callbacks, state machines (cards with multiple border colors/overlays/badges), script text extraction, pipeline progress tracking, or pricing logic with validation rules.
- **DeepSeek V4 Pro Max**: Component-tree reads (sections in order), flat forms with save states, metric displays, static content extraction.

### Subagent Prompt Rules

Each subagent gets a proprietary prompt following `references/eigent-prompt-structure.md`. Key rules baked into every prompt:
- "Read every file COMPLETELY. Do not skip any line."
- "Extract exact text strings verbatim from JSX, not paraphrased."
- "Enumerate every state: a card with 4 border colors = 4 documented states."
- "If text is not found in the component (fetched from DB), trace the query and flag it as a gap."
- "Output schema is declared before work begins. Fill every field."

### Aggregator Rules

- Works from subagent output files ONLY, never re-reads source code
- Flags gaps from subagent outputs, never fills them from own knowledge
- Cites which agent file each section came from
- Produces one readable document at `Primary/<topic>_final.md`
- Deletes no subagent outputs — keeps them as evidence in Secondary/

## Concrete Example: nuco.pro (2026-06-29)

Start with file discovery:
```
search_files(pattern="*", path="src/", target="files")
```

Key files revealed: `LeadCard.tsx`, `LeadsQueue.tsx`, `ProSidebar.tsx`, `GenerateLeadsModal.tsx`, `Sidebar.tsx`, `LandingPage.tsx`, `HeroSection.tsx`, `PricingSection.tsx`

Read order: Sidebar → LeadsQueue → LeadCard → ProSidebar → GenerateLeadsModal → Landing page components

What surfaced that architecture docs missed:
- Card layout: business name → city/state → industry → contact name with HIGH/LOW confidence badge → GMB link → staging status (Auto-Staged/Staged) → subdomain URL → trial countdown with pricing → business hours widget (live open/closed + expandable weekly schedule) → View Site + Edit buttons → phone + Call Now → open/closed status bar → Called ▼ dropdown (Interested, Not Interested, Callback Scheduled, Closed Won, Do Not Call)
- Sidebar filters: Location input with `/` separator and keyword expansion ("warm" → 12 warm states), 13 industry checkboxes, No Website toggle, Skip Closed toggle, Minimum Rating dropdown (Any to 4.5+), Minimum Reviews slider (0-500, step 10), Recent Activity toggle, leads-per-industry slider (1-100), live cost estimate
- Landing page: Hero "Your Competitors Are Stealing Your $3,000 Jobs" → VillainSection → ComparisonSection → HowItWorks → WhyThisMatters → Credibility → FAQ → Booking → Footer
- Pricing page says $97 launch / $9 per 28 days — notably different from admin card's $297 + $49/mo default

## Anti-Pattern

Architecture audits that read only schema files, edge function code, and cost models produce a perfect system diagram with zero knowledge of what the operator actually does. The nuco v2 architecture document (1,225 lines) never mentioned the business hours parser, the "Called ▼" dropdown, the contact name confidence badge, or the trial countdown — all of which ARE the product from the operator's perspective.
