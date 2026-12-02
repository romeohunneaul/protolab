# 0012. A lighter impeccable: no expressive commands, no subagents

Date: 2026-12-02 · Status: accepted · Supersedes the subagents of 0008

## Context

The lab prototypes business apps: forms, tables, dashboards, settings, built with the host's
design system. Four impeccable commands push a screen away from that system: `bolder` (amplify a
bland design), `overdrive` (push past conventional limits), `delight` (personality and memorable
touches) and `onboard` (first-run flows and activation). The three subagents copied into
`.claude/agents/` (`impeccable-asset-producer`, `impeccable-finish-reviewer`,
`impeccable-documenter`) serve only `new-work`, which builds a visual world from nothing. Each one
adds a command or an agent to every host for no use in a lab.

## Decision

- **The four commands are removed** from the copy, like `live`, `shape` and `craft` (0008): their
  references, their rows in `SKILL.md`, their mentions in the lists of commands that `critique`
  and `audit` recommend, and in `rules/proto.md`. Listed in `skills/impeccable/CHANGES.md`.
- **The subagents are no longer shipped.** `agents/` and its three entries in `UPSTREAM.json` go;
  `protolab-skills` removes them from a host's `.claude/agents/`. Where a reference says to spawn
  one, impeccable runs that role in the thread from `reference/degraded/`, the mode it already has
  for a harness without subagents; one line in `SKILL.md` says so.
- `npm run upstream -- --apply` does not bring them back: a file removed here and changed upstream
  is reported, not restored, and the agents are no longer mapped.

## Consequences

- A host updated to 0.5.0 loses the four commands and the three agents; the update says so.
- `new-work`, rarely used in a lab, runs its review and documentation in the same thread: a less
  independent finish review, disclosed in one line.
- An upstream change to a removed reference shows as `! changed upstream, removed here`, to read
  and ignore.
