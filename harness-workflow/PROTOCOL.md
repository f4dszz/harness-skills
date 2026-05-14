# Harness Protocol

A 4-file-type, 5-invariant, 2-subagent dialectic protocol. This file is copied to `.harness/README.md` of each project on bootstrap.

> **Agent-agnostic.** This protocol does not require a specific agent system. The default Claude entry is `SKILL.md`; for Codex CLI, Cursor / Windsurf / Cline, or raw API harnesses, see `ADAPTERS.md`. Only the subagent dispatch mechanism varies — file layout, mailbox format, invariants, and the do-review loop are identical across agents.

## Philosophy

- **Mailbox is the substrate.** Subagents converge through written, adversarial debate; the mailbox is where their reasoning lives. Orchestrator stays out of the dialogue.
- **Orchestrator is meta.** It dispatches, watches mtime, notifies the other side, and only enters the dialogue at convergence or arbitration. It does not paraphrase, summarize, or take over.
- **Role separation is mandatory.** The orchestrator may not become the executor or reviewer by omission. For adversarial review, both executor and reviewer must be separate subagents unless the user explicitly opts into single-actor degraded mode.
- **Ground truth is queryable, not maintained.** Active task / current owner / latest progress are derived from grepping mailbox handoffs. Never duplicate them into pointer files like `STATE.md` or `CURRENT.md` — duplication causes drift.

## File layout

```
.harness/
├── README.md                          # this protocol (do not edit casually)
├── HISTORY.md                         # append-only milestones, one line per closed task
└── tasks/<T-id>/
    ├── TASK.md                        # task brief: frontmatter + scope + acceptance
    └── mailbox/
        ├── executor-to-reviewer.md    # executor writes, reviewer reads
        └── reviewer-to-executor.md    # reviewer writes, executor reads
```

That's all. **No** `STATE.md` / `CURRENT.md` / `TASKS.md` / `AGENTS.md` / `DECISIONS.md` / `artifacts/` subdir. If something feels missing, look harder at the four files above; usually the fact you want is already there in mailbox or TASK.md frontmatter.

## TASK.md frontmatter

```
---
id: T-013
title: short-kebab-case-title
status: in_progress       # in_progress | completed
owner: orchestrator
opened: 2026-05-09
---
```

The body of TASK.md is scope + acceptance + non-goals. Keep it under 60 lines. Acceptance must be specific and testable.

A registry view (which tasks exist, which are open) is derivable on demand:

```
grep -h '^status:' .harness/tasks/*/TASK.md
```

Do not maintain a separate `TASKS.md` file.

## Mailbox format

Each handoff is a self-describing block. Append-only.

Executor side (`executor-to-reviewer.md`):

```
--- HANDOFF executor → reviewer @ 2026-05-09T08:30:00Z [R3] ---

<content the executor wants the reviewer to evaluate>
```

Reviewer side (`reviewer-to-executor.md`):

```
--- HANDOFF reviewer → executor @ 2026-05-09T09:00:00Z [R3 verdict: Partially accepted] ---

<reviewer's content: what's accepted, what's rejected, why, what to revise>
```

**Verdict values** (always in brackets in the reviewer's HANDOFF line):

- `Accepted` — round n approved; if more rounds needed, executor proceeds.
- `Partially accepted` — some items accepted, some rejected; executor revises rejected ones.
- `Rejected` — full rejection; executor must redo.
- `Final accepted` — task is complete; orchestrator should converge now.

The latest `--- HANDOFF` line in the **opposite-direction file** (the file targeted at you) tells you whose turn it is and what's expected.

## Why two mailbox files instead of one

Splitting by direction (executor-to-reviewer vs reviewer-to-executor) is a context-economy mechanism, not a stylistic choice. Each subagent only loads the file targeted at them — they don't re-read their own past output. In a 7-round debate, this halves the per-turn token cost compared to one combined file.

## Roles

### Orchestrator (default for whoever invokes the harness skill)

- Dispatches both executor and reviewer as independent subagents. Prefer native subagents / Task-tool dispatch when available; CLI processes are fallback only.
- Watches mtime on both mailbox files. Does not read content during the loop.
- Notifies the other party when a new HANDOFF appears: "reviewer wrote round 3 verdict, please read reviewer-to-executor.md and respond".
- Counts rounds (grep `^--- HANDOFF` in `executor-to-reviewer.md`).
- Reads mailbox in full only at convergence (verdict `Final accepted`) or arbitration trigger (rounds > threshold).
- Writes HISTORY.md on close. Deletes task directory.
- Forbidden: reading content mid-loop, paraphrasing one side to the other, generating subagent content, or acting as reviewer/executor while only spawning the opposite role.

### Executor (subagent)

- Receives the TASK.md brief from orchestrator at spawn time.
- On every wake: reads only `reviewer-to-executor.md` (latest HANDOFF or latest 1-2 rounds).
- Writes work as a new HANDOFF block to `executor-to-reviewer.md`.
- Never reports back to orchestrator. Never reads its own past output.
- Never softens or self-censors anticipating reviewer's preferences — write what's actually true.

### Reviewer (subagent)

- Receives the TASK.md brief from orchestrator at spawn time.
- On every wake: reads only `executor-to-reviewer.md` (latest HANDOFF).
- Writes review with verdict to `reviewer-to-executor.md`.
- Never reports back to orchestrator.
- Never softens criticism out of consideration for orchestrator's preferences. Adversarial review is the entire point.

## The do-review loop

```
1. Orchestrator dispatches executor (round 1) with TASK.md and mailbox paths. *Dispatch mechanism is agent-specific — native subagents / Task tool first, CLI only as fallback; see ADAPTERS.md.*
2. Executor reads TASK.md, writes round 1 HANDOFF to executor-to-reviewer.md.
3. Orchestrator detects mtime change → notifies reviewer to read.
4. Reviewer reads executor-to-reviewer.md (latest round), writes verdict HANDOFF to reviewer-to-executor.md.
5. Orchestrator detects mtime change → notifies executor to read.
6. Executor reads reviewer-to-executor.md (latest verdict), revises, writes round N+1.
7. Repeat steps 3-6 until reviewer's verdict is "Final accepted".
8. Orchestrator reads conclusion (first time mailbox enters orchestrator context), writes HISTORY.md, closes task.
```

**Round threshold for arbitration: 5-7 rounds.** If `Final accepted` has not appeared by round 7, the loop is stuck and orchestrator must arbitrate.

Arbitration: orchestrator reads both mailbox files in full, identifies the core dispute, writes an `--- HANDOFF orchestrator → executor+reviewer @ <ts> [Arbitration: <decision>] ---` block in both files, and either decides the dispute or terminates the task. After arbitration, the loop ends regardless of subagent agreement.

## Plan gate policy

Plan-only rounds are optional. Use them for fragile decisions: schema migrations, production routing, large package moves, cross-module contracts, or irreversible operational choices. For ordinary implementation/fix rounds, the executor may include a short implementation contract in the code handoff and proceed directly to code; reviewer then audits the diff, tests, and contract together.

## 5 invariants

1. **Never commit `.harness/` to git.** Add to `.gitignore` on bootstrap. The harness is local coordination state.
2. **Subagents write to mailbox, never to orchestrator.** Returned tool messages from subagents to orchestrator should be empty or minimal acknowledgements; the actual work is in mailbox files.
3. **Ground truth is the latest HANDOFF in the relevant directional mailbox file.** Active task = task dir whose mailbox has the most recent mtime. Current owner = the role named in the latest HANDOFF's "→" target. Never duplicate these into separate files.
4. **Closing a task = `Final accepted` + one line appended to HISTORY.md + `rm -rf tasks/<T-id>/`.** The HISTORY line is the durable trace. Closed task directories are deleted, not archived.
5. **Squash old rounds when a mailbox file grows past 3 rounds in full.** The receiving subagent does this on wake, before reading the latest round: keep latest 3 rounds full, fold older rounds into one summary block at the top labeled `--- SQUASHED rounds 1-N @ <ts> ---`.

## Close ritual

When orchestrator detects `Final accepted`:

1. Read both mailbox files in full (this is the **first** time mailbox enters orchestrator's context for this task).
2. Extract the conclusion as a 1-2 sentence summary.
3. Append to `HISTORY.md`: `- [T-NNN] <title> — <conclusion> (closed YYYY-MM-DD)`.
4. If conclusion produced durable artifacts (formal docs in `docs/`, code commits, external decisions), confirm those are saved before deleting the task directory.
5. `rm -rf .harness/tasks/T-NNN/`.

Closed task directories are deleted, not archived. The HISTORY.md line is sufficient. If someone needs more detail later, they retrieve it from git history (for committed artifacts) or accept that local coordination state is gone.

## Degraded mode (single-actor task)

When a task is purely procedural with no adversarial value (gathering facts, mechanical refactor, doc reformat, simple fixup), and the user has confirmed it is single-actor:

- Skip `mailbox/`. Use only `TASK.md`.
- Append progress as `--- LOG @ <ts> ---` blocks at the bottom of TASK.md.
- Close ritual is identical: extract conclusion to HISTORY.md, delete task dir.

The single-actor mode is **opt-in**. Default is the dual-agent dialectic, because adversarial review catches errors that single-agent self-review systematically misses.

## Anti-patterns explicitly forbidden

- ❌ Orchestrator reading mailbox content during the loop "to help".
- ❌ Orchestrator paraphrasing one subagent's content to the other.
- ❌ Orchestrator generating content on behalf of executor or reviewer.
- ❌ Orchestrator acting as reviewer after spawning only executor, or acting as executor after spawning only reviewer.
- ❌ Subagents reporting back to orchestrator instead of writing to mailbox.
- ❌ Adding `STATE.md` / `CURRENT.md` / `TASKS.md` / `AGENTS.md` / `DECISIONS.md` / `artifacts/` "for clarity" — they are not clarity, they are drift surfaces.
- ❌ Keeping closed task directories "in case we need them" — git history and HISTORY.md are sufficient.
- ❌ Squashing without preserving the latest 3 rounds in full — context economy must not become amnesia.
- ❌ Reviewer softening criticism, or executor self-censoring proactively — adversarial honesty is the design.

## Discovery commands

```
# Which task is currently active?
ls -t .harness/tasks/*/mailbox/*.md 2>/dev/null | head -1 | xargs -I{} dirname {} | xargs dirname

# Whose turn is it on a given task?
tail -n 30 .harness/tasks/T-NNN/mailbox/*.md | grep '^--- HANDOFF' | tail -1

# How many rounds so far?
grep -c '^--- HANDOFF' .harness/tasks/T-NNN/mailbox/executor-to-reviewer.md

# All open tasks
grep -l 'status: in_progress' .harness/tasks/*/TASK.md
```

These commands are the protocol's API. Don't write a `TASKS.md` to mirror their output; just run them.
