# Agentic Engineering OS

A sanitized blueprint for **single-source-of-truth (SSOT)** memory, **modular skill routing**, and **independent QA release gates** in multi-agent software delivery.

[![Architecture](https://img.shields.io/badge/Architecture-SSOT%20%2B%20Skills-0D1117?style=flat-square)](#architecture)
[![QA Gate](https://img.shields.io/badge/Release%20Gate-Independent%20GO%2FNO--GO-0D1117?style=flat-square)](docs/qa-release-gate.md)
[![License](https://img.shields.io/badge/License-MIT-0D1117?style=flat-square)](LICENSE)

---

## Why This Exists

Most AI-assisted engineering setups fail at scale for three predictable reasons:

1. **Context bloat** — loading every rule, doc, and history file into every prompt degrades reasoning and wastes tokens.
2. **Duplicated instructions** — copying guidelines across repositories and agent configs causes silent drift.
3. **Self-certified shipping** — letting the same agent that wrote a change also approve its own release hides regressions.

This blueprint outlines a lightweight, file-first operating system that solves all three using plain Markdown, Git, and strict role boundaries.

---

## Architecture

```mermaid
flowchart LR
  subgraph Memory["Single Source of Truth (SSOT)"]
    R["AGENTS.md (Router)"]
    D["Domain Docs (infra, product, brand)"]
    L["lessons.md (Permanent Fixes)"]
    S["skills/*/SKILL.md (Procedures)"]
  end

  subgraph Execution["Role-Scoped Agents"]
    C["Coordinator (Decompose & Route)"]
    B["Builder (Implement & Test)"]
    Q["Independent QA (Audit & Verify)"]
  end

  R --> C
  D --> B
  S --> B
  C --> B --> Q
  Q -- "GO" --> M["Merge & Deploy"]
  Q -- "NO-GO" --> B
  Q -- "Post-Mortem" --> L
```

---

## Repository Structure

| Path | Purpose |
| :--- | :--- |
| [docs/architecture.md](docs/architecture.md) | SSOT memory layout, lazy context loading, and skill routing |
| [docs/qa-release-gate.md](docs/qa-release-gate.md) | Independent QA `GO / NO-GO` protocol and autonomous release criteria |
| [docs/lesson-loop.md](docs/lesson-loop.md) | Turning every bug, rejection, or incident into a permanent rule |
| [templates/SKILL.template.md](templates/SKILL.template.md) | Reusable template for repeatable multi-step engineering procedures |

---

## Core Principles

- **Zero Duplication:** Every operational fact lives in one canonical file. Agents read only the slice relevant to the current task.
- **Skills Over Prompts:** Any repeatable multi-step workflow is extracted into a versioned `SKILL.md` with clear triggers and verification steps.
- **Model Tiering:** Match reasoning cost to task complexity — fast models for routine triage, deep models for architecture and debugging.
- **Independent Verification:** Builders never self-approve production releases. An isolated QA pass validates diff, tests, and runtime behavior before merge.
- **Closed Learning Loop:** Fixing a bug is half the job; updating `lessons.md` and the relevant skill prevents the same failure class from recurring.

---

## License

MIT
