# Adapters — using harness-workflow across agents

The protocol in `PROTOCOL.md` is agent-agnostic. `SKILL.md` is the Claude auto-invocation entry. Other agents need a thin adapter — described below.

What stays **identical regardless of agent**:

- File layout (4 file types, see PROTOCOL.md "File layout").
- Mailbox HANDOFF format with verdict in brackets.
- 5 invariants.
- Round threshold for arbitration (5-7 rounds).
- Squash discipline.
- Close ritual (HISTORY.md line + `rm -rf` task dir).
- Anti-patterns (orchestrator never reads mailbox mid-loop, never paraphrases, never takes over).

What **varies by agent**: only the subagent dispatch mechanism — i.e., how the orchestrator spawns the executor and reviewer. Prefer native subagents / Task-tool dispatch when the current app exposes it; use CLI processes only as fallback or when explicitly requested.

---

## Claude (default)

The skill auto-triggers when the user mentions harness / executor-reviewer / mailbox protocol etc., via `SKILL.md` description matching. Subagent dispatch uses the **Task tool** (or `general-purpose` / specialized agent types). No extra setup beyond installing the skill folder under `~/.claude/skills/harness-workflow/`.

When invoked, the agent automatically becomes orchestrator. It uses the Task tool to spawn executor and reviewer in parallel or serial, passing each a brief that constrains them to read only their inbound mailbox file and write only to their outbound one.

Do not replace the reviewer with the orchestrator. The orchestrator must spawn both roles for adversarial review.

---

## Codex app / Codex CLI

In Codex app, when native subagents are available, the orchestrator should spawn executor and reviewer with native subagents first. This is the default because the user can see and inspect both subagent threads. `codex exec` is a fallback for environments without native subagents, remote shells, or explicit user requests.

Codex CLI has no skill auto-invocation system; it reads `AGENTS.md` files at startup. Both **user-level** (`~/.codex/AGENTS.md`, applies to every Codex session globally) and **project-level** (`<project>/AGENTS.md`, applies only when running in that project) are supported and concatenated. The recommended pattern is user-level registration so the skill is available everywhere.

**Install skill files (once)**: copy this skill folder to `~/.codex/skills/harness-workflow/`.

```bash
mkdir -p ~/.codex/skills
cp -r <source>/harness-workflow ~/.codex/skills/
```

**User-level registration (recommended)**: append the following block to `~/.codex/AGENTS.md`. Codex will load it at every session startup, making the skill globally available without per-project setup.

```markdown
## Harness workflow skill

When the user requests a multi-agent task, adversarial review, or
mentions any of: "harness", "executor reviewer", "do-review loop",
"mailbox 协议", "agent 协作", or asks to set up a `.harness/` directory
— follow the protocol at:

  ~/.codex/skills/harness-workflow/PROTOCOL.md

You are the **orchestrator** by default. Strict anti-patterns:

- Do NOT read mailbox content during the loop "to help review".
- Do NOT paraphrase executor's output to reviewer (or vice versa).
- Do NOT generate content on behalf of executor or reviewer.
- Do NOT pull mailbox into your own context for interim summaries.
- Do NOT take over the work itself unless the user explicitly says so.

Spawn executor and reviewer as native subagents when available. Use `codex exec` only as fallback. See
~/.codex/skills/harness-workflow/ADAPTERS.md for dispatch details.
```

**Project-level override**: if you want to disable the skill for a specific project, or pin it to a different path, override in that project's `AGENTS.md`. Project-level instructions take precedence over user-level for the same topic.

**Preferred Codex app dispatch**: orchestrator uses native subagents for both roles:

- Spawn an executor subagent with a bounded write scope and mailbox handoff instructions.
- Spawn a reviewer subagent with read-only review scope and mailbox verdict instructions.
- Never have the parent/orchestrator act as reviewer or executor in place of a missing subagent.

**CLI fallback dispatch**: orchestrator uses bash to invoke a separate Codex process per subagent role:

```bash
# Spawn executor for round N
codex exec -C <project-root> - < .harness/tasks/T-001/_dispatch/executor.md

# Spawn reviewer for round N
codex exec -C <project-root> - < .harness/tasks/T-001/_dispatch/reviewer.md
```

The dispatch prompt file contains the role brief (you are executor, read `mailbox/reviewer-to-executor.md` (latest), write to `mailbox/executor-to-reviewer.md`, do not report back to the parent). Each Codex process runs to completion independently; orchestrator monitors mailbox mtime via shell to detect handoff. Dispatch prompts can be templated and regenerated each round; they are local-only and excluded by the `.harness/` gitignore.

**Note**: keep dispatch prompt files inside `.harness/tasks/<id>/_dispatch/` — they are not part of the protocol's 4 file types but a Codex-specific implementation detail.

---

## Cursor / Windsurf / Cline (IDE single-agent assistants)

These IDE-integrated agents typically don't have native subagent spawning. Two ways to apply this protocol:

### Path A — shell-out to a sibling CLI

The IDE agent (orchestrator) uses its terminal/shell tool to invoke `codex exec` or `claude` CLI for executor and reviewer roles. Each runs as a separate process; mailbox coordination is identical to the Codex case above.

Add to `.cursorrules` / `.windsurfrules` / equivalent:

```
For multi-agent tasks, follow the protocol in <skill path>/PROTOCOL.md.
You are the orchestrator by default. Spawn executor and reviewer
subagents via `codex exec` (or `claude` CLI) using bash. Do not take
over their work; do not read mailbox content during the loop.
```

### Path B — manual dual-window

The user opens two IDE windows on the same project. Window 1 plays executor, window 2 plays reviewer. Each agent receives a one-shot instruction at session start ("you are executor for T-001, read X, write Y"). Orchestrator role is implicit — **the user themselves** does the "notify the other window" step by switching windows after each handoff. The protocol's discipline (each side reads only its inbound file, never reports out-of-band) still applies.

Path B has no automation but works zero-setup, useful for one-off experiments.

---

## Raw API / custom agent harness

When wiring this protocol into your own code that calls the Anthropic / OpenAI / other LLM API directly, the orchestrator **is your code**, not an LLM session.

1. Use the relevant section of `PROTOCOL.md` as the system prompt for each role-specific API call:
   - Executor calls get the "Executor (subagent)" section + `TASK.md` body + latest `reviewer-to-executor.md` HANDOFF.
   - Reviewer calls get the "Reviewer (subagent)" section + `TASK.md` body + latest `executor-to-reviewer.md` HANDOFF.
2. Per round, make 2 API calls — one for each role. Save responses to the corresponding mailbox file as a new HANDOFF block.
3. Your orchestrator code watches mailbox file writes (or just sequences the calls) and triggers the next side. No "notify" step needed since your code drives the loop directly.
4. Round counter, arbitration trigger, close ritual, squash — implement as plain functions reading the mailbox files.

This is the most predictable mode but requires writing the orchestrator harness yourself (or using a small wrapper library).

---

## Generic agent CLI (any tool with shell + file access)

If the agent has shell + file tools (any modern agent CLI), the protocol works without modification:

1. Bootstrap the `.harness/` directory by hand or with a one-shot prompt.
2. Have the orchestrator session run shell commands to spawn subagent invocations (your CLI's `exec` equivalent) and to detect mailbox mtime via `stat` / `ls -t`.
3. The 5 invariants are enforced by the orchestrator's own discipline (anti-patterns in PROTOCOL.md still apply).

---

## Choosing an adapter

| Your setup | Use this section |
|---|---|
| Claude Code / Cowork | (default — no adapter needed) |
| Codex CLI as primary | Codex section |
| Cursor / Windsurf / Cline + Codex or Claude CLI installed | Cursor / Windsurf / Cline → Path A |
| Cursor / Windsurf / Cline alone | Cursor / Windsurf / Cline → Path B |
| Custom agent code (calling LLM API directly) | Raw API section |
| Some other agent CLI with shell access | Generic agent CLI section |

In all cases, the protocol's discipline is the same — **mailbox is the substrate, orchestrator is meta, no extra files, aggressive deletion on close**.
