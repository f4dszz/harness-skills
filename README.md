# Harness Skills

A portable multi-agent harness skill for running executor/reviewer workflows
through file-based mailboxes.

The core protocol is intentionally agent-agnostic:

- The orchestrator dispatches an executor and a reviewer.
- The executor and reviewer exchange append-only handoffs through mailbox files.
- The orchestrator watches handoffs and only reads mailbox content at convergence
  or arbitration.
- Closed task state is summarized in history, while temporary `.harness/`
  runtime files stay local and out of git.

The actual skill lives in:

```text
harness-workflow/
├── SKILL.md
├── PROTOCOL.md
└── ADAPTERS.md
```

## Install

Clone this repository:

```bash
git clone https://github.com/f4dszz/harness-skills.git
cd harness-skills
```

Install for Codex:

```bash
mkdir -p ~/.codex/skills
cp -R harness-workflow ~/.codex/skills/
```

Install for Claude:

```bash
mkdir -p ~/.claude/skills
cp -R harness-workflow ~/.claude/skills/
```

You can install to both locations if you use both tools.

## Codex Registration

Codex CLI/app sessions discover project instructions from `AGENTS.md`.
For global availability, add this block to `~/.codex/AGENTS.md`:

```markdown
## Harness workflow skill

When the user requests a multi-agent task, adversarial review, or
mentions any of: "harness", "executor reviewer", "do-review loop",
"mailbox protocol", "agent collaboration", or asks to set up a `.harness/`
directory, follow the protocol at:

  ~/.codex/skills/harness-workflow/PROTOCOL.md

You are the orchestrator by default. Strict anti-patterns:

- Do NOT read mailbox content during the loop "to help review".
- Do NOT paraphrase executor's output to reviewer, or vice versa.
- Do NOT generate content on behalf of executor or reviewer.
- Do NOT pull mailbox into your own context for interim summaries.
- Do NOT take over the work itself unless the user explicitly says so.

Spawn executor and reviewer as native subagents when available. Use
`codex exec` only as fallback. See:

  ~/.codex/skills/harness-workflow/ADAPTERS.md
```

You can also place a shorter project-specific registration in a repo-level
`AGENTS.md` if you only want the harness available for one project.

## Claude Usage

After copying `harness-workflow/` into `~/.claude/skills/`, Claude can invoke the
skill from `SKILL.md` when the user asks for a harness, executor/reviewer loop,
adversarial review, or `.harness/` bootstrap.

The current assistant becomes the orchestrator. It should spawn separate
executor and reviewer subagents instead of acting as either role itself.

## Project Bootstrap

When the harness is used in a project, it creates local runtime state like this:

```text
.harness/
├── README.md
├── HISTORY.md
└── tasks/<T-id>/
    ├── TASK.md
    └── mailbox/
        ├── executor-to-reviewer.md
        └── reviewer-to-executor.md
```

Add `.harness/` to the project's `.gitignore`. The harness state is local
coordination data, not a durable project artifact.

## Protocol Docs

- `harness-workflow/SKILL.md`: skill entry point and trigger rules.
- `harness-workflow/PROTOCOL.md`: mailbox protocol, roles, invariants, and close
  ritual.
- `harness-workflow/ADAPTERS.md`: usage notes for Codex, Claude, Cursor,
  Windsurf, Cline, raw API harnesses, and generic agent CLIs.

## Maintenance

Treat `PROTOCOL.md` as the canonical behavioral contract. Keep adapter-specific
details in `ADAPTERS.md`, and keep `SKILL.md` focused on invocation behavior.
