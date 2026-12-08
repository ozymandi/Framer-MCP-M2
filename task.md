# framer-mcp-m2 — Task

## Goal

A second MCP server, sibling to Framer-MCP (M1). M1 covers Framer CMS:
collections, items, assets, schema, publish. M2 covers **design** —
pages, nodes, components, design tokens, screenshots, exports, and
the Framer agent API (DSL edits, publish, branches, analytics).

Both servers can be installed side by side in the same LM Studio /
Claude Desktop config. M1 tools are prefixed `framer_`; M2 tools are
prefixed `fd_`.

The MCP itself never calls an LLM. The connected client model is the
generator; this server is the writer / inspector.

## Status (2026-12-09)

**M2 is retired.** Its successor is M3 (`fr_catalog` / `fr_context` /
`fr_do`), which covers both M1 (CMS) and M2 (design). No further work in
this repo is planned; M2 tools map to M3 ops through `m3/PARITY.md`.

Where M3 lives:

- Laptop: `C:/Projects/framer-api-audit` (copied from the G: Drive mirror
  on 09.12.2026; work happens here).
- GitHub (private): <https://github.com/ozymandi/framer-api-audit>, branch
  `main`.
- HOMEPC: `E:/Projects/framer-api-audit` — does not have the GitHub remote
  yet, so it lacks the 09.12.2026 commits until it is connected.

Done on 09.12.2026:

- framer-api 5.2.0 (latest, released 02.12.2026) compared with M2 (5.0.0)
  and M3 (5.1.0). For M2 only typings and new exports changed.
- OpenSpec change `m3-framer-api-5-2` implemented in M3 (15/15 tasks):
  - framer-api ^5.2.0; live smoke on `lenekob-test` is the same as on 5.1.0.
  - l10n: components embedded in CMS formatted text are kept as
    `<framer-component data-id>` tags; `l10n.set` reports
    `missingComponents`. Checked live.
  - New op `analytics.bandwidth` (bandwidth rows + plan quota, topic
    `guide:Bandwidth`). Checked live.
  - Framer errors mapped by framer-api code (e.g. `UNAUTHORIZED` →
    `auth_failed`), connection dropped on `isRetryableError`.
  - Node kind via framer-api type checks.
- Commits on M3 `main` (all pushed): `aed52f6` (framer-api 5.2.0),
  `a9d35ce` (OpenSpec archive), `377b7b8` (skill paths per machine),
  `44de442` (`.gitattributes`, LF everywhere). Both OpenSpec changes
  archived; main specs now in `framer-api-audit/openspec/specs`
  (9 capabilities, 69 requirements). `build-m3-framer-mcp` was archived
  with task 11.1 (parity) open.
- Skills `framer-help`, `framer-add-project`, `framer-tree` no longer
  hard-code `E:`: they list both M3 folders (C: laptop, E: HOMEPC) and
  use the one that exists. Reinstalled for Claude Code and OpenCode.
- `.gitattributes` (`* text=auto eol=lf`): with `core.autocrlf=true`
  git had checked files out as CRLF, which broke `check-skills` on
  `framer-m3` / `framer-m3-dsl` and showed unchanged files as modified.
- `framer-m3` connected on the laptop: Claude Code (user scope, level
  `create`) and OpenCode (level `edit`; old `framer` / `framer-design`
  disabled, backup `~/.config/opencode/opencode.json.bak-m3`).

## Next step

- HOMEPC: add the GitHub remote in `E:/Projects/framer-api-audit`
  (`git remote add origin https://github.com/ozymandi/framer-api-audit.git`,
  `git fetch origin`, `git branch -u origin/main main`), then pull. If
  git then shows unchanged files as modified, run
  `git add --renormalize .` once. Then `node m3/scripts/install-skills.mjs`.
- Restart OpenCode on the laptop so it loads `framer-m3`.
- Still not checked live (from parity task 11.1): writing a redirect
  (needs a paid plan), a successful `design.export_svg` (no vector node on
  `lenekob-test`), branch writes (change the project's branch state).
- When bumping the SDK again, re-run the live smoke test rather than
  trusting `index.d.ts` — server validation is ahead of stable typings.

## Open questions

- None for the client.
- Project registry: the `s4lab` key no longer has access to its project
  (`UNAUTHORIZED`), and `coriolan` is archived in Framer. Replace the key
  or remove the entries (designer's call).
- `lenekob-test` now has a draft locale `uk` (id `qI9NvFWh5`), created for
  the l10n test; the API cannot remove locales, only the Framer UI can.
- This repo: `package-lock.json` has an uncommitted change (npm added
  `"peer": true` to two entries) and `openspec/` is untracked with no
  changes in it. Commit, discard or leave (designer's call).
- `find-dl.mjs` with a plaintext key is no longer in the repo root.

## Phase history

- **Phase 1 (v0.1)** — read-only: projects, status, pages, inspect node,
  screenshot, SVG export, color/text styles, components, fonts.
- **Phase 2 (v0.2)** — token writes: create/update/remove color and text
  styles (hex/rgb parsing, font resolution with Did-you-mean).
- **Phase 3** — page + node CRUD: web/design pages, frames, text nodes,
  generic attributes, remove, duplicate.
- **Phase 4** — agent API: `fd_apply_changes` DSL, two-step publish,
  deployments, branches (paid plan), analytics SQL, component catalog,
  icon sets.

## Foundation reused from M1

- Same HTTP + stdio transport pattern.
- Same single + multi-project config (FRAMER_API_KEY / FRAMER_PROJECTS_FILE).
- Same Bearer auth on HTTP.
- Same conventions: hide ids where slugs/names suffice, tolerate spacing
  in keys (normalize), Did-you-mean suggestions in errors.

## Key references

- Framer Server API intro: <https://www.framer.com/developers/server-api-introduction>
- Reference: <https://www.framer.com/developers/server-api-reference>
- Sibling repo (CMS): <https://github.com/ozymandi/Framer-MCP>
