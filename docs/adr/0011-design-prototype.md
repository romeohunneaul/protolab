# 0011. `design-prototype`: one entry point that proposes the next step

Date: 2026-12-01 · Status: accepted · Supersedes the skill's name in 0009

## Context

The lab skill, `/protolab`, waited for a command: without one it listed the protos and asked. The
user had to know which command came next, which tools the flow needed, and when to commit; the
context of a proto lived in the session and was lost with it. The skill shared its name with the
package, so "protolab" named both the engine and the design workflow.

## Decision

- **The skill is `design-prototype`**: the one design entry point in a host. The package, its
  `protolab-*` commands, `protolab.config.json` and the product keep the name protolab.
  `protolab-skills` removes the old `.claude/skills/protolab`.
- **It proposes the next step.** On resuming a proto and at the end of each command, it gives the
  proto's state and two or three next steps drawn from the context (a state of the brief not
  rendered, a scenario without data, a block without a component, design-system candidates, a
  visual review not done yet), through `AskUserQuestion`. Nothing runs without the user's choice.
- **It checks its tools.** An optional `tools` key in `protolab.config.json` lists the MCP servers
  the flow expects. At the start of a session the skill says in one line which are present and how
  to install the others; it never blocks. `protolab-init` proposes the key, `protolab-check`
  validates it. The package still calls no service (0001): the check is the agent's.
- **A validated iteration is committed.** When the user says an iteration is validated, the skill
  commits the proto on its branch (`proto/<slug>` from the default branch), with what was kept in
  the message. Without that sentence, no commit; never a push.
- No resume file: a proto's context is its branch, its `context.md` and its brief.

## Consequences

- A host's prompts and docs say `/design-prototype <command>`; the update lists that migration.
- The visual quality stays `impeccable`'s (`critique`, `polish`, `extract`); the skill proposes
  those commands, it does not run them unasked.
- A proto's history is readable in `git log -- <protosDir>/<slug>`, one commit per validated
  iteration.
