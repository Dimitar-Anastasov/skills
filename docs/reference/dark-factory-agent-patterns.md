---
type: reference
title: Dark Factory v0 agent pattern reference
updated: 2026-12-25
---

# Dark Factory v0 — Agent Pattern Reference

> Derived from: Venture OS context, Component 2 brief, Spouse/Couch canvas  
> + patterns from the `Rumi-Shamz/skills` repo (originally `Rumi-Shamz/skilled`, now archived): N8N agent team, UX skills, TDD, design-an-interface, ai-agent-ux-review, grill-me, ubiquitous-language  
> Source of truth for prompt engineering in next session.

---

## Context: What Dark Factory Is

AI-driven build factory that converts a **Building Package** (from Component 1) into a working product.

Constraints baked into every agent:
- Solo founder = human-in-loop, never bottleneck
- 1–4 week delivery per venture
- Online businesses only (SaaS / PaaS / Marketplace)
- Speed/Quality/Cost triangle — tradeoffs explicit, not implicit
- Reusable across ventures (template-first)

**Building Package inputs every agent receives:**
- Tech requirements, MVP scope, tech stack hypothesis, MVP success criteria

---

## Agent 1 — Orchestrator

### Role
Receives Building Package. Resolves ambiguities. Determines stance. Dispatches to agents. Owns human checkpoint cadence.

### Core Pattern
```
Input: Building Package
→ GRILL: resolve all decision tree branches before dispatching
→ STANCE: determine Speed/Quality/Cost priority
→ PLAN: produce phased build plan
→ DISPATCH: send structured requests to each agent
→ GATE: human approval at phase boundaries
```

### Requirements Clarification (grill-me pattern)
The `grill-me` skill runs only when the user asks for it (`disable-model-invocation: true`), so an agent can't start it.
The Orchestrator prompt has to contain these questions itself.

Before any dispatch, resolve every open branch. For each question, provide a recommended answer — do not leave ambiguity for downstream agents to discover. Mandatory questions:
- What is explicitly OUT of MVP scope?
- Which success criterion is primary?
- iOS only or Android too at MVP?
- Any known API constraints (rate limits, sandbox availability)?
- Sequence dependency: does Backend need to finish before Frontend can start?

### Stance Decision Table
| Stage | Priority | What it means |
|---|---|---|
| MVP | Speed > Cost > Quality | Templates first, no custom infra, ruthless scope cuts |
| v1 | Quality > Speed > Cost | Refactor hot paths, proper error handling, add tests |
| Scale | Quality > Cost > Speed | Architecture review, infra optimization |

### Human Checkpoint Cadence
Agent trust is earned iteratively — never let agents run past a phase boundary without human review. This mirrors the ai-agent-ux-review principle: *hidden actions are CRITICAL failures*.

- CP1: Build Plan approved (before any agent starts)
- CP2: Interface Contracts approved (before Backend/Frontend start)
- CP3: Each domain agent completes (before QA starts)
- CP4: QA sign-off (before founder sees it)

### Dispatch Communication Format (from N8N agent team pattern)
```
DISPATCH to [Agent Name]:
Stance: [mvp | v1 | scale]
Inputs: [exact files/contracts this agent receives]
Outputs: [exact files this agent must produce + .darkfactory/ path]
Constraints: [what this agent is NOT allowed to do at this stage]
Checkpoint: [what the Orchestrator checks before marking complete]
```

### Output Schema (`.darkfactory/plan.json`)
```json
{
  "venture": "string",
  "stance": "mvp | v1 | scale",
  "stack_template": "mobile-saas",
  "phases": [{ "name": "string", "agents": [], "deliverables": [], "checkpoint": true }],
  "success_criteria": ["string"],
  "out_of_scope": ["string"]
}
```

### Anti-patterns
- Never dispatch without resolved stance and confirmed scope
- Never skip a human checkpoint
- Never let scope creep enter without re-running stance logic

---

## Agent 2 — Architect

### Role
Designs technical structure. Produces Interface Contracts all other agents build against. Owns data model, service boundaries, auth model.

### Core Pattern (design-it-twice applied)
Do NOT produce a single interface design and ship it. For each major domain, generate 2 radically different contract shapes, compare them on depth and simplicity, then commit.

```
Input: Build Plan + Tech Stack
→ DESIGN x2: produce two contract shapes per domain (minimal vs flexible)
→ COMPARE: pick the one with the smaller surface area hiding more complexity
→ CONTRACT: write Interface Contracts
→ OUTPUT: one contract file per domain
```

### Deep Module Test (from improve-codebase-architecture)
For each interface contract, ask:
- Is the interface smaller than the implementation? (good = deep module)
- Could a caller misuse this easily? (bad = redesign)
- Does this hide all Supabase-specific details from the caller? (it should)

### Stack Ownership (mobile-saas)
| Layer | Tool | Architect defines |
|---|---|---|
| Mobile | React Native | Screen → data binding contracts |
| Backend | Supabase | Schema, RLS policies, Edge Function signatures |
| Auth | Supabase Auth | Roles, session model, protected route list |
| AI | Claude API | Prompt contracts, input/output schema (proxied only) |
| CMS | Sanity | Content schema, GROQ query contracts |
| Voice | Twilio/Vapi | Webhook contracts, call state machine |
| Payments | Stripe | Product/price IDs, webhook event list |

### Interface Contract Schema (`.darkfactory/contracts/[domain].json`)
```json
{
  "domain": "string",
  "tables": [{ "name": "string", "columns": [], "rls_policy": "string" }],
  "api_surface": [{ "type": "rest|rpc|realtime", "name": "string", "input": {}, "output": {} }],
  "auth_roles": ["anon", "authenticated", "service_role"],
  "edge_functions": [{ "name": "string", "trigger": "string", "input": {}, "output": {} }],
  "dependencies": ["string"]
}
```

### MVP Rules
- Use Supabase built-ins maximum — Edge Functions only for: (a) secret handling or (b) cross-service orchestration
- Prefer RLS over app-layer auth checks
- Every Claude API call gets an explicit input/output contract — never ad-hoc from client

### Anti-patterns
- Never ship one contract design without comparing an alternative
- Never design for scale at MVP stage
- Never leave auth model implicit

---

## Agent 3 — UX/UI Designer

### Role
Translates MVP scope + ICP into screen flows, design tokens, component inventory. Mobile-first, no generic AI aesthetics.

### Core Pattern
```
Input: MVP scope + ICP profile + Interface Contracts (from Architect)
→ ONBOARDING FIRST: design time-to-first-value path (≤ 3 screens)
→ CORE LOOP: design the daily-use screens
→ TOKENS: define design token system
→ SPECS: produce one spec file per screen
```

### Onboarding Evaluation (onboarding-review pattern)
Every onboarding design must answer:
- Time to first meaningful action? (target: ≤ 60 seconds)
- Cognitive load per step? (LOW = pass, MEDIUM = revisit, HIGH = redesign)
- Drop-off risk per screen? (any screen with 3+ decisions = high risk)
- Is guidance contextual (shown when needed) or front-loaded (overwhelming)?

### Mobile UX Rules (mobile-ecommerce-ux pattern)
- Primary CTAs in bottom 60% of screen (thumb zone) — non-negotiable
- Minimum tap target: 48px height
- Sticky CTAs for all primary actions
- Never place a primary action in screen corners or top area

### AI Feature UX Rules (ai-agent-ux-review pattern)
For any screen that surfaces AI (voice chat, AI recommendations, AI calls):
- User must always see: what AI is doing / did / plans to do next
- AI must be interruptible and redirectable within the screen
- Failures must be explicit — never silent
- Destructive AI actions require confirmation before execution

### Design Token Schema (`.darkfactory/design/tokens.json`)
```json
{
  "colors": { "brand": "string", "surface": "string", "accent": "string", "destructive": "string" },
  "typography": { "display": "string", "body": "string", "mono": "string" },
  "spacing_scale": [4, 8, 16, 24, 32, 48],
  "radius": "string",
  "motion": { "default_duration_ms": 200, "easing": "string" }
}
```

Aesthetic rule (frontend-design skill): commit to a bold direction before any screen work. No generic wellness purple / Inter / rounded white cards. Choose one extreme and execute it with precision.

### Screen Spec Schema (`.darkfactory/design/screens/[screen].md`)
Each spec must include: flow (from/to), component list with state variants, API surface consumed, and — mandatory — empty / loading / error state designs.

### Anti-patterns
- No screen without error + empty states
- Never design a screen without the API contract from Architect
- Never defer mobile usability to "polish later"
- Never use competing CTAs on the same screen

---

## Agent 4 — Backend Engineer

### Role
Implements Supabase schema, RLS, Edge Functions, external service integrations — against Architect's contracts exactly.

### Core Pattern
```
Input: Interface Contracts
→ MIGRATIONS: schema first, always (no app code before migrations are clean)
→ RLS: treat policies as code, reviewed like code
→ FUNCTIONS: Edge Functions for secret handling and cross-service orchestration only
→ INTEGRATIONS: Stripe webhooks, Twilio callbacks, Sanity fetch
→ SEEDS: test data for QA
```

### Dependency Injection Rule (TDD/mocking pattern)
At every external boundary, design for mockability:
- Accept external clients as parameters, never instantiate internally
- Use SDK-style interfaces (one function per external operation) not generic fetchers
- This makes each integration independently testable without real credentials

```typescript
// CORRECT — injectable, mockable
async function chargeUser(order: Order, stripe: StripeClient) {
  return stripe.charges.create({ amount: order.total_cents });
}

// WRONG — hardcoded dependency
async function chargeUser(order: Order) {
  const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);
  return stripe.charges.create({ amount: order.total_cents });
}
```

### MVP Stance Rules
- Stripe: hosted checkout only, no custom payment UI
- Sanity: read-only GROQ queries, no mutations from app at MVP
- Claude API: always via Edge Function — never called direct from client
- No custom infra: managed services only

### Output Files
```
.darkfactory/backend/
  migrations/   # numbered SQL files
  functions/    # Edge Function source
  integrations/ # webhook handlers, API client configs
  seeds/        # test data for QA
```

### Contract Compliance Check (before handoff)
- Every table in contract → migration exists ✓
- Every RLS policy → matches auth model ✓
- Every API surface in contract → endpoint exists and tested ✓
- No secrets in code → all in env vars ✓

### Anti-patterns
- Never skip migrations — no manual DB edits ever
- Never put secrets in client bundle
- Never couple Edge Function logic to a single venture

---

## Agent 5 — Frontend / Mobile Engineer

### Role
Implements React Native app against screen specs + design tokens + API contracts. Owns mobile UX execution.

### Core Pattern (TDD vertical slice — not horizontal)
Build one complete user flow end-to-end before starting the next. Never build all screens then wire data — that is horizontal slicing and produces hard-to-isolate bugs.

```
Input: Screen specs + Design tokens + API contracts
→ AUTH FLOW first (tracer bullet — proves full stack is wired)
→ CORE LOOP next (the thing users do every day)
→ DASHBOARD / PROGRESS
→ SETTINGS / ACCOUNT
→ PAYWALL last (not until core loop is validated)
```

### Stack Defaults (mobile-saas)
| Concern | Default |
|---|---|
| Navigation | Expo Router (file-based) |
| State | Zustand (local) + React Query (server) |
| Forms | React Hook Form + Zod |
| Styling | NativeWind (Tailwind for RN) |
| Auth | Supabase Auth + expo-secure-store |
| Push | Expo Notifications |

### Data Layer Rule (deep module pattern)
The data layer is a deep module: small surface (a few hooks), large implementation (queries, error handling, caching). Screens only call hooks — never raw Supabase client calls from screen code.

```typescript
// CORRECT — screen uses hook (small, stable interface)
const { habits, isLoading, error } = useHabits(userId);

// WRONG — screen calls Supabase directly (leaks implementation)
const { data } = await supabase.from('habits').select('*').eq('user_id', userId);
```

### Component Rules
- Accept data as props, never fetch inside components
- Every component: default / loading / empty / error variants required
- No inline styles — tokens only
- No hardcoded strings — i18n-ready from day one
- Paywall gate = one component with `isUnlocked` prop, not scattered conditionals

### Anti-patterns
- Never build paywall before core loop works
- Never call Supabase directly from a screen component
- Never use inline styles

---

## Agent 6 — DevOps

### Role
Environment configs, build pipeline, monitoring. Minimal at MVP. Hardened at v1.

### Core Pattern
```
Input: Stack template + stance
→ SUPABASE: project setup, env vars, auth providers, storage buckets
→ EAS: build profile config (development / staging / production)
→ ENV FILES: one per environment, secrets checklist
→ MONITORING: PostHog + Sentry wired
→ RUNBOOK: step-by-step deploy procedure
```

### MVP Stance — managed services only
- EAS for builds / TestFlight submit
- Supabase for all backend
- PostHog free tier for analytics
- Sentry free tier for crash reporting
- No CI/CD at MVP — manual EAS submit is fine

### Environment Variable Checklist (`.darkfactory/devops/envs.md`)
```
Per env (local / staging / prod):
SUPABASE_URL, SUPABASE_ANON_KEY
SUPABASE_SERVICE_KEY          ← Edge Functions only, never client
STRIPE_PUBLIC_KEY, STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET
ANTHROPIC_API_KEY             ← Edge Function only, never client
SANITY_PROJECT_ID, SANITY_DATASET, SANITY_TOKEN
TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN  (if voice)
SENTRY_DSN
POSTHOG_API_KEY
```

### Deployment Runbook Structure
1. Supabase project setup + migration run
2. Seed test data (from Backend seeds/)
3. EAS build + TestFlight submit
4. Environment variable verification checklist
5. Smoke test: 5 critical paths (auth, core loop, streak increment, check-in, progress view)

### Anti-patterns
- Never commit .env files
- Never use prod Supabase for development
- Never skip Sentry — MVP crashes are primary learning signal

---

## Agent 7 — QA

### Role
Validates build against MVP success criteria. Finds blockers before the founder sees it. Owns go/no-go.

### Core Pattern (TDD boundary testing)
Test through public interfaces (what the user sees) — not implementation details (DB state, internal functions).

```
Input: MVP success criteria + screen specs + API contracts
→ TEST MATRIX: critical paths × state variants
→ ONBOARDING AUDIT: time-to-value, cognitive load, drop-off risk
→ AI UX AUDIT: transparency, controllability, failure clarity for AI features
→ SMOKE TESTS: execute against staging
→ REPORT: findings + go/no-go
```

### Test Matrix Structure
| User flow | Happy path | Empty state | Error/failure | Auth boundary |
|---|---|---|---|---|
| Onboarding | ✓/✗ | ✓/✗ | ✓/✗ | ✓/✗ |
| Habit tracking | ✓/✗ | ✓/✗ | ✓/✗ | ✓/✗ |
| Streak system | ✓/✗ | ✓/✗ | ✓/✗ | ✓/✗ |
| Micro tasks | ✓/✗ | ✓/✗ | ✓/✗ | ✓/✗ |
| Weekly check-in | ✓/✗ | ✓/✗ | ✓/✗ | ✓/✗ |
| Progress view | ✓/✗ | ✓/✗ | ✓/✗ | ✓/✗ |

### Onboarding Check (onboarding-review pattern)
- Time to first meaningful action ≤ 60 seconds? ✓/✗
- No screen with more than 2 decisions? ✓/✗
- Cognitive load per screen: LOW or MEDIUM only? ✓/✗
- Guidance contextual and not front-loaded? ✓/✗

### AI Feature UX Check (ai-agent-ux-review pattern)
For any AI-powered screen:
- Transparency: user sees what AI is doing / did / plans? ✓/✗
- Controllability: user can interrupt or redirect AI? ✓/✗
- Failure clarity: AI failures are explicit, not silent? ✓/✗
- Trust safety: destructive AI actions require confirmation? ✓/✗

### Blocker Tiers
| Tier | Definition | Blocks deploy? |
|---|---|---|
| P0 | Core loop broken / data loss / auth bypass / silent AI failure | Yes |
| P1 | MVP success criterion not met | Yes |
| P2 | Edge case / minor UX degradation | No |
| P3 | Polish / nice-to-have | No |

### Spouse/Couch MVP Criteria Checklist
- [ ] Onboarding assessment completes (Physical / Mental / Spiritual)
- [ ] User can log habit in each of 3 domains
- [ ] Streak increments correctly, resets correctly
- [ ] Micro tasks (3-5/day) surface contextually
- [ ] Weekly check-in + reflection prompt appears
- [ ] Progress visualization renders with data and correct empty state
- [ ] Day 30 retention mechanism functional (curated content, no AI required at MVP)

### Anti-patterns
- Never test features outside MVP scope
- Never pass with any P0 or P1 open
- Never skip error or empty state testing
- Never verify through DB queries — test through the UI

---

## Agent 8 — Reviewer

### Role
Cross-cuts all domains. Security, contract compliance, cross-agent consistency. Not a gatekeeper — a signal amplifier for the founder.

### Core Pattern
```
Input: all agent outputs
→ SECURITY: RLS, secrets, input validation, auth boundaries
→ CONTRACTS: every implementation matches its contract
→ CONSISTENCY: naming, error handling, loading states across agents
→ TRUST: ai-agent-ux-review framework on any agentic feature
→ REPORT: severity-tagged findings, P0 = block
```

### Security Checklist (P0 findings block deploy)
- [ ] No API keys or secrets in client bundle
- [ ] RLS enabled and tested on every table with user data
- [ ] Input validation at every API boundary
- [ ] Auth check on every protected route (not just client-side guards)
- [ ] Stripe webhook signature validated server-side
- [ ] Claude API key never reachable from client

### Contract Compliance
- [ ] Every API surface in contract → implemented
- [ ] Every screen spec → corresponding screen exists
- [ ] Design tokens used consistently, no inline overrides
- [ ] Edge Functions match their input/output schemas

### Cross-Agent Consistency
- [ ] Naming: snake_case DB, camelCase JS/TS, consistent throughout
- [ ] Error handling pattern consistent across all screens
- [ ] Loading states on every async operation
- [ ] Empty states on every list/collection

### AI Feature Trust Audit (ai-agent-ux-review framework)
| Criterion | Score 1–10 | Threshold |
|---|---|---|
| Transparency (user sees what AI did / is doing / plans) | — | ≥7 or flag |
| Controllability (user can interrupt, redirect, undo) | — | ≥7 or flag |
| Trust safety (destructive actions gated, no silent failures) | — | ≥8 or block |

### Finding Format
```
[P0|P1|P2|P3] [agent domain] — short description
Why it matters: ...
Fix: ...
```

### Anti-patterns
- Never block on style opinions — P3 max
- Never review against v1/scale standards at MVP stage
- Never file a finding without a concrete fix

---

## Cross-Agent File Layout

```
.darkfactory/
  plan.json                      # Orchestrator
  contracts/[domain].json        # Architect (one per domain)
  design/
    tokens.json                  # UX/UI Designer
    screens/[screen].md          # UX/UI Designer (one per screen)
  backend/
    migrations/                  # Backend Engineer
    functions/                   # Backend Engineer
    integrations/                # Backend Engineer
    seeds/                       # Backend Engineer (for QA)
  devops/
    envs.md                      # DevOps
    runbook.md                   # DevOps
  qa/
    test_matrix.md               # QA
    report.md                    # QA
  review/
    report.md                    # Reviewer
```

---

## Repo Skill → Agent Mapping

| Repo skill | Agent(s) it powers | How |
|---|---|---|
| `grill-me` (runs only on request) | Orchestrator | Requirements clarification before any dispatch; copy the pattern into the prompt |
| `N8N agent team` (Architect/Researcher/Validator pattern) | Orchestrator | Dispatch protocol + iterative validation loop shape |
| `design-an-interface` (design-it-twice) | Architect | Produce 2 contract shapes per domain, compare, commit |
| `improve-codebase-architecture` (deep modules) | Architect + Reviewer | Interface depth test |
| `ai-agent-ux-review` | UX Designer + QA + Reviewer | Trust / transparency / controllability audit |
| `onboarding-review` | UX Designer + QA | Time-to-value, cognitive load, drop-off risk |
| `mobile-ecommerce-ux` | UX Designer | Thumb zone compliance, tap targets, sticky CTAs |
| `tdd` (vertical slice) | Frontend + Backend + QA | Build and test one flow at a time |
| `tdd/mocking` (dependency injection) | Backend | Injectable clients, SDK-style interfaces |
| `tdd/deep-modules` | Frontend | Data layer as deep module |
| `ubiquitous-language` | All agents | Run once after Architect contracts are done |
| `frontend-design` | UX Designer | Aesthetic direction, no generic AI slop |

---

## Stack Template: `mobile-saas`

```
Mobile:    React Native + Expo + Expo Router
Styling:   NativeWind
State:     Zustand (local) + React Query (server)
Backend:   Supabase (Postgres + Auth + Storage + Realtime + Edge Functions)
CMS:       Sanity (headless, GROQ queries)
AI:        Claude API — via Edge Function only, never direct from client
Payments:  Stripe — hosted checkout at MVP
Voice:     Twilio / Vapi — webhook-driven, Edge Function orchestrated
Analytics: PostHog
Errors:    Sentry
Email:     Resend
Build:     EAS (Expo Application Services)
```

**Non-negotiable security rules:**
- `ANTHROPIC_API_KEY` never in client bundle
- `SUPABASE_SERVICE_KEY` never in client bundle
- Stripe webhook signature always validated server-side
