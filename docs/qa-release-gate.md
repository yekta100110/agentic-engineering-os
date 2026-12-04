# Independent QA Release Gate (`GO / NO-GO`)

Autonomous delivery requires a hard separation between **building** a change and **approving** it for production.

## Gate Flow

```mermaid
sequenceDiagram
  participant B as Builder Agent
  participant Q as Independent QA Agent
  participant P as Production (main)

  B->>Q: Submit branch/PR + test evidence
  Q->>Q: Review diff, run build/tests, check edge cases
  alt Passes all checks
    Q-->>B: Verdict: GO
    B->>P: Merge to main & verify live health
  else Fails any check
    Q-->>B: Verdict: NO-GO (blocking findings)
    B->>B: Fix findings & re-submit
  end
```

## Required Evidence Before `GO`

1. **Clean Diff:** Changes are scoped to the task; no stray debug code, secrets, or unrelated edits.
2. **Build & Typecheck:** Production build and static checks pass without suppressing errors.
3. **Functional Verification:** Core user paths and edge cases are verified against real runtime behavior.
4. **Rollback Safety:** Destructive database migrations, paid external services, and public announcements remain behind explicit human approval.

## Autonomous vs. Human-Gated Actions

- **Autonomous after QA `GO`:** Merging verified code to `main`, triggering CI/CD, and running post-deploy health checks.
- **Always Human-Gated:** Irreversible DB drops/migrations, billing/paid API activation, external customer messaging, and public visibility changes.
