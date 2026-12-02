# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Hosts follow `main`
(`npm run update:protolab`); a change that asks a host to adapt its code says how, under
`Unreleased`. Tags `v0.1.0` to `v0.3.0` stay as history.

## [Unreleased]

## [0.5.1] - 2026-12-02

### Fixed

- `update:protolab` no longer installs with `npm i -D` or `pnpm add -D`: on one host, `pnpm add`
  re-resolved better-auth's own dependencies and broke the typecheck. The script `protolab-init`
  writes now pins the latest commit of `main` in `package.json` (`npm pkg set
  "devDependencies.@romeohunneaul/protolab=github:romeohunneaul/protolab#<commit>"`), then runs
  `pnpm install` (when the host has a `pnpm-lock.yaml`) or `npm install`: only the protolab entry
  of the lockfile changes, and the installed commit reads in `package.json`. The README and
  `/design-prototype update` document it, for pnpm and npm.

Existing hosts: replace the `update:protolab` script with the one in the README ("Staying up to
date"), then run it; commit `package.json` and the lockfile. `/design-prototype update` proposes the
change. Do not update protolab with `pnpm add`, `pnpm update` or `npm i <package>`.

## [0.5.0] - 2026-12-02

### Removed

- `/impeccable bolder`, `overdrive`, `delight` and `onboard` (ADR 0012): they push a screen away
  from the host's design system. `critique` and `audit` no longer recommend them.
- impeccable's subagents `impeccable-asset-producer`, `impeccable-finish-reviewer` and
  `impeccable-documenter`, used only by its `new-work` flow: impeccable runs their roles in the
  thread. `protolab-skills` removes them from `.claude/agents/`.

### Fixed

- `npm run upstream -- --apply` stopped on a copied file over 1 MB (impeccable's font index).

Existing hosts: `npm run update:protolab` removes the three files from `.claude/agents/`; commit
the removal. A prompt or doc of the host that names one of the four commands points to
`colorize`, `typeset`, `layout` or `harden` instead. Asked "update protolab", `/design-prototype
update` lists both.

## [0.4.0] - 2026-12-01

### Added

- `tools` in `protolab.config.json` (optional): the MCP servers the design flow expects, by name or
  as `{ "name", "install" }`. At the start of a session on a proto, `design-prototype` says in one
  line which are present and how to install the others, without blocking. `protolab-init` asks for
  them in a terminal; `protolab-check` validates them.
- The design pass (ADR 0008): `impeccable`, an adjusted copy of pbakaus/impeccable with Emil
  Kowalski's motion skills (`/impeccable animate`, `/impeccable review-motion`), ships with the
  protolab skills; its subagents go into `.claude/agents/`. `protolab-skills` warns when the
  impeccable plugin is enabled too. `rules/proto.md` routes each design request to one skill.
- `protolab-scenarios`: a `worst-case` value, built from a catalog of values that break UI
  (`worst-case.md`, from `break-ui`).
- `UPSTREAM.json` and `npm run upstream`: the copied files, their pinned commits, and a three-way
  merge of newer upstream commits that keeps the local changes.
- `/protolab update` (ADR 0009): asked "update protolab", Claude Code runs `update:protolab`, says
  what changed since the pinned commit from the changelog, proposes the migrations and the commit.
  The package ships `CHANGELOG.md` for it.

### Fixed

- Viewport and comparison frames keep their exact size: a frame wider than the render zone was
  shrunk while the footer still named the preset; now the zone scrolls and the left edge stays in
  reach. The clean page at a size does the same.
- A frame no longer reloads after a gesture inside it: the lab compared links with their params in
  order.
- Panel accessibility: a field's label names its select alone (clicking `Density` no longer opens
  Explore through the `+ Add` it wrapped); a visible focus ring on the dark panel; tabs with
  `tabpanel`s, arrow keys, `Home` and `End`; `Copied` and Explore notices announced to screen
  readers; small text at 11px and readable contrast; targets at least 24px high.
- The panel sets its own font and dark form controls instead of inheriting the host's.
- Collapsing the panel keeps the Explore draft.
- The comparison zone sets its text color, readable on a host with a dark theme.
- Two param writes in a row no longer lose the first: writes build on the URL at call time.

Existing hosts: `npm run update:protolab`. If impeccable was installed as a plugin, disable it; a
copy from `npx impeccable install` in `.claude/skills/impeccable` is replaced.

### Changed

- The lab skill `protolab` is renamed `design-prototype` (ADR 0011): `/design-prototype create`,
  `variant`, `diverge`, `scenarios`, `ds`, `review`, `update`. The package, its `protolab-*`
  commands, `protolab.config.json` and the product keep the name protolab. `protolab-skills`
  removes the old `.claude/skills/protolab`. The entries below say `/protolab`, its name then.
- `design-prototype` proposes the next step instead of waiting: on resuming a proto
  (`/design-prototype <slug>`, or a sentence that names it) and at the end of each command, it
  gives the proto's state and two or three next steps drawn from its brief, its `context.md`, its
  design-system candidates and the reviews done, through `AskUserQuestion`. Nothing runs without
  the user's choice.
- A validated iteration ("validé", "on garde la B") is committed on the proto's branch
  (`proto/<slug>` when on the default branch), with what was kept in the message. No commit
  without that sentence; never a push. `diverge` commits before and after converging.
- `/protolab create` writes a **Blocks** table in `context.md`: one row per block, its role (what
  the reader must understand or do), its pattern under a standard name (comparison table, stepper,
  hotspots, bento…) and what covers it. The design system stays its limit: a missing piece is a gap.
- `/protolab diverge` starts from that table and changes the block's pattern or representation
  (abstract text, a real specimen annotated, visualized data), not only its layout. Mobbin
  references are required when the tool is there, and name the patterns. A piece the design system
  lacks is built in the proto, with the host's tokens only and without asking, as a
  `candidate-<piece>.tsx`; at convergence the kept candidates are proposed to the design system,
  through a PR in its repo. `rules/proto.md` says the custom-CSS question holds for `create` and
  `variant`, not for these candidates.
- The lab index (`LabDashboard`) takes the lab panel's look instead of the host's: dark, the
  panel's type and focus ring, one row per proto, drawn over the host's layout. A proto and the
  index no longer look alike.
- `/protolab create` (ADR 0010): the brief is clarified first (the screen, its user, its data, its
  states), then the context is gathered precisely: each element of the screen mapped to a
  component or an existing composition (`/protolab ds`), and the real app read on the scope of the
  screen (its page, its types, its fixtures) so the data mirrors the app's shape, without its
  plumbing (no fetch, no auth, no error handling). It writes `context.md` in the proto's folder;
  the other commands start from it. New optional config key `app`: the path to the real app when
  the protos live in a repo of their own.
- `/protolab diverge` takes what fits the lab from `prototype` in mattpocock/skills (MIT): one
  question before the approaches, the approaches judged inside their real page, a self-check that
  two approaches do not share layout and primary action, a mixed verdict built as a new value,
  the divergence committed before converging, the verdict written down.
- The six protolab skills become one, `protolab`, with commands like `impeccable` (ADR 0009):
  `/protolab create`, `variant`, `diverge`, `scenarios`, `ds` (was `protolab-ds-context`),
  `review`, `update`. `protolab-skills` removes the old `.claude/skills/protolab-*` folders.
- `protolab-skills` replaces each skill folder whole, so a file removed from the package goes
  away in the host.
- Hosts follow `main`: no release tags to pin. `update:protolab`, written by `protolab-init`,
  also runs `protolab-check`. Existing hosts can add `&& protolab-check` to their script.

Existing hosts: `npm run update:protolab`, then commit the removed `.claude/skills/protolab-*`
folders with the new `.claude/skills/protolab`. A prompt or a doc of the host that names an old
skill says `/protolab <command>` instead.

Existing hosts, from `/protolab` to `/design-prototype`: `npm run update:protolab`, then commit the
removed `.claude/skills/protolab` with the new `.claude/skills/design-prototype`. In the host's own
prompts and docs (`CLAUDE.md`, `README.md`, `docs/`), `/protolab <command>` becomes
`/design-prototype <command>` (`git grep -n "/protolab "`). Optionally add `tools` to
`protolab.config.json`. A new Claude Code session loads the renamed skill.

## [0.3.0] - 2026-10-21

### Changed

- The `Request` tab becomes `Explore`: one field, "what do you want to try?", with clickable
  examples and an optional element to point at, instead of three forms that asked the user to
  classify the request (axis, value, scenario). The prompt asks Claude Code to decide what it is
  with the skills, and to give the comparison links.
- `Variants`: a `+` next to each axis and scenario opens `Explore` prefilled ("Add an option to
  \"Density\": "), and `+ Explore a variant` below the selectors. The tabs stay mounted, so a
  draft survives a tab switch.
- README: adding a variant is a sentence to Claude Code; the vocabulary is for editing by hand.

## [0.2.0] - 2026-10-21

### Added

- Manifest v2 (ADR 0001 of the product repo): `kind: "structural"` axes whose values are
  components rendered by `<AxisSlot axis="…" />`; `steps` on a screen, read and moved with
  `useScreen().step/steps/next/prev` and `go(key, step?)`; `scenarios` with one `data` loader
  per value, read with `useScenario(key)`; `brief` and `offDs` on a proto. New exported types
  `AxisValue`, `Scenario`, `ScenarioValue`, `Loader`.
- The panel shows the `Step` selector and the scenarios; the index shows `Screens ×n` (two
  screens or more), the scenarios and the `Off design system` mark, and an empty state.
- `examples/next`: `flow` extended with a checkout in three steps, a structural `layout` axis
  for the list and a `volume` scenario.
- `protolab-check`: validates the manifest against the contract (twelve rules, every error
  listed in manifest order, exit 1), with `@romeohunneaul/protolab` stubbed so the engine is
  never loaded. Needs Node 22.6+ (type stripping).
- `protolab-init`: the design-system step (detects `.storybook/` and `components.json`, asks
  where the design system is documented and which libraries are allowed outside it, writes the
  `ds` block, patches an existing config without it); writes the new proto page shape (server
  page plus `proto.tsx`); signals a v1 page instead of writing next to it; refuses to run
  without `package.json` or an `app/` folder; the `Next:` block names `protolab-check` and the
  same-origin iframe requirement. All three CLIs refuse a `protolab.config.json` that is not JSON.

- The lab panel is a drawer on the right with three tabs: `Variants`, `Viewport` (presets
  `Phone`, `Tablet`, `Laptop`, `Desktop`, `Free size`, `Custom`; the clean page renders in an
  iframe of that exact size, `?v=<w>x<h>`) and `Compare` (one iframe cell per value of an axis,
  `?compare=<key>`, `current` mark, `Open`, `Exit comparison`); `Copy clean link`; the current
  state in the footer; `Copied` feedback and a text field when the clipboard is unavailable.
- The clean page (`?lab=0`): the screen alone, no tool, the link's size applied.
- A gesture inside a frame is reported to the lab URL (ADR 0007: same-origin postMessage).
- Skills v2: `protolab-variant` (state or structural axis, screens and steps), `protolab-diverge`
  (N approaches as one structural axis, then converge), `protolab-scenarios` (deterministic data
  sets), `protolab-ds-context` (reads the `ds` block: Storybook, Claude Design, allowed
  libraries), `protolab-create` (brief, jobs, Mobbin references, hands over to the others),
  `protolab-review` (Vercel Comments to changes). Skills and `rules/proto.md` are now in English.
- The `Request` tab: `Add an axis or a value`, `Change this component` (designate an element by
  clicking it, in the page or inside the viewport frame; Escape cancels; a state change clears
  the designation), `Add a scenario`. The lab composes a prompt (the proto, the link and the
  state in clear, the target, the options, the intent, the instructions for a session) and
  offers `Copy prompt` and `Open in Claude Desktop` (`claude://code/new?q=…`, no folder); it
  writes no code. A draft is not in the URL.

### Changed

- **Migration.** `ProtoView` is a client component and no longer takes a `Component` prop: the
  proto page is a server page that checks the slug and renders a client module next to it
  (`proto.tsx`) that imports the manifest and renders `<ProtoView proto protos basePath />`.
  Delete your `<basePath>/p/[slug]/page.tsx` and run `npx protolab-init` again, or apply the
  page of the README. A manifest written for 0.1 stays valid as is.
- An axis, a scenario or a size switch replaces the history entry; a screen or a step pushes one
  and scrolls to the top. The Back button restores the previous entry as it was.
- `LabPanel`, when used directly, takes `open` and `onOpenChange` props.

## [0.1.0] - 2026-10-15

First tagged release: the engine as built since October 2026, plus the engineering baseline.

### Added

- Manifest: `defineProtos`, `findProto`, the `Proto` type with `axes` and `screens`.
- `ProtoView` with the lab panel on every proto page: back to the index, jump to another proto,
  the proto's screen and axes, `Copy link`; `LabDashboard` for the index.
- `useAxis` and `useScreen`: axis values and the current screen read from the URL; screens push
  a history entry so Back walks the flow.
- CLIs: `protolab-init` (wires a Next App Router host in one command, adds `update:protolab`),
  `protolab-new` (scaffolds a proto and registers it), `protolab-skills` (copies the skills).
- Skills shipped to hosts: `protolab-create`, `protolab-variant`, `protolab-ds-context`.
- `examples/next`: a host wired to the local engine.
- Engineering baseline: `CLAUDE.md`, ADRs 0001 to 0006 in `docs/adr/`, this changelog,
  `node:test` on `bin/`, typecheck and build of the example, a Playwright smoke test,
  the engineering skills in `.claude/skills/`, `rules/proto.md` shipped to hosts.
