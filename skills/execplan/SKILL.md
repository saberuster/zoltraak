---
name: execplan
description: Use when a task needs a repository-persisted execution plan for cross-session resumption, handoff, or multi-agent/stateless delegation orchestration (planning, dispatching leaf tasks, enforcing hard constraints, verifying gates, and tracking rework). Do not trigger for ordinary chat plans, narrow fixes, or routine single-session multi-file edits.
---

# ExecPlan

Keep one lightweight Markdown plan in the repository as the task's **single source of truth** across sessions or stateless delegation.

## Boundary

- Follow precedence: system/developer instructions > `AGENTS.md` / project `PLANS.md` or local plan convention > this skill.
- Do not create a plan file for ordinary single-session work unless the user asked for persistence, an existing ExecPlan applies, or you are orchestrating multi-round / stateless delegation.
- Built-in ephemeral progress UIs (todo/task lists) mirror in-turn status; they do not replace a durable ExecPlan.
- Use the repository's existing plan path when one exists; otherwise pick one obvious local path (e.g. `docs/plans/<task>.md`) or ask briefly—never invent repo-wide conventions unasked.

## Minimal Plan Shape

Keep only the sections the task needs, including migration or rollback when warranted.

```markdown
# <Task>

Status: Draft | In Progress | Blocked | Complete

## Goal
## Scope / Out of scope
## Hard constraints
<!-- Locked user decisions, invariants, and do-not-repeat pitfalls -->
## Current facts
## Tasks & Gates
<!-- Non-overlapping tasks with Tech gate (objective check) and Human gate (if user judgment is needed) -->
## Progress
<!-- [ ] todo | [~] in progress or rework | [x] verified | [!] blocked — attach evidence/path/commit -->
## Decisions
<!-- Key discoveries, tradeoffs, and superseded approaches with brief rationale -->
## Outcome
```

## Core Discipline

1. **Verify reality before acting.** Check current files and repo state when creating or resuming the plan. Follow safety rules even with an approved plan. Before handing off to a session without chat history, use only the plan and its links to check that the starting version, required dependencies, and confirmed authorizations are clear, then fill any gaps in the plan.
2. **Single source of truth.** Give each constraint one authoritative section and keep invariants in `## Hard constraints`. Replace overturned designs or constraints in place and record the superseded approach in `## Decisions`.
3. **Close with fresh evidence.** Run or verify the lightest fresh check that proves the requested behavior, then record the final evidence and update `## Outcome`.

## Multi-Agent / Stateless Delegation (when delegating)

1. **Exclusive writeback.** The main agent alone edits the plan, checks `[x]`, clears gates, and declares overall completion. Delegates return code, artifact paths, and concise evidence.
2. **Thin, self-contained dispatch.** Give stateless delegates only their non-overlapping leaf scope, exclusions, relevant **Hard constraints**, and exact acceptance evidence.
3. **Two-track gates**:
   - **Tech gates**: objective build/test/lint/diff checks verified independently by the main agent.
   - **Human gates**: visuals, UX feel, irreversible actions, or product tradeoffs—stop and ask the user before proceeding.
4. **Independent verification & bounded rework**:
   - Require delegates to report status (`DONE`, `DONE_WITH_CONCERNS`, `NEEDS_CONTEXT`, or `BLOCKED`) plus concrete evidence.
   - Never treat a subagent's self-report or a single passing command as final completion without main-agent review against `## Goal` and `## Hard constraints`.
   - After 2–3 rework rounds without convergence, reassess assumptions, update the plan in place, or escalate to the user. Before retrying, check any best-case bound that is easy to calculate from existing evidence and stop the approach if the bound falls short of a quantitative gate.
