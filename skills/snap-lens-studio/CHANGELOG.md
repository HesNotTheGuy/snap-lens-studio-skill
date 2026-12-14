# Changelog — snap-lens-studio skill

**Stamp:** `2026-12-14.1`

This file is the sync key for anyone who edits the skill. Read it **before** editing. If two
copies disagree on the stamp, stop and merge — do not stack a new lesson on a stale tree.

## Copies

| Location | Role |
|---|---|
| GitHub | `https://github.com/HesNotTheGuy/snap-lens-studio-skill` (public): the reference copy |
| Your agent's skills folder | for example `~/.claude/skills/snap-lens-studio/` |

If you keep the skill in more than one agent's skills folder, update every copy in the same turn,
so each one carries the same stamp as GitHub.

## Before you edit

1. Read the stamp in your copy and the newest tag on GitHub, then `git fetch` and
   compare `main` with `origin/main`: a PR merged on GitHub can land with no stamp bump
   and no tag (PR #1 did, 2026-10-07).
2. If stamps differ, diff the trees and merge before adding work.
3. The lesson you are adding has **one home** (usually a file under `references/`).
   Do not paste it into SKILL.md *and* a reference. SKILL.md only gets a router
   line if agents would otherwise miss the file.

## After you edit

1. Bump the stamp (`YYYY-MM-DD.N`) and add a dated entry below.
2. Write the **same files** to every skills folder you keep.
3. Commit, tag with the stamp (`git tag YYYY-MM-DD.N`), and push `main` **with tags**.
4. Tell the user every copy now shares the new stamp.

## Known drift (do not ignore)

Check `git log origin/main` for the stamp GitHub carries. Any copy on an older stamp must pull
before editing. Current live pin is LS **5.25.1** (30 Nov 2026), and Spectacles (2024) remains **5.15.4**.

## Entries

### 2026-12-14.1 — Run GenAI generators from editor code

- **New section:** `references/genai/README.md` § Run generators from editor code. With Lens Studio
  signed in, `LensStudio:Network`'s `performAuthorizedHttpRequest` reaches the same ML service the
  GenAI panels use, so an agent can create effects, request previews, train and import from
  `ExecuteEditorCode` without anyone clicking through the panel. Covers the call flow, the states to
  poll, the error responses seen, and a download that hung the editor. Measured on 5.25.
- Pointers added from § Open a generator, § The shared flow, and the `SKILL.md` router row.

### 2026-12-12.1 — Enforce the 320×320 icon in the setter

- `SKILL.md` § Verification: a 512×512 icon also comes back invalid (three lenses, Dec 12). The icon-setting step must refuse any file that is not exactly 320×320 instead of relying on memory.

### 2026-12-11.3 — copy-sync wording

- `CHANGELOG.md` § Copies, Before you edit, After you edit: written for any agent's skills folder.
- `SKILL.md` router: changelog row renamed.

### 2026-12-11.2 — wording tidy

- `references/fundamentals-and-workflow.md` § capture: shorter note on where to keep test images.
- `references/world-body-and-tracking.md` § hung objects: tightened the verification note.
- `CHANGELOG.md` § Copies: simplified the GitHub row.

### 2026-12-11.1 — GenAI Suite: one file per generator

- **New `references/genai/`** for Snap's GenAI Suite and Lens Studio AI tools in Lens Studio
  (generating, importing, wiring, settings, performance), each file linking Snap's page for its tool:
  - `README.md`: where each tool lives, a tool picker (live effects, captured photo/video, assets),
    the shared generate → preview → train → import flow, the three weighting syntaxes, prompt forms,
    rate limits, and the Lens+ and no-music rules for the photo and video tools.
  - `chaining.md`: Snap's three chain tutorials condensed, input hooks, Garment Transfer on top,
    known issues, performance.
  - One file per generator: Style Generator, Face Generator, Face Mask Generator, Garment, Selfie
    Attachments, Head Generator, Body Generator, Face Animator, Character Skin Generator, AI Edits,
    AI Portraits, AI Photo Duo, AI Clips, AI Video Transform, Dreams Animated, 3D Asset Generation,
    3D Capture, Texture Generator, Character Animation, Lens Icon Generator, Lens Studio AI.
  - Every tool file ends with a **Known issues** section, written as symptom → cause → fix, for
    tool bugs, broken settings, wrong docs and limits found while building.
- `references/snapml-and-generative-ai.md` Part B is now a pointer to `genai/`; its per-tool facts
  moved there. Face Generator's Advanced preview time is **up to 3 minutes** (doc page re-read 2026-12-11;
  it was listed as 20).
- Pointers to `genai/` in `face-tracking-and-effects.md`, `performance-and-publishing.md`,
  `fundamentals-and-workflow.md` and `interactivity-audio-text-ui-integrations.md`.
- `SKILL.md`: one router row for `genai/README.md`, and GenAI trigger words in the description.

### 2026-12-09.2 — Easy Lens looks can be rebuilt in Lens Studio

- `references/performance-and-publishing.md`: replaced "never go through Lens Studio" and "don't re-check the Lens Studio route". The compiled `.lns` still can't be opened, but the look can be rebuilt natively from Lens Studio AI → GenAI Suite (Garment live try-on, AI Edits, Dreams Animated), which gives a lens you can update from Lens Studio with a preview set at publish. Garment facts are from the Snap docs.

### 2026-12-09.1 — Easy Lens lenses can't be published from Lens Studio

- `references/performance-and-publishing.md` § Publishing & review pipeline: new note. Easy Lens builds are server-side; the download is a compiled `.lns` that Lens Studio can't open, and the Asset Library has no Dreams Morphing block. Publish and update them with the CLI and `--preview`. A blank tile is fixed in My Lenses, not by republishing.

### 2026-12-08.1 — Tags: exactly 8, every time

- `references/performance-and-publishing.md` § Publishing details: the tag line was "max 8", so agents
  handed over 6 or 7. It now says **exactly 8**: Snap blocks a 9th, and fewer than 8 leaves search
  slots empty. Each tag is one word, letters only, 3+ letters. Count the tags before handing them over.

### 2026-12-04.1 — Pre-rendered Lens Previews render as the back camera

- **New troubleshooting line:** `references/fundamentals-and-workflow.md`, under the preview-video entry.
  Snap's pre-rendered Lens Previews (stock clips in the Lens Thumbnail panel) run the Lens as the
  **back** camera, while the Preview panel and `LensPreview` captures run as the **front** camera.
  Logic gated on `CameraFrontEvent` / `CameraBackEvent` shows its back branch in the generated store
  preview. Workaround: disable the switch, generate, re-enable before submitting. Measured on 5.25.1
  (turning the switch off flipped the generated preview to the front-camera look).

### 2026-12-02.1 — Icon must be exactly 320×320

- `references/fundamentals-and-workflow.md` § Lens icons and `SKILL.md` (verification note and
  icon router line): submission rejects any icon that is not exactly 320×320. A 1024×1024
  icon comes back invalid; the same art at 320×320 passes. The old "or larger square,
  then downscale" wording read as if larger was fine; it now says to downscale before installing,
  and to assert the size on all three icon copies.

### 2026-12-01.2 — Headless preview captures, frame feedback, project-root icon + preview

Field notes from scripting Lens Studio 5.25.0 and 5.25.1 over MCP (Nov 2026), on a batch of grade,
ML-world and frame-feedback lenses.
- **New:** `references/fundamentals-and-workflow.md` § *Headless preview from a script*. It has a
  `LensStudio:LensPreview` recipe for still captures and 3 s store videos (720x1280, 30 fps,
  H.264), plus these rules:
  - Use one shared instance and pause it, because ad-hoc instances keep rendering.
  - Send one capture call at a time.
  - Wait for `onLensReset`, then settle frames and run a warm-up capture.
  - Recapture an occasional un-effected frame on its own.
  - Batch in small chunks, and check the output folder after a timeout.
  - `setTimeout` never fires inside `ExecuteEditorCode`.
- **New:** `references/materials-rendering-vfx.md` § *Reading the previous frame*. A frame-feedback
  pattern: a never-cleared Freeze Target RT, a writer material whose alpha is the update mask, and a
  main post effect that samples the history. Plus the trap that a "3D" code-node graph renders black
  as a PostEffectVisual.
- **Refinement:** § *Lens icons*. On 5.25 the icon and store preview load from the project-root
  `icon.png` / `preview.mp4`; without them the next save blanks `iconHash` and `videoPreviewHash`.
  It includes a recipe for restoring both. With the root files present, the hashes survived reopen
  and save.
- SKILL.md: three router lines (root files, headless preview, frame feedback).
- Not measured: `LensPreview.dispose()` (new in 5.25.1).

### 2026-12-01.1 — Lens Studio 5.25.1 patch

- **Pin:** mainline **5.25.1** (released 30 Nov 2026), a patch on 5.25.0. Installed and measured on
  Windows on 2026-12-01 (`App.version` `5.25.1.26112106`). Every "current version" line is updated:
  SKILL.md table, six reference headers, the snapml quick reference, and README. Dated history
  lines (the 5.24.1 → 5.25.0 update, the Camera Kit matrix check) are left as they were.
- **Home:** `references/fundamentals-and-workflow.md`, new "5.25.1" paragraph under Current version.
  - **`LensPreview.autoReload`:** the API page gives only the type. Measured: it defaults to
    `true`, and `isOutOfSyncWithProject` exists next to it. With it off, an ML lens still
    occasionally captured one still frame without its effect (1 of 8 off, 0 of 4 on), so it is
    not a fix for that glitch.
  - **Plugin import rule:** measured. A source outside the project still imports into `/`. A
    destination outside `Assets/` throws `Import destination must be inside an assets directory`.
    A line was also added to the import warning in § Driving Lens Studio over MCP.
  - **MCP token kept across 5.25.0 → 5.25.1:** measured. A pre-update project `.mcp.json` matched
    the post-update token. The "re-copy after every update" wording is softened to "check after
    every update" in SKILL.md and in both fundamentals mentions.
  - **Fixes and changes from the release notes:** licensed music in Preview, the Easy Lens crash at
    sign-in, the asset-compression crash, the corrupted-asset crash, the macOS 2D Editors crash,
    Home state and platform memory, and the SPECS leftover preview video.
- **Licensed-music known issue scoped to 5.25.0** in all three places (SKILL.md, fundamentals,
  interactivity), marked fixed in 5.25.1 per the release notes but not re-measured.
- **New SKILL.md gotcha:** the import-destination error message, with its fix.
- **Cheat sheet:** a 5.25.1 row in `interactivity-audio-text-ui-integrations.md`.
- **`snapml-and-generative-ai.md` § 7:** the Face Generator page was re-read on 2026-12-01. It
  still lists only the Enhanced, Advanced and Original models, so the Animated type's caps and
  training time remain unknown.
- **Not measured:** licensed music in Preview on 5.25.1, the 5.25.1 MCP tool list, and the
  published Minimum Client Version.

### 2026-11-22.1 — Lens Studio 5.25.0, and the docs move to docs.lensstudio.com

- Pin: mainline **5.25.0** (released 16 Nov 2026; verified on lensstudio.com/download 2026-11-22
  and installed on the dev box that day). Spectacles (2024) stays **5.15.4**; 5.25 is the last
  Intel-Mac build. Every per-file version line updated (SKILL.md table, eight reference headers,
  README), found by grepping the claim ("current/latest/mainline" next to any version).
- **Docs moved.** `developers.snap.com/lens-studio/*` 301s to `docs.lensstudio.com` (new tree);
  `ar.snap.com/download` and `/lens-studio-v5` 301 to `lensstudio.com/download`. 306 link
  occurrences rewritten to their final URLs (136 distinct URLs, every target returned 200). Three
  redirects landed on a catch-all or a removed page and were replaced by hand: first-lens publish →
  `publish/submit-and-review/publishing-lens`, built-in AR effects → `get-started/snapchat`, the
  removed `AnimationMixer` API page → `AnimationPlayer`. SKILL.md's "canonical host" bullet
  rewritten (it said hardcode `developers.snap.com`). Spectacles and Camera Kit docs stay on
  `developers.snap.com`.
- **Reversal:** Text2D custom materials **no longer need Batching Enabled** on 5.25 (release
  notes; the docs page dropped the line). The 2026-10-09 rule is kept, scoped to 5.24.x, in
  `materials-rendering-vfx.md`, SKILL.md's router line, fundamentals, interactivity cheat-sheet and
  the performance note. The 5.25 rule is single-pass Text Data graphs (docs).
- **Home:** `references/fundamentals-and-workflow.md` — the 5.25.0 paragraph: headline features,
  redesigned UI (recorded click paths are stale), the **one-way animation-asset conversion**,
  Push to Device via the signed-in account, MSAA 2x/4x with new RTs at 4x, export failing on
  SPIR-V errors, Editor API additions (`LensStudio:LensPreview`, `AssetManager.duplicate`,
  `Text.customMaterial`, RenderTarget `resolutionScale` / `antialiasingQuality`), licensed-music
  known issue, the typings header (Lens API 387 / client 14.31; the published floor is not
  measured), and the semantic typings-diff method (a line diff of 5.25 is ~12,000 lines, 653 of
  them one `getTypeName` change). The device-push steps rewritten for sign-in (pairing page
  re-read 2026-11-22). MCP: `401` on connect right after the update (token rotated, unlike 5.24).
- **Home:** `references/scripting.md` § LS 5.25 typings changes (null-typed returns, `TypeName<T>`
  component tokens, `isNull` type guard, deprecations, `mainPassOverrides` setter, Leaderboard
  `show` / module-level `submitScore`) and § In-viewport authoring (`@runInEditor`,
  `isEditorViewport`, `EditorInteractionProfile`, `requestPersistInput`, `exportRequired: false`).
  Pre-existing error fixed: `isNull` was described as a property; it is a global function.
- **Home:** `references/interactivity-audio-text-ui-integrations.md` — `capitalizationOverride`,
  licensed-music known issue, animation-track deprecations + Timeline plugin, Connected Framework
  open lobbies (rematchmaking removed), `WorldRaycast` note on the Connected-Lenses disabled list,
  Camera Kit matrix re-checked (still 5.18.x, unsupported list unchanged), SPECS 27: kits renamed
  InteractionKit / UIKit 4.0, CameraModule still-capture API removed and replaced, new SnapOS
  modules, SPECS tooling and project changes; 5.25.0 cheat-sheet row.
- **Home:** `references/snapml-and-generative-ai.md` § 7 — AI Edits, Dreams Animated (both
  Lens+-subscriber-only Lenses; 10 previews/hour; no music, Music Lyrics or Face Animator) and
  Animated Face Gen (release notes only; the doc page does not describe it yet).
- **Correction:** `references/performance-and-publishing.md` — the Lens Creator Rewards page scopes
  its excluded lens types (colour filters, beautification, static 2D, frames, copies) to **Top
  Performer Payouts**; it states no type list for Lens+ Payouts. The skill had applied the list to
  all rewards. AI Edits Lenses noted as Lens+-only. Submission limits and rewards rules re-checked,
  unchanged (Platinum subscribers named next to Lens+).
- Smaller: `world-body-and-tracking.md` (`WorldRaycast`, plane classification, SPECS 27 naming),
  `materials-rendering-vfx.md` (MSAA default, Variable Rate Shading, Vector Texture),
  `assets-physics-and-collaboration.md` (Exclude From Parent Compounding with the compounding rule
  from the physics doc, packages, Focus-mode asset sync, forward-only animation format, push via
  sign-in), `face-tracking-and-effects.md` (Face Generator is Snapchat-only per its badge; the
  "lensstudio.snapchat.com redirects to the docs" claim corrected), SKILL.md (router lines for the
  migration, the Text2D reversal, licensed music, MCP 401; the silent-shader section notes the 5.25
  export check; the RAM figure removed from the unconfirmed list).
- Pre-existing contradictions from 2026-10-09 resolved: RAM (150 MB is the limit; 120 MB is the
  Texture Optimization page's texture budget) and "SPECS 27" vs "SPECS / 2026 glasses". The
  hand-gesture count is still open.
- Not measured: opening a 5.24.1 project in 5.25.0, the 5.25 MCP tool list, the published
  Minimum Client Version, whether the editor preview still fails silently on shader errors, and
  `AssetManager.duplicate`'s GUID behaviour.
- Functional test before the push: six developer questions (Text2D ignored on 5.25, device push
  without a Snapcode, AI Edits monetisation, a grade lens and rewards, opening a 5.24.1 project
  with animations, WorldRaycast + `getComponent` typing) answered by an agent restricted to the
  skill; all six correct, and no stale 5.24 rule won. It flagged eleven gaps; fixed: a stale
  Batching Enabled line in a Go-deeper link, the Material / Custom Material label (docs vs notes),
  "migrates silently" vs the 5.25 prompt, the Pair Status wording, Additional Settings vs the
  arrow, "cannot earn" hardened past Snap's "may not be issued", WorldRaycast contract
  (screenPos 0–1 top-left like `getTapPosition()`, result fields, World-mesh requirements,
  Android/ARCore → `hitTestPlanes`), the old docs host in the assets intro, "Snap+" naming,
  leftover "paired device" wording. One re-check round: all resolved.

### 2026-10-09.1 — Lens Studio 5.24.1, and PR #1 brought into the homes

- **PR #1 (`0698b60`, 2026-10-07):** a copy/tone pass on README, SKILL.md and four reference
  headings ("verified the hard way" → "field notes"); no facts changed. It was merged on GitHub
  with no stamp bump or tag, so neither home had it; this stamp carries it into both. It gets no
  tag of its own: a tag names the stamp inside its tree, and that tree still reads `2026-09-11.4`.
- Pin: mainline **5.24.1** (released 7 Oct 2026; verified on ar.snap.com 2026-10-09). Spectacles
  (2024) stays **5.15.4**; the Intel-Mac timeline is unchanged. Every per-file version line
  updated: the SKILL.md table, eight reference headers (two still said 5.23.2 — missed by the
  5.24.0 pass, which said all were done) and README (also still 5.23.2). The SKILL.md Camera Kit
  row now names the matrix's 5.18.x ceiling.
- **Home:** `references/materials-rendering-vfx.md` § Custom Text2D materials — Batching Enabled
  is required on the Shader node (the 5.24.0 preset shipped without it, so every preset-based text
  material was ignored; materials made in 5.24.0 need it ticked by hand); the YAML key; the full
  eight-value pass list (the old six-name list hid decoration outline/shadow); ports; code-node
  accessors.
- **Home:** `references/interactivity-audio-text-ui-integrations.md` § Spectacles — SPECS 27:
  `CursorVisualMode` renumbered (full order listed; compare by name), `createWorldAnchor` now
  declared to return a Promise (found by a typings diff; absent from the release notes and the API
  reference; runtime not tested), batched-shader device fixes. Version cheat-sheet row; Camera Kit
  matrix re-checked (still no rows past 5.18.x) and reconciled with the download page, which lists
  Camera Kit as a platform but defers to the matrix.
- **Home:** `references/fundamentals-and-workflow.md` — the 5.24.1 paragraph (client 14.21 and the
  MCP tool list unchanged), the typings-diff method, and a pitfall: a system-requirements warning
  at launch means no working GPU driver.
- `references/performance-and-publishing.md` — Batching Enabled listed as a toggle to profile, not a
  proven lever (no doc page explains it; the 5.24.1 notes only say batched shaders got cheaper).
- `SKILL.md`: one router line (ignored Custom Text2D material).
- Docs re-checked 2026-10-09: the Custom Text2D page gained its Batching Enabled line; the API
  reference, the Detailed Changelogs page (stops at 5.18), the Camera Kit matrix and the 2D Text
  page were not updated; `developers.snap.com/lens-studio/download/release-notes` now redirects to
  the docs home. All 160 cited URLs resolve.
- Functional test before the push: six developer questions answered by an agent restricted to the
  skill, then graded. It caught the two stale headers above and seven wording gaps (the 14.21
  floor stated as fact in one place, "typings only" readable as a type-only change, no
  CursorVisualMode names, the Camera Kit download page vs the matrix, Leaderboard status after
  5.24.1, Batching Enabled oversold, a heading implying an update fixes existing text materials).
  All fixed before the push. Pre-existing contradictions it also found (the RAM limit stated three
  ways, the hand-gesture count, "SPECS 27" vs "SPECS / 2026 glasses") are left for a separate pass.
- Not measured: opening a 5.24.0 project in 5.24.1.

### 2026-09-11.4 — editor quirks from a five-lens review loop

- **Home:** `references/fundamentals-and-workflow.md` — `PreviewPanelTool` screenshot does not create
  the output directory (reports saved, writes nothing); scene-graphql `setProperty` on a script input
  resets the lens; the persistent store loads late (first run after an open prints `restored false`,
  the next reset `restored true`); Publish does not save the project; the editor lens clock ran ~1 h
  behind the system clock; how to move a project folder safely; clean-quit log signature and MCP
  auto-reconnect after a relaunch.
- `SKILL.md`: one router line.

### 2026-09-11.3 — 5.24 crash rule: never rewrite an open project on disk

- **Home:** `references/fundamentals-and-workflow.md` — two same-session crashes traced to rewriting the
  open project's graph shader on disk and then switching projects; park first, lock-file guard in the
  build, wait for the icon-compression/start print after `openProject` before touching the preview.
  `includeChrome:false` gives real 720x1280 frames in 5.24. The editor persistent store does not survive
  a crash. Injected taps within ~2.7 s of a reset land after the first-run tour stepped. Relaunch +
  ~40 s `Tool not found` window.
- `SKILL.md`: one router line.

### 2026-09-11.2 — what a 5.24 project migration does, MCP after the update

- **Home:** `references/fundamentals-and-workflow.md` — measured 5.23.2 → 5.24.0 migration over MCP:
  no dialog; `.esproj` rewritten with `iconHash` preserved; `//@component` prepended to a legacy JS
  script; packages re-stamped (`clientVersion` 14.21); scene, shader and icon files untouched; LS
  writes `BackUp/<old build>.zip`; lens behaviour identical; **Minimum Client Version 14.21.0** for
  lenses published from 5.24. MCP link survived the update; `ExecuteEditorCode` compiles as
  TypeScript (TS2339 on untyped object literals); screenshot size follows the panel.
- `SKILL.md`: one router line (silent migration + client floor).

### 2026-09-11.1 — Lens Studio 5.24.0 pin + release-note gotchas

- Pin: mainline **5.24.0** (released 10 Sep 2026; verified on ar.snap.com/download and
  ar.snap.com/lens-studio-v5 on 2026-09-11; the Custom Text2D and Connected Framework doc pages
  exist). Spectacles (2024) stays **5.15.4**; the 5.24.0 page's Spectacles line reads "The current
  latest Spectacles Firmware does not support this Lens Studio version". Intel Macs: 5.25 is the
  last Intel build, 5.26+ needs Apple silicon. Every per-file version line updated (SKILL.md table
  + seven references).
- **Home:** `references/fundamentals-and-workflow.md` — 5.24 headline list; the **2D Text blend
  default PremultipliedAlpha → Normal** migration (automatic on project update; other text blend
  modes may shift, so re-check lenses with text); Editor API callback `fetch` removed on
  AssetListService/MusicListService → `fetchAsync`; Leaderboard lenses from 5.24 need Snapchat 14.23.
- **Home:** `references/materials-rendering-vfx.md` — Custom Text2D materials (Text Data node) and
  the blend-default note.
- **Home:** `references/interactivity-audio-text-ui-integrations.md` — Connected Framework pointer
  (5.24 multiplayer matchmaking SDK on Connected Lenses); version cheat-sheet row.
- `references/snapml-and-generative-ai.md` — AI Video Transform + AI Photo Duo GenAI plugins.
- Not yet exercised: nothing in 5.24 was run here; the MCP / Editor API notes still describe 5.23.2
  behaviour until re-measured.

### 2026-09-09.2 — second-camera placeholder path, first-run tour + last-state memory, capture routing

- **Home:** `references/interactivity-audio-text-ui-integrations.md` — Dual Camera placeholder path
  measured: an Image material bound to the Reverse Camera Texture draws **empty** in the editor (the
  provider swap never reaches the binding); bind the package's Mock under `isEditor()`. First-run
  tour pattern (auto-advance until the first tap, hint showing, never save during the tour) and
  "remember the last state, not only settings" (restore verified after a lens reset).
- **Home:** `references/materials-rendering-vfx.md` — `MaskingComponent` circle: pixel-square rect,
  `cornerRadius` = half its size (the only property the Editor API exposes); animate a hole from script.
- **Home:** `references/fundamentals-and-workflow.md` — content under a UI camera that must be in
  the snap: `renderTarget` = main Render Target, `renderOrder` after the post-effect camera.
- `SKILL.md`: two router lines (second-camera feed; the two review asks for tap-cycled/timed lenses,
  plus: a timed effect must end on a look worth keeping).
- Still untested: the real reverse feed on a phone in the masked-placeholder design.

### 2026-09-09.1 — six-lens batch: three silent code-node deaths, verification harness, Dual Camera

- **Home:** `references/materials-rendering-vfx.md` — three dead-pass signatures with their
  fixes: missing `output_vec4 result;` (white frame, `Port_FinalColor…` props), reserved word
  `cast` (`["mainColor"]`), and **NaN from a stale texture parameter mixed at weight 0** (healthy
  props, nothing drawn). Diagnose-by-painting method. `pow(neg)` / reversed `smoothstep`.
- **Home:** `references/fundamentals-and-workflow.md` — `includeChrome:false` screenshots can be
  white stubs; ~1.2 s tap-to-capture latency; `holdProgress` / `debugOpen` debug inputs set via
  `scene-graphql setProperty` for exact frames; `getTapPosition()` y-down vs `screenUV` y-up.
- **Home:** `references/interactivity-audio-text-ui-integrations.md` — Dual Camera component,
  source-verified: provider swap inside the Reverse Camera Texture asset, `isSupported`
  semantics, MediaPicker default; **a code node cannot sample that texture in preview (NaN)** —
  use the placeholder path.
- `SKILL.md`: two router lines in cross-cutting gotchas.
- Not a lesson: helper functions before `main()` were inlined during the hunt; they were not the
  cause and remain untested either way.

### 2026-09-07.1 — docs re-verification + review fixes

- Snap docs re-checked 2026-09-07: 5.23.2 still current (no 5.24); Spectacles (2024)
  still 5.15.4; Camera Kit matrix unchanged and **still tops out at LS 5.18.x**;
  Bitmoji badge unchanged; submission thresholds unchanged.
- **Home:** `references/performance-and-publishing.md` — Lens Creator Rewards: the two
  programmes, permanent one-way enrolment, and Snap's **ineligible lens types**
  (basic filters, beautification tools, static 2D images, frames, copies); growth
  hacks named as an explicit rejection reason; the 320×320 icon hedge rewritten.
- **Home:** `references/fundamentals-and-workflow.md` — the MCP token **rotates on
  server restart inside LS** and `.mcp.json` is written to the open project's
  directory; three-way triage for `401` / `Tool not found` / no tools. SVG Text
  corrected to **5.23.1** (5.23.2 is bug fixes only). Stale "5.22" template hedge
  dropped.
- **Home:** `references/interactivity-audio-text-ui-integrations.md` — the Camera Kit
  matrix has no rows for 5.19–5.23 (author Camera Kit Lenses on ≤ 5.18.x); all LTS
  windows closed.
- `SKILL.md`: 320×320 removed from the "unconfirmed" list (it is LS's default icon
  size and the recipe is verified at it); router line for the MCP triage; the
  "contra the note above" hot-reload bullet reworded — it agreed with the bullet it
  argued with.
- `references/face-tracking-and-effects.md`: duplicate "expression weights zero"
  pitfall removed.
- Tags: `2026-09-05.1` applied retroactively to the union commit; this stamp tagged
  on its own commit; `main` pushed with tags.
- **Open, not done:** SKILL.md (~440 lines) still carries five full lesson blocks
  that the one-home rule says belong in `references/` — the materials reference even
  points back to SKILL.md for the shader-failure table. Moving them is a separate
  pass.

### 2026-09-05.1 — union merge + 5.23.2 pin

- Union of two diverged copies of the skill (not a wholesale overwrite of either).
- Kept editor/MCP lessons: `setEmptyProject`+`openProject` hard-crash,
  320×320 `iconHash` recipe, no `importExternalFile` of in-project paths,
  GLSL-string hot-reload vs structural graph breakage.
- Kept product/API lessons: Camera Kit Bitmoji = limited (not unavailable),
  Ray Tracing iOS yes / Android no, `Head.onLandmarksUpdate`, `TurnOnEvent`
  deprecated, silent-shader detector, dead-control tests, testing traps.
- Version pin: mainline **5.23.2** (17 Aug 2026). Spectacles (2024) **5.15.4**.
- Release-notes surface is [ar.snap.com/download](https://ar.snap.com/download);
  `developers.snap.com/lens-studio/download/release-notes` does not carry the
  current version.
- Hand Mesh (LS 5.23) noted in `references/world-body-and-tracking.md`.
- Hung-object lesson kept in world-body + SKILL.md testing traps.

### 2026-08-27.1 — hung objects are not UV boxes

- **Home:** `references/world-body-and-tracking.md` (best practice + pitfall).
- **Also:** testing trap on Idle Person 1–6.

### 2026-08-27.2 — split audit (no merge)

- File-by-file diff of the two diverged copies. Merge completed in `2026-09-05.1`.
