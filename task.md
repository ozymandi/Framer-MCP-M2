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

## Status (2026-12-22)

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
  disabled, backup `~/.config/opencode/opencode.json.bak-m3`). After the
  restart the OpenCode log shows `framer-m3` connected with 3 tools and
  no M1/M2 servers.

Done on 22.12.2026 (research and live tests only; no code changed, nothing
published, no form submitted):

**framer-api 5.2.1** (17.12.2026; M3 is on 5.2.0), found by diffing the
packages, the official changelog does not mention it:

- `agent.applyChanges`, `readProject`, `getSystemPrompt`, `getContext` are
  `@deprecated`: "Will be removed soon. Switch to the Framer MCP instead".
  No date. In M3 this hits `dsl.apply`, `dsl.read_project`, `dsl.context`
  and the `dsl:*` / `guide:*` topics. CMS, `design.*`, publishing, branches,
  analytics, redirects, l10n and the other `dsl.*` ops are not marked.
- New error code `PROJECT_VIEW_ONLY`; `listLocalizationGroups` is stable.
- Official Framer MCP: `https://mcp.framer.com/mcp`, only OAuth is
  documented (no project key); its tool list is not published. Not tried.
- Server API is free only during beta; per-use pricing is expected.

**Component library in a separate project.** New project `dimentia` added to
the M3 registry (`lenekob-test` inserts from it by `insertURL`):

- Works without DSL: insertion, variants (by id and by name), text and color
  parameters, a color taken from the library's color style.
- Colors can be lost: 4 of 8 `interactive-space` components (`Menu Link`,
  `Card V2`, `Button`, `Service Menu Item`) have `var(--token-…)` without a
  fallback in their module, so the color is empty in another project. The
  cause is unknown; check the module of every library component.
- Forms do not fit a library: the submit address
  (`api.framer.com/forms/v1/forms/<id>/submit`) is fixed in the library
  module, so entries would most likely go to the library project (read from
  the code, not tested by sending). No way to override it on the site found.
- `dsl.make_component_local` gives the form its own address, but
  `formSubmitButtonId` is lost and setting it again fails with a Framer
  internal error (tried twice). Linking by hand in the editor not checked.

**M3 defects found:**

- `dsl.apply` fails with "Cannot read properties of null (reading
  'variables')" when one call creates a component and a variable in it: M3
  reads the scope before it exists. Workaround: two calls.
- `design.set_attributes` drops unknown argument names and still reports
  success (`changed: []`), e.g. `attributes` instead of `friendly`.
- `design.list_components` right after an edit can return the `insertURL` of
  the previous build.
- In a new connection `design.add_component_instance` returned `agent_only`
  for a frame on `/m3-library-test`; it worked in the connection that had
  created the page.

**M3 change `m3-framer-api-5-2-1`** (OpenSpec in `framer-api-audit`, plan
approved 22.12.2026): done, 17 of 17 tasks, archived as
`2026-12-22-m3-framer-api-5-2-1`; main specs now hold 74 requirements.

- framer-api 5.2.1; 199 unit tests and 82 live checks pass.
- DSL prompt and all 22 guides saved to `m3/.cache` on the laptop
  (`npm run save-reference -- <alias>`); served with `cached: <date>` when
  Framer stops answering.
- Fixed: unknown args are refused, `view_only` error, component and its
  variables in one `dsl.apply`, `insertURL` note. Found on the way and
  fixed: `padding: { vertical, horizontal }` was sent to Framer as 0.
- `agent_only` in a new connection: M3 now also reads the page's children
  and retries. The failure could not be reproduced on demand (seen twice,
  cured once by that step); 5.1 closed on these terms by the designer.
- Claude Code (`create`) and OpenCode (`edit`) both run the new build after a
  restart.

**M3 change `m3-vulcan-canvas`** (22.12.2026): done, 17 of 17 tasks, archived as
`2026-12-22-m3-vulcan-canvas`; main specs now hold 83 requirements. 238 unit tests and 110 live checks pass.

- Native vectors are not possible: `addSVG` fails on Framer's server for any
  markup. Designer's decision: one code component, `M3Svg.tsx`, added to a
  project on the first `design.add_svg`; `design.set_svg` replaces the markup.
- New: exact position, background image, gradient, border and font in
  `design.*`; uploads and SVG from disk; `design.screenshot` with `saveTo`.
  Local files only in folders listed in `M3_FILES_DIRS` (none by default).
- Trial poster built without the DSL: draft `/skull-poster` in
  `lenekob-test`, accepted by the designer. `vulcan` skill:
  `references/framer.md` updated from it.
- Fonts for the trial poster (Roc Grotesk and Helvetica Neue are not in
  Framer's catalog), chosen by the designer as live text:
  Zalando Sans Expanded 900 for the title (width -2.2 %), Switzer 600 for
  small text (+0.2 %). Sheet: `skull-poster/_work/framer_fonts.png`.
- Fonts cannot be uploaded to Framer through the API (only in the editor),
  and custom fonts are not visible to the classic API. Adobe Fonts files may
  not be uploaded to a site builder (per Adobe's FAQ as quoted by search; the
  page itself was not opened): only Adobe's embed code.
- Claude Code has `M3_FILES_DIRS=C:/Projects/Flow/projects` (designer's OK);
  OpenCode has no file access.
- Possible M3 fixes seen on the poster (not approved): a new frame should be
  transparent by default; setting a layout resets the height of the page's
  root frame.

## Next step

- No open OpenSpec change. Candidates: the two M3 fixes above, the section
  library (needs the designer to choose sections; urgent while the DSL
  works), a trial of the official Framer MCP. Scope of the two changes:
  1. `m3-framer-api-5-2-1`: see above. Reading l10n group by group was
     dropped: `l10n.groups` counts all groups anyway.
  2. `m3-vulcan-canvas`: SVG insertion (`addSVG`, check live first, it takes
     no parent), upload from disk, exact position / image fill / gradient /
     border / font, screenshot to a file. Then `references/framer.md` in the
     existing `vulcan` skill (one skill, no copy in M3) and a trial poster on
     `lenekob-test`.
- Suggested direction: add nothing new on top of the DSL; put reusable
  sections (hero, cards, menus, buttons) into the library while the DSL
  works; build forms per site or keep them in a site template (copying a
  template with a form is not checked); use the official MCP for the rest.
- Fallback plan, not started: our own Framer plugin in the open editor,
  bridged to the MCP the way Haron works in Figma.
  - Gives: independence from the Server API and its future price, access to
    the current selection, no key per project.
  - Does not give: a DSL replacement (the Plugin API and the Server API share
    most classic methods, so variants, forms and overlays most likely stay
    out of reach) or background work (the editor must be open).
  - Check first, small test: whether a Framer plugin may connect to a local
    server on this computer. Without that the idea does not work.
  - Start it if the Server API price does not suit us, or if work on the
    selection inside the editor is needed.
- HOMEPC, while the Framer methods still work: after pulling M3, build it and
  run `npm run save-reference -- <alias>` (the copy is local per machine).
- HOMEPC: add the GitHub remote in `E:/Projects/framer-api-audit`
  (`git remote add origin https://github.com/ozymandi/framer-api-audit.git`,
  `git fetch origin`, `git branch -u origin/main main`), then pull. If
  git then shows unchanged files as modified, run
  `git add --renormalize .` once. Then `node m3/scripts/install-skills.mjs`.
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
- Test leftovers to keep or delete (designer's call): in `lenekob-test` the
  draft page `/m3-library-test` and the local component `Lib Form`; in
  `dimentia` the components `Lib Submit`, `Lib Badge`, `Lib Form` and the
  color style `Brand`.
- The `dimentia` key was pasted into a chat whose history `claude-sync` may
  sync; reissue it if that is not wanted.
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
