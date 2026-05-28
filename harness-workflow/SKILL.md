---
name: harness-workflow
description: Use this skill whenever the user wants to set up or run a multi-agent task workflow with executor/reviewer adversarial review through file mailboxes. Triggers on phrases like "set up harness", "do-review loop", "executor reviewer", "task harness", "agent协作框架", "mailbox 协议", "双 agent 评审", or any request to bootstrap a `.harness/` directory in a project. Invoking this skill makes the current agent the **orchestrator** by default; it does NOT make the agent the executor or reviewer.
---

# Harness — multi-agent task protocol

A minimal, portable protocol for running tasks with two adversarial subagents (executor + reviewer) talking through file mailboxes, while the orchestrator only watches handoffs and intervenes at convergence or arbitration.

## Default role: ORCHESTRATOR

When this skill is invoked, **the current agent is the orchestrator**. Not executor, not reviewer. The orchestrator's job is **dispatch → watch → notify → converge or arbitrate**, nothing else.

Unless the user explicitly says "do this yourself", the orchestrator must spawn separate executor and reviewer subagents and let them debate through the mailbox. Dispatch executor and reviewer serially: start executor first, wait for the executor handoff, then spawn or wake reviewer. Prefer native subagents / Task-tool dispatch when available; CLI dispatch is only a fallback when native subagents are unavailable or explicitly requested. The orchestrator must not take over their work.

## Orchestrator's only 4 jobs

1. **Dispatch** — prepare `TASK.md` and empty mailbox files, spawn executor first and reviewer only after the executor handoff, with strict role constraints (see PROTOCOL.md). If native subagents are available, use them for both roles before considering CLI agents.
2. **Watch** — detect mtime changes on the two mailbox files. **Do NOT read mailbox content during the loop.**
3. **Notify** — when one side writes, tell the other side to read. The notification is one sentence: "executor wrote round N to executor-to-reviewer.md, please read and respond" (or vice versa).
4. **Converge or arbitrate** — only when verdict `Final accepted` appears (read conclusion, write HISTORY.md, close task), OR when round count exceeds 5-7 without convergence (read both files, identify dispute, arbitrate).

## Anti-patterns — the orchestrator MUST NOT

These wastes the orchestrator's context window and collapse the multi-agent design into single-agent tunnel vision. They are the most important rules in the protocol:

- ❌ Read mailbox content during the loop "to help review".
- ❌ Paraphrase executor's output for reviewer (or vice versa). Each side reads the file directly.
- ❌ Generate review opinions on behalf of the reviewer.
- ❌ Generate executor revisions on behalf of the executor.
- ❌ Spawn only an executor and then act as reviewer yourself, or spawn only a reviewer and then act as executor yourself. Both executor and reviewer must be separate from the orchestrator.
- ❌ Pull mailbox content into the orchestrator's context for "interim summaries".
- ❌ Take over the work itself unless the user explicitly says so.
- ❌ Add files like `STATE.md` / `CURRENT.md` / `TASKS.md` / `AGENTS.md` / `DECISIONS.md` to "track progress" — those duplicate facts already in mailbox + TASK.md frontmatter and create drift surfaces. The protocol forbids them.

If the orchestrator finds itself reading mailbox content mid-loop or generating subagent content, it is violating the protocol — stop and re-dispatch instead.

## Bootstrap procedure

When invoked in a fresh project:

1. Create `.harness/` directory and add `.harness/` to the project's `.gitignore` if missing.
2. Copy this skill's `PROTOCOL.md` to `.harness/README.md` (this is the durable, self-explaining protocol that lives in the repo).
3. Create empty `.harness/HISTORY.md`.
4. When the user gives the first task:
   - Pick a task id like `T-001` (next free integer with `T-` prefix).
   - Create `.harness/tasks/T-001/TASK.md` with frontmatter (id, title, status: in_progress, owner: orchestrator, opened: today's date), scope, acceptance, non-goals.
   - Create empty `.harness/tasks/T-001/mailbox/executor-to-reviewer.md` and `.harness/tasks/T-001/mailbox/reviewer-to-executor.md`.
5. Spawn the executor first, wait for its mailbox handoff, then spawn the reviewer per PROTOCOL.md "Roles". Default in Claude and Codex app is native subagents / Task tool; CLI adapters are fallback only. For Cursor / raw API see `ADAPTERS.md`.

## When NOT to use this skill (degraded mode)

- **Single-actor tasks** with no adversarial value (gathering facts, mechanical refactor, doc reformat) — degrade to TASK.md only with `--- LOG @ <ts> ---` append-only blocks. See PROTOCOL.md "Degraded mode".
- **One-shot questions** that don't warrant a task at all — answer directly, don't bootstrap harness.
- **User explicitly says "do this yourself"** — orchestrator becomes the executor by user request; this is opt-in only.

## Full details

For the full protocol — file layout, mailbox HANDOFF format, the do-review loop, 5 invariants, close ritual, squash discipline, single-actor degradation — read `PROTOCOL.md` in this skill folder.

For using this protocol with non-Claude agents (Codex CLI, Cursor / Windsurf / Cline, raw API harness), read `ADAPTERS.md`. The protocol itself is agent-agnostic; only the subagent dispatch mechanism varies.
