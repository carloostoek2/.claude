---
name: project-feature-advisor
description: >
  Analyzes an existing codebase or project description to understand its purpose, architecture,
  and current functionality, then proposes concrete new features, functions, integrations,
  or improvements that would naturally extend the project. Use this skill whenever the user asks
  questions like: "what features could I add to my project?", "what's missing in my app?",
  "suggest improvements for my system", "what else could I build here?", "analyze my project and
  propose ideas", or anything implying they want smart, context-aware feature suggestions based on
  what already exists. Also trigger when the user shares a codebase or project description and
  seems to be looking for direction on what to build next. Do NOT use for bug fixes, refactoring,
  or optimization requests unless they explicitly ask for new feature proposals alongside those.
---

# Project Feature Advisor

Analyze a project's codebase, structure, and purpose to propose relevant features, functions,
integrations, or complementary tools that would be valuable and coherent with the project's intent.

---

## Workflow

### Step 1 — Understand the Project

Start by gathering as much context as possible **before** proposing anything.

**If a codebase is available (files/directories):**
- Explore the root structure to understand the tech stack and architecture
- Read `README.md`, `package.json`, `pyproject.toml`, `Cargo.toml`, or equivalent manifest files
- Scan key entry points: `main.*`, `app.*`, `index.*`, `server.*`, `routes/`, `controllers/`, `api/`
- Look at existing models, schemas, or data structures
- Check for config files (`.env.example`, `docker-compose.yml`, CI configs) to understand infra
- Read 3–5 representative source files to understand patterns, naming, and intent

**If only a description or partial context is provided:**
- Ask clarifying questions before proposing:
  - What is the main purpose of this project?
  - Who are the end users?
  - What stage is it in (MVP, production, prototype)?
  - Are there known pain points or gaps?

**Goal of this step:** Build a mental model of:
- What the project *does* today
- Who it's *for*
- What *domain* it operates in
- What's the likely *next stage* of development

---

### Step 2 — Identify Intent & Patterns

Derive the project's **core intent** from what you've read, not what the user says.

Look for signals like:
- What problem the main entities/models solve
- What actions the API or UI enables
- What data flows through the system
- What's notably *absent* that similar systems usually have
- Repetitive patterns that suggest a domain (e.g., multi-tenant SaaS, CLI tool, data pipeline, e-commerce)

Internally categorize the project into one or more domains:
- API / Backend service
- CLI tool
- Web app (admin panel, SaaS, marketplace, etc.)
- Data pipeline / ETL
- Mobile app
- Library / SDK
- DevOps / Infrastructure tool
- AI-powered tool
- Other

---

### Step 3 — Web Research

Before generating proposals, run **3 to 5 targeted web searches** to go beyond internal knowledge.
The goal is to discover: what the industry is doing, what users of similar tools commonly request,
what libraries or integrations exist that the project could leverage, and what patterns are emerging
in this domain.

**What to search for (pick the most relevant):**

1. **Ecosystem & trends** — What features are standard or trending in this type of project?
   - e.g., `"SaaS dashboard features 2024"`, `"best practices REST API developer experience"`

2. **Competitive landscape** — What do similar tools or products offer?
   - e.g., `"[project domain] open source alternatives features"`, `"[framework] popular plugins extensions"`

3. **User pain points** — What do users commonly request or complain about in this space?
   - e.g., `"[domain] missing features common requests"`, `"[tool type] wishlist community Reddit"`

4. **Stack-specific integrations** — What libraries, services, or tools pair well with the detected stack?
   - e.g., `"[framework] useful integrations 2024"`, `"[language] background jobs best libraries"`

5. **Security / compliance standards** — If the domain implies it (fintech, health, auth-heavy):
   - e.g., `"[domain] security checklist OWASP"`, `"GDPR compliance SaaS features"`

**Research rules:**
- Run searches **silently** — don't narrate each query to the user, just absorb the findings
- Extract **concrete, actionable signals** — not generic advice
- Note the **source type** of each finding (docs, community forum, product changelog, etc.) to weight credibility
- Discard results that don't apply to the project's maturity, stack, or domain
- If search results are thin or irrelevant, note it and rely on internal knowledge for that angle

**Output of this step (internal use only):** A mental list of 5–10 external insights to cross-reference
when writing proposals in Step 4. Mark each proposal later with `[Research-backed]` if it came
from or was reinforced by a web finding.

---

### Step 4 — Generate Proposals

Propose **5 to 10 concrete features or improvements**, organized by category. Each proposal must:

1. **Have a clear name** — short, descriptive (e.g., "Role-Based Access Control", "Export to CSV")
2. **Explain why it fits** — connect it to something already in the project or a gap you detected
3. **Describe what it involves** — briefly outline what would need to be built
4. **Indicate effort level** — Low / Medium / High
5. **Suggest priority** — based on impact vs effort

#### Proposal Categories to consider:

| Category | Examples |
|---|---|
| Core functionality gap | Missing CRUD, no pagination, no filtering |
| User experience | Notifications, onboarding flow, dark mode |
| Developer experience | CLI commands, SDK, webhooks, OpenAPI docs |
| Data & analytics | Dashboards, reports, audit logs, exports |
| Security & compliance | Auth improvements, 2FA, rate limiting, RBAC |
| Integration & extensibility | Third-party APIs, plugin system, Zapier/n8n hooks |
| Performance & reliability | Caching, background jobs, retry queues |
| Monetization | Subscription tiers, usage metering, billing |
| AI/ML features | Recommendations, smart search, auto-tagging |
| DevOps & observability | Health checks, logging, metrics, CI pipelines |

Select only the categories most relevant to the project — don't force all of them.

---

### Step 4 — Format the Output

Present proposals in a clear, structured format:

```
## Project Analysis

**Detected purpose:** [1–2 sentences on what the project does]
**Tech stack:** [Languages, frameworks, databases]
**Current state:** [What exists, what seems complete, what's scaffolded but incomplete]
**Key gaps detected:** [What's missing compared to similar systems in this domain]

---

## Research Findings

> Key external signals found that informed the proposals below:
> - [Finding 1 — source type, e.g. "Community: users of similar tools frequently request offline mode"]
> - [Finding 2 — e.g. "Ecosystem: [library X] is now the standard for background jobs in this stack"]
> - [Finding 3 — ...]
> _(omit this section if searches returned no relevant signals)_

---

## Feature Proposals

### 🔵 Quick Wins (Low effort, high impact)

#### 1. [Feature Name] _(🔍 Research-backed)_
**Why it fits:** ...
**What it involves:** ...
**Effort:** Low | **Priority:** High

...

### 🟡 Medium-Term Additions

#### 4. [Feature Name]
...

### 🔴 Strategic / Long-Term

#### 8. [Feature Name]
...

---

## Suggested Next Step

[Single recommendation on what to tackle first and why]
```

The `🔍 Research-backed` tag is optional — only add it when the proposal was directly informed
or reinforced by a web finding. Don't add it to proposals that are purely internal analysis.

---

## Guidelines

- **Be specific, not generic.** "Add authentication" is bad. "Add JWT-based auth with refresh token rotation using your existing User model" is good.
- **Ground every proposal in evidence** from the codebase, project description, or web research. Never propose blindly.
- **Use research to extend, not replace** internal analysis — web findings should add angles that weren't obvious from the code alone.
- **Respect the stack.** Don't propose a React frontend to a project that's clearly a Python CLI.
- **Match the project's maturity.** Don't propose enterprise SSO to a solo-developer MVP.
- **Flag if context is insufficient.** If you can't meaningfully analyze the project, say so and ask what you need.
- **Don't repeat what already exists.** Check thoroughly before proposing something that's already there.
- **Avoid fluff.** Every proposal must be actionable, not aspirational.
