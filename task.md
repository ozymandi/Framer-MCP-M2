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

**Section library in `dimentia`** (22.12.2026, designer's choices: hero,
menu, cards; neutral frame, Inter, one accent; steps: 1 button + menu, 2 hero,
3 cards, each with the designer's OK):

- Step 1 built from the approved mockup: `Button` (Primary, Secondary, hover)
  and `Menu` (Desktop, Tablet, Phone, Tablet open, Phone open). Links are a
  list of any length; texts, links and colors are parameters.
- Checked in `lenekob-test` (drafts `/m3-lib-sections`, `/lib-menu-test`):
  texts, links and colors set from the site work; M3 switches the menu variant
  for tablet and phone with `design.set_attributes` on the breakpoint's copy
  of the instance (id = breakpoint id + node id), no DSL.
- Checked in a browser on the published test page
  <https://poised-daffodil-837620.framer.app> (`dimentia`, published with the
  designer's OK): the phone menu opens to the full screen, closes by the icon
  and by a tap on a link, scrolls to the section; rows are 56 px and full
  width; the active link gets the accent by itself; no side scroll at 375,
  900 and 1280. The tablet menu opens, closes by
  a tap on a link and scrolls (checked 22.12.2026).
- The bottom button is hidden in the `Tablet open` variant (it doubled the one
  in the bar; designer's decision 22.12.2026), the phone keeps it. Published
  22.12.2026 16:47 UTC with the designer's OK and checked in a browser.
- Fixed parts: the accent of the active and hovered desktop link is set in the
  library (link style), not a parameter; no accent inside the phone panel;
  a logo image has a fixed 160x32 place.
- Rules found, for the next steps and for M3:
  - `dsl.apply` in a new connection does not see a component's variables until
    the component is read (`dsl.serialize`); M3 does this only for pages.
  - Create page breakpoints one per call and set the width in the next call.
    Created together, the phone frame kept a computed width of 1200 and the
    published media rules were wrong. Check `getRect` before publishing.
  - `100vh` works only on a frame inside a variant, not on the variant.
  - Variants copy overrides when created: later changes to the closed variant
    do not reach the open one.
  - Items of a list control take field ids as keys; an anchor is `/#id`, a bare
    `#id` drops the links of the list.
- Step 1 accepted by the designer (22.12.2026).
- Step 2 built from the approved mockup: `Hero center`, `Hero split`,
  `Hero photo`, each with Desktop, Tablet, Phone. Checked by render on the
  draft `/lib-hero-test` in `lenekob-test`: default and custom texts, colors,
  second button off, photo, overlay strength. Accepted by the
  designer (22.12.2026). Checked in a browser on the page `/hero` of
  `dimentia` (published 22.12.2026 16:50 UTC with the designer's OK) at 1280,
  900 and 375: sizes match the mockup, photos load, no side scroll.
  - `Hero split`, Desktop: the content is at most 1200 px wide and centered
    (each column `maxWidth` 568, gap 64; designer's decision 22.12.2026).
    Tablet and Phone have no limit. Published 22.12.2026 16:55 UTC with the
    designer's OK, checked in a browser at 1920, 1280, 900 and 375.
  - Screenshots of a freshly inserted instance came out blank 3 times (also
    for the unchanged `Hero center`), the cause is not known: check in a
    browser before looking for a fault in the component.
  - A new page root has a fixed height of 1080 and crops the page: set its
    height to `fit-content` in a separate call.
- M3 fixes found by the library: OpenSpec change `m3-library-fixes`, 7 of 7
  tasks, archived 22.12.2026, commit `d4596cb`, pushed. Image parameters take a URL or a file;
  parameters are set only after Framer has loaded them (before that it dropped
  them all without an error), unknown names come back as a `warning`;
  `dsl.apply` finds the variables of a component; `design.add_frame` without a
  fill is transparent; the page frame keeps its height. 248 unit tests and 117
  live checks passed. Needs a restart of Claude Code and OpenCode.
- Step 3, cards, built from the mockup approved 22.12.2026: `Card service`
  (Default with hover, No link), `Card project`, `Card article` (Default with
  hover). The width fills the column, no phone or tablet variants. Checked by
  render on the draft `/lib-cards-test` in `lenekob-test` at column widths 352,
  361 and 335: sizes match the mockup, texts, photos, icon and colors are set
  from the site. In a browser (home page of `dimentia`, section Services, grid
  3 / 2 / 1, published 22.12.2026 16:44 UTC with the designer's OK): hover of
  all three (title in the accent, photo 1.04, darker service border) runs
  smoothly and goes back, a click opens the link, no side scroll at 1280, 900
  and 375.
  Accepted by the designer (22.12.2026).
  - The icon is an SVG text parameter (`LibIcon.tsx` in `dimentia`, a mask):
    single-colour icons only, the color is the accent.
  - The service card has parameters `Border` and `Border hover` (color, width
    and style together). A color variable inside `border` draws nothing in
    Framer: the parameter must be of the type "border", which only the classic
    `addVariables` creates, not the DSL. From a site: `$control__border="1px
    solid #3A3E48"` or { borderColor, borderWidth, borderStyle }; the form
    { color, width, style } is silently lost.
  - Photos over about 5 MB show up late or never in M3 screenshots.
- M3 fix after the archive, commit `49de983`, pushed: parameters of an instance placed
  before the connection were not found on a cold connection; M3 now reads the
  node first (`readyControls`). 249 unit tests, canvas live section 37 passed.
- M3 fixes for pages and grids: OpenSpec change `m3-page-and-grid-fixes`, 7 of
  7 tasks, archived 22.12.2026, commit `cd6c10d`, pushed. 254 unit tests and 132 live checks
  passed. Needs a restart of Claude Code and OpenCode.
  - Fresh connections: M3 reads the page through the agent API with its path,
    then the node is found. Before, about one of six connections opened at
    once answered `agent_only`; now 36 of 36 calls passed.
  - The first stack or grid of a new page makes its height `fit-content`.
  - Grid: `rowHeight` (px, equal, fit), `align`, `cellAlign` for an item, no
    empty row in a new grid. Found on the way: Framer stretches a frame or a
    component to its cell and ignores its px size, M3 keeps the size now.
- Temporary ids of `dsl.apply` live as long as the connection: use new
  ones for every component.
- Drafts to remove when not needed: `/m3-lib-sections`, `/lib-menu-test`
  (older builds of the menu), `/lib-hero-test`,
  `/lib-cards-test`, all in `lenekob-test`.

## Next step

- The first set of the section library is ready (button, menu, 3 heroes,
  3 cards), all checked in a browser. The designer
  stopped the library here (22.12.2026): no new sections. No open
  OpenSpec change. Left out, not approved: component
  parameters of the type "border", blank screenshots of fresh instances. Also a trial of the official Framer MCP. Scope of the two changes:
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
