# SSOT Memory & Skill Routing Architecture

## 1. Lazy Context Loading

Instead of injecting a monolithic system prompt, agents start with a compact router (`AGENTS.md`) that maps each activity to its canonical file:

```text
brain/
├── AGENTS.md              # Compact router (< 50 lines)
├── orchestration.md       # Delegation, model tiers, concurrency rules
├── fabrication.md         # Engineering standards, git flow, CI checks
├── lessons.md             # Permanent post-mortem rules
├── projects/
│   └── <product>.md       # Product-specific architecture & deployment notes
└── skills/
    └── <skill-name>/
        └── SKILL.md       # Repeatable multi-step procedure
```

### Rules of Engagement
- Read **only** the domain file required for the active task.
- Never copy operational rules into individual product repos; link or route to the SSOT.
- Commit memory updates alongside task completion so the next agent starts from verified state.

---

## 2. Skill Routing

A **Skill** is a self-contained procedure triggered by intent (e.g., release gate, UI redesign, incident post-mortem, package installation).

```mermaid
flowchart TD
  T["Incoming Task"] --> R{"Matches a Skill?"}
  R -- Yes --> L["Load SKILL.md"]
  R -- No --> D["Load Domain Doc from Router"]
  L --> E["Execute Procedure"]
  D --> E
  E --> V["Verify Output"]
```

Keeping procedures in `skills/<name>/SKILL.md` keeps the base context small while preserving strict, repeatable execution when a specialized workflow is needed.

---

## 3. Model Tiering

| Tier | Workload | Examples |
| :--- | :--- | :--- |
| **Fast / Economy** | Routine triage, formatting, doc updates, simple lookups | Changelog summaries, status checks |
| **Standard** | Feature implementation, refactoring, test writing | API endpoints, UI components, migrations |
| **Deep Reasoning** | System design, hard debugging, security/QA audits | Root-cause analysis, release `GO / NO-GO` |
