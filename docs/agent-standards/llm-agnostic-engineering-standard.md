# LLM-Agnostic Agentic Engineering Standard

A portable, vendor-neutral operating model so any engineer can deliver fast with **minimal human monitoring** using **any LLM or coding agent** (Claude Code, Gemini/Antigravity, OpenAI Codex, Cursor, GitHub Copilot, Aider, or local models).

> **Design rule:** Put every rule, guardrail, and verification gate in **tool-agnostic files, git hooks, and CI/Docker** — never lock your team's process to one vendor's prompt format, hooks, or model names.

---

## 1. One Source of Truth: `AGENTS.md` + Thin Vendor Shims

Stop maintaining separate, drifting rulebooks per tool. Put **one** lean file at each repo's root:

```text
repo/
├── AGENTS.md                        ← Canonical rules (keep under ~8 KB / ~150 lines)
├── CLAUDE.md                        ← 2-line shim: "Follow AGENTS.md."
├── GEMINI.md                        ← 2-line shim: "Follow AGENTS.md."
├── .github/copilot-instructions.md  ← 2-line shim: "Follow AGENTS.md."
└── .cursor/rules/project.mdc        ← 2-line shim: "Follow AGENTS.md."
```

Put **deep domain knowledge** in `docs/agent-playbooks/<topic>.md`, each starting with a **20-line `## TL;DR Checklist`** so any agent can read only what it needs without wasting context.

---

## 2. Role & Model-Capability Tiers (No Vendor Names in Rules)

Reference **capability tiers**, never specific model brands:

| Capability Tier | When to Use | Examples (swappable) |
|---|---|---|
| **Tier 1 — Fast / Low-Cost** | Search, grep/log summaries, mechanical edits, doc checks | Small/fast tier from any provider |
| **Tier 2 — Standard / Balanced** | Planning, implementation, debugging, primary review, DoD check | Mid/default coding tier |
| **Tier 3 — Frontier / Reasoning** | Architecture, security/RBAC/crypto, DB migrations, escalated adversarial review (≥2 failed fix cycles) | Top reasoning tier |

**Cross-model rule:** Verification must run on **two separate passes** with **different capability tiers or different providers** (never the same agent/thread that wrote the code).

---

## 3. Universal Autonomy & Merge Tiers

The **verification gate is identical at every tier**. The tier decides *who presses merge*:

| Tier | Scope | Who Merges |
|---|---|---|
| **A — Internal** | Refactor, test hardening, config fix, defect fix restoring documented intent (no product surface change) | Agent auto-merges via PR after all gates pass (revertable in 1 commit) |
| **B — Decided** | User-visible change implementing an already-approved ticket/spec | Agent auto-merges via PR after all gates pass; notify owner after |
| **C — High-Risk** | Anything else — *forced by:* no prior decision, auth/RBAC/crypto/secrets, money/billing, personal data, DB migration, public/cross-service contract, feature flag flip, `release`/`main`/prod, destructive action, or **unsure** | **Human owner approves & merges** |

**Required gate for every tier:**
1. Work on an isolated feature branch / worktree (`feature/<slug>`).
2. Unfiltered build + unit/integration tests pass with **raw command output** (never `Tests run: 0` or filtered-only runs).
3. Two sequential independent reviews (**Confirmatory** + **Adversarial**) saved as separate artifacts before PR creation.
4. Independent DoD check returns `PASS`.
5. No `--admin`, `--auto`, `--no-verify`, or direct pushes to protected branches.

---

## 4. The 4-Step Zero-Monitoring Delivery Loop

Every task follows the same loop regardless of which LLM runs it:

1. **Frame & Approve Plan (5–10 min, human + agent)**
   - Human provides: goal, acceptance criteria (`REQ-XX`), non-goals, and exact verify command.
   - Agent produces a short plan + impacted files/contracts. Human approves **once**.
2. **Unattended Execution (0 min human attention)**
   - Agent works on `feature/<slug>` with pre-approved safe local permissions.
   - Follows retry/time caps (max **3 fix iterations** per defect; **2-hour** wall-time cap).
3. **Automated Self-Verification (0 min human attention)**
   - Agent runs the full relevant build, tests, lint/typecheck, and security checks in Docker/local env.
   - A **separate verifier** (different tier or provider) runs adversarial refutation against the diff and `REQ-XX` criteria.
4. **Gate Review & Ship (5–10 min, human reviews evidence)**
   - Agent opens a PR linking the issue/spec, raw test evidence, and both review artifacts.
   - Tier A/B: agent merges if green (1-commit revertable). Tier C: human approves & merges.

---

## 5. Portable Guardrails (Enforced Outside the Prompt)

Prompts can be ignored; **mechanical checks cannot**. Enforce safety in layers every LLM obeys automatically:

- **Git layer (`core.hooksPath` + branch protection):** Block direct commits, local merges, and force-pushes to `development`, `release`, `main`, `master`.
- **Environment layer:** Ephemeral/containerized test databases, read-only prod credentials, secrets excluded from agent workspace.
- **Permission categories (map to any tool's allow/deny config):**
  - **Auto-allow:** read repo files, edit feature branch, run local build/lint/test, create feature commits, open PRs, read issues.
  - **Ask / Escalate:** remote SSH mutations, external API writes, schema/contract changes, prod/staging deploys.
  - **Hard-deny:** `docker compose down -v`, `DROP DATABASE`, `TRUNCATE TABLE`, `git reset --hard`, `git clean -fd`, `--no-verify`, `--admin`, `--auto`, reading `.env` / `*.pem` / `*.key`.

---

## 6. Durable State & Escalation Contract (Plain Markdown in Git)

Store state on the feature branch so **you can switch LLMs mid-task** with zero re-explaining:

- `FEATURE.md` — Current status, completed steps, key decisions, open blockers, single next command.
- `specs/<feature>/spec.md` — Frozen `REQ-XX` acceptance criteria and non-goals.
- `specs/<feature>/review-1-confirmatory.md` & `review-2-adversarial.md` — Verdict + executed evidence.
- `specs/<feature>/dod-checklist.md` — Final PASS/BLOCKED checklist.

**When blocked on a human (RED gate), emit ONE batched block:**
```text
Decision needed:        <single clear question>
Default recommendation: <safest option + 1-line why>
Cost of delay:          <what is paused until answered>
Unblock reply/command:  <exact word or command to continue>
```
Everything else (GREEN: test failures, lint/type errors, local env fixes, refactors) the agent resolves autonomously up to 3 retries.

---

## 7. Drop-In `AGENTS.md` Starter Template

Copy this into the root of any repo and fill in the `<...>` placeholders:

```markdown
# AGENTS.md — Repository Engineering Protocol

This file is the single source of truth for ALL coding agents and LLMs working in this repo.

## Commands
- Build: `<e.g. mvn -q test-compile | npm run build>`
- Unit tests: `<e.g. mvn test | npm test>`
- Integration tests: `<e.g. docker compose -f docker-compose.test.yml up --abort-on-container-exit>`
- Lint / typecheck: `<e.g. npx tsc --noEmit && npm run lint>`

## Branch & Merge Policy
- Integration branch: `development` (default if present, else `main`).
- Always work on `feature/<slug>` — never commit, merge, or push directly to protected branches.
- Work classes: **Hotfix** (≤3 files, 1 service, no schema change) skips full spec ceremony; **Enhancement/Feature/Architectural** require a frozen plan before edits.
- Autonomy tiers:
  - **Tier A** (internal quality/refactor/test) & **Tier B** (already-decided spec): may auto-merge via PR once all gates pass (1-commit revertable, no squash).
  - **Tier C** (auth/RBAC/crypto/secrets, money/billing, PII, DB migration, public/cross-service contract, flag flip, prod/release, destructive, or unsure): open PR and STOP for owner merge.

## Hard Guardrails
- Never run `docker compose down -v`, `DROP DATABASE`, `TRUNCATE TABLE`, `git reset --hard`, `git clean -fd`, `--no-verify`, `--admin`, or `--auto`.
- Never read or commit `.env`, `*.pem`, `*.key`, or secrets.
- Never seed test/demo data into production migrations or profiles.
- Never claim pass/done without raw, unfiltered command output (`Tests run: 0` is not a pass).

## Verification & Definition of Done
- Tests trace to acceptance criteria (`REQ-XX`); write failing test first when fixing bugs or adding behavior.
- Sequential 2-reviewer verification (Confirmatory + Adversarial) on **different model tiers/providers**, saved as separate files before opening the PR.
- Self-heal cap: max 3 iterations per defect, 2-hour wall-time cap per task.

## Durable State & Escalation
- Track status, decisions, and next step in `FEATURE.md` on the feature branch so any LLM/session can resume cleanly.
- Solve technical failures autonomously (GREEN). Only pause on a human (RED) with:
  `Decision needed · Default recommendation · Cost of delay · Unblock reply/command`.
```

---

## 8. Measuring Success (Team Metrics)

Track two metrics as you roll this out across repos and LLMs:
1. **Human interruptions per task** — target `1–2` (plan approval + Tier C PR approval only).
2. **First-pass verification rate** — how often an agent finishes green without human rework.

Every time a human *does* have to intervene, fold the lesson back into one of three permanent places: **`AGENTS.md`** (rule), **git hook / CI** (mechanical guard), or a **`docs/agent-playbooks/` checklist** (reusable workflow).
