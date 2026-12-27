<!-- Read AGENTS.md / CONTRIBUTING.md (if present) before opening a PR. Every claim below must match the actual git diff. -->

## ✅ Development Standard (required)
- [ ] Followed repository workflow, gates, and Definition of Done
- [ ] Targets the repository's default integration branch (e.g., `development`, never `main`/`release` directly unless promoting)
- [ ] PR is focused, minimal, and reasonably sized

## Summary
<!-- What does this PR do and why? -->

## Scope
- **In scope:** <!-- bullet list -->
- **Out of scope / deferred:** <!-- explicitly list anything intentionally NOT changed here -->

## Related Issues & Cross-Repo PRs
<!-- Fixes #123 | Related #456 -->
<!-- Paired PRs: e.g., org/backend#10, org/frontend#20 -->

## Requirements Traceability
<!-- Map each requirement or review item to the code and test that proves it -->
| Req / Item | File / Symbol | Test / Proof | Status |
|---|---|---|---|
| <!-- e.g., Fail-closed default --> | <!-- e.g., Service.ts / .java --> | <!-- test name or screenshot --> | <!-- Done / Deferred --> |

## Components Changed
- [ ] Backend / API
- [ ] Frontend / UI
- [ ] Infrastructure / CI / Docs

## Test Plan & Verification Evidence
<!-- Paste the ACTUAL command and summary output — not just checkboxes.
     Flag clearly if a run was filtered vs full-suite, or if CI is blocked. -->
- [ ] Unit tests pass (`command` → `X/Y passed`)
- [ ] Typecheck / lint / build pass (`tsc --noEmit`, `npm run lint`, `mvn test-compile`, etc.)
- [ ] Integration / E2E pass (if applicable)
- [ ] CI status note: <!-- Running / Green / Blocked (reason) -->

```text
<!-- Paste concise test summary output here -->
```

## Visual Proof (Frontend / UI changes only)
<!-- Delete or write "N/A — backend only" if no UI changed -->
- [ ] Desktop screenshot attached (before / after)
- [ ] Mobile screenshot attached (`<= 768px` or relevant breakpoint)
- [ ] Empty / error / fallback state verified (no hardcoded placeholder data)

## Edge Cases, Failure Modes & Trade-offs
<!-- Briefly note boundaries tested (null/empty, max limits, downstream failure) and any known limitations -->

## Database Changes
- [ ] No database changes
- [ ] Migration + rollback scripts included, nullable/backward-compatible, no version collision
- [ ] Verified migrate + rollback locally

## Breaking Changes & Config
- [ ] No breaking changes
- [ ] API / DTO contract changes: <!-- describe or paste before/after JSON -->
- [ ] Feature flags / env vars changed or added (note new defaults & which envs need overrides): <!-- list -->
- [ ] Schema changes: <!-- describe -->

## Security & Observability
- [ ] No secrets, tokens, or PII exposed in code or logs
- [ ] Auth / input validation applied on new or modified endpoints/handlers
- [ ] Key logs / metrics / alerts noted (if applicable)

## Deploy Notes
- [ ] No special deploy steps
- [ ] Feature flag flips required: <!-- flag name + ON/OFF + env -->
- [ ] Deploy-order constraint: <!-- e.g., deploy backend BEFORE rebuilding frontend -->
- [ ] Manual / one-off steps: <!-- DDL, .env change, backfill -->

## Rollback Impact
- [ ] Safe to rollback (no destructive DB changes)
- [ ] Rollback requires manual steps: <!-- exact command / rollback script -->

## Self-Review Checklist
- [ ] Checked full `git diff` against base branch — no unintended files, whitespace/CRLF churn, or unused imports
- [ ] **Every claim in this PR description matches the actual files changed**
