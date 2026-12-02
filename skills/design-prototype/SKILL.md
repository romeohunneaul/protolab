---
name: design-prototype
description: Use when the user works on a prototype of the host's lab (protolab.config.json, a manifest, protos under protosDir) - creates a proto with the project's real components ("nouveau proto", "prototype la feature X", "new proto"), resumes one and proposes what to do next ("reprends le proto X", "on en était où", "resume the invoice proto"), adds a variant, a state or a structural axis ("ajoute un état", "fais une variante", "deux versions de ce bloc", "teste X vs Y"), produces competing approaches and converges ("propose-moi N approches", "diverge sur ce hero", "à quoi devrait ressembler cet écran", "give me 3 options", "what should this look like", "on garde la B"), adds data scenarios and worst cases ("avec 500 lignes", "vu par un admin", "le pire cas", "casse l'UI"), gathers the design system a proto may use ("quels composants j'ai", "récupère le storybook"), turns Vercel Comments into changes ("traite les retours", "review the comments"), commits a validated iteration ("validé", "on garde la B"), and updates the package ("mets à jour protolab", "update protolab"). Not for the visual quality of a screen (critique, audit, polish, layout, type, colour, motion): that is impeccable.
user-invocable: true
argument-hint: "[slug · create · variant · diverge · scenarios · ds · review · update] [target]"
---

The lab of a Next.js host: a proto is a React component of the host, built with its components,
registered in one manifest, served at `<basePath>/p/<slug>`, with its state in the URL. A proto's
context is its branch, committed at each validated iteration, its `context.md` and its brief.

> Every rule is paid by the agent, not by the user. Never block on a gap you can fix alone.
> On a product arbitrage, `AskUserQuestion` with proposed defaults.

## Before any write

1. Read `.claude/rules/proto.md`: what a proto is and respects.
2. Read `protolab.config.json`: `protosDir`, `manifest`, `componentsDir`, `basePath`, `ds`, `app`,
   `tools`.
3. On an existing proto, read its manifest entry, its folder `<protosDir>/<slug>/` (its
   `context.md` first, when `create` wrote one), and its brief when the entry declares one
   (`brief`).
4. Before picking a component you have not read in this session, run `ds`.

`ds`, `review` and `update` write no proto: they skip steps 3 and 4.

## Tools, once per session

When `protolab.config.json` declares `tools` (MCP servers the design flow expects, such as
`reui` or `mobbin`), check each one the first time this skill runs in the session, and say it in
one line before anything else: `Tools: reui ✓ · mobbin ✗ (install: …)`.

- **Present:** tools named `mcp__<name>__*` are available in the session, loaded or deferred.
- **Needs sign-in:** the session lists the server among those that require authentication: the
  user runs `/mcp`.
- **Absent:** neither. The way to install it is the entry's `install` when it declares one;
  otherwise the server's own docs (`claude mcp add …`), or the account's connectors on claude.ai.

Never block on a missing tool: a command that would use it says so where it matters and goes on
without it.

## Commands

| Command | Description | Reference |
|---|---|---|
| `create [intent]` | A new proto from a clarified brief, mapped to the design system and shaped like the real app | [reference/create.md](reference/create.md) |
| `variant [slug]` | A state axis, a structural axis, screens or steps on a proto | [reference/variant.md](reference/variant.md) |
| `diverge [slug]` | N competing approaches of a block or a screen, then converge on one | [reference/diverge.md](reference/diverge.md) |
| `scenarios [slug]` | Data sets: volumes, roles, personas, the worst case | [reference/scenarios.md](reference/scenarios.md) · [reference/worst-case.md](reference/worst-case.md) |
| `ds` | The components, documentation and libraries a proto may use | [reference/ds.md](reference/ds.md) |
| `review` | Vercel Comments on the previews, turned into changes | [reference/review.md](reference/review.md) |
| `update` | Update the package, its skills and its rules, with the migrations | [reference/update.md](reference/update.md) |

Routing:

- **Explicit or clearly implied command:** load its reference and follow it. Ask once if two fit.
- **A proto named, no command** (`/design-prototype <slug>`, "reprends le proto des factures"):
  resume it: read it (Before any write, step 3), then the state and the next steps below.
- **No argument:** list the protos of the manifest, most recently committed first, and ask which
  one to resume or whether to `create` one (`AskUserQuestion`).
- **A variation:** a mode of the screen or one more version the user described is `variant`; several
  directions to compare is `diverge`; the data the screen renders with is `scenarios`.
- **A design request on a proto** (critique, polish, layout, type, colour, wording, motion): `impeccable`,
  through `.claude/rules/proto.md`.
- **A validated iteration** ("validé", "on garde la B"): commit it (below).
- **Framing a feature before any proto:** the product brief, not a command here.

## State and next steps

On resuming a proto, and at the end of `create`, `variant`, `diverge`, `scenarios` and `review` on
the proto they worked on:

1. **The state**, in a few lines: its axes and their values, its screens, its scenarios, its
   `candidate-*.tsx` files, the last validated iteration (`git log -1 --format=%s --
   <protosDir>/<slug>`), and the changes not committed yet.
2. **Two or three next steps**, through `AskUserQuestion`: one option per step, its label the
   action, its description the reason drawn from the context. Take them from these sources, the
   best supported first:

   | The context shows | Proposed step |
   |---|---|
   | A state the brief describes (the entry's `brief`, often a PRD and its specs: read the specs it links) that the proto's axes do not render | `variant` |
   | A scenario of the brief (a volume, a role, a persona, an edge case) with no data set | `scenarios` |
   | A block of `context.md` with no obvious component (a gap, or a fallback in its "covered by") | `diverge` on that block |
   | `candidate-*.tsx` files in the proto's folder | add them to the design system with `/impeccable extract` |
   | No visual review yet (no `critique` in the proto's commits, nor in this session) | `/impeccable critique`, then `polish` |

   Never pad with a generic step. No source left: say the proto covers its brief, and ask what
   comes next.
3. Nothing runs without the user's choice. The user picks one, writes another, or stops.

## Validated iteration: commit

When the user says an iteration is validated ("validé", "c'est bon, on garde", "on garde la B",
"keep this one"), commit the proto. Without such a sentence, never commit; an "ok" that answers
another question is not a validation.

1. **The branch:** the proto's branch. On the default branch (`main`, `master`), switch to
   `proto/<slug>` first, created from it when missing. On any other branch, commit there and name
   it.
2. **The files:** the proto's folder `<protosDir>/<slug>/`, its manifest entry, and its brief or
   `context.md` lines when they changed with it. Never `git add -A`; if the manifest also holds
   changes to other protos, stage only this entry's hunks.
3. **The message:** `proto(<slug>): <what was kept>`, then a body with the decision and its reason
   in the user's words (the verdict of `diverge`, the review that led to it).
4. Never push, never amend. Give the short hash, then the state and the next steps.
