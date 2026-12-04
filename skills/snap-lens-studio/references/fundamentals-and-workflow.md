# Lens Studio Fundamentals & Project Workflow

Lens Studio is Snap's free desktop authoring tool (Windows/macOS) for building **real-time AR experiences** — called **Lenses** — that run in Snapchat, on Spectacles, and (via Camera Kit) inside third-party mobile/web apps. It is not a "Filter" tool: Filters are static 2D overlays made on the web, while Lenses are code-driven AR with face/body/hand/world tracking, 3D, physics, and machine learning. This file orients you to what Lens Studio can do, its core architecture (SceneObjects + Components, cameras, render targets), and the full idea→published-Lens workflow. Getting the mental model right here — especially the entity/component composition model and the camera/render-target system — is what keeps everything downstream from breaking. ([overview](https://docs.lensstudio.com/get-started/start-here/lens-studio-overview), [home](https://docs.lensstudio.com/get-started/snapchat))

## What is possible

Lens Studio covers AR tracking (face/body/hand/world), animation, audio, physics, scripting (JavaScript/TypeScript), **SnapML** (custom ML models), UI, Bitmoji/avatars, generative AI, and an **Asset Library** of reusable prebuilt assets. You publish to Snapchat as **Face Lenses** (front camera) or **World Lenses** (rear camera), or deploy through **Camera Kit** into your own apps. ([overview](https://docs.lensstudio.com/get-started/start-here/lens-studio-overview))

**Current version: Lens Studio 5.25.1** (released 2026-11-30), a patch on **5.25.0** (released 2026-11-16). Release notes are on [lensstudio.com/download](https://lensstudio.com/download); `ar.snap.com/download` and `ar.snap.com/lens-studio-v5` 301 there. It builds Lenses for Snapchat, SPECS 27 and Camera Kit. Spectacles (2024) stays on 5.15.x, and 5.25 is the last Intel-Mac build (5.26+ needs Apple silicon; 5.25 keeps running on Intel Macs).

**5.25.1 (2026-11-30), a patch.** Measured items were tested on Windows on 2026-12-01 (`App.version` `5.25.1.26112106`).
- **New: `LensPreview.autoReload`.** A plugin preview can skip automatic reloads and apply project changes only on `refresh()` ([API](https://docs.lensstudio.com/api/editor-scripting/LensStudio_LensPreview.LensPreview#autoreload)). The API page gives only the type (`boolean`). Measured: it **defaults to `true`**, and a read-only **`isOutOfSyncWithProject`** sits next to it. Turning `autoReload` off did **not** stop an ML lens from occasionally capturing one frame without its effect in a batch of still-image captures (seen once in 8 captures with it off, 0 in 4 with it on). That glitch is intermittent either way, so keep the default and recapture the odd frame on its own.
- **Changed: plugins can no longer import files to locations outside the project's asset folders.** Measured: `assetManager.importExternalFileAsync(<file outside the project>, new Editor.Path('/'), …)` still works. The rule limits the **destination**, not the source. A destination that resolves outside `Assets/` throws `Import destination must be inside an assets directory`.
- **MCP across the update:** the bearer token was **kept** from 5.25.0 to 5.25.1. A project's `.mcp.json` written before the update held the same token afterwards. It did rotate on the 5.24.1 → 5.25.0 update, so check rather than assume.
- **Fixed:**
  - Licensed music plays in Preview while signed in, which fixes the 5.25.0 known issue below. Not re-measured here.
  - Easy Lens no longer crashes right after sign-in.
  - Automatic asset compression no longer crashes.
  - Opening a project that contains corrupted asset files no longer crashes.
  - macOS: selecting a Face Stretch, Face Liquify or Screen Transform object no longer crashes while the 2D Editors panel is open.
  - Home resets its state when you return to it.
  - SPECS: a leftover preview video no longer blocks Push to Device and publishing.
- **Changed: on first launch, Home opens a Snapchat project again**, and it remembers the platform you picked between launches.

**5.25.0 (2026-11-16).**
- **Headline 5.25 for Snapchat Lenses:** three GenAI tools — **AI Edits** (Lens+ subscribers only), **Animated Face Gen** and **Dreams Animated** (see `snapml-and-generative-ai.md`); a **Timeline plugin** (install from Asset Library → Plugins, then **Window > Timeline**) that puts objects, materials, VFX, animation clips, sound and video on one scrubbable clock; **in-viewport authoring** (`@runInEditor` scripts run in the Scene Editor; see `scripting.md`); a **Vector Texture** asset that bakes an SVG into a compressed texture you can drop on an Image; a custom-material field on Text components (the notes call it **Custom Material**, the docs page **Material** — see `materials-rendering-vfx.md`); physics **Exclude From Parent Compounding**; Scene Hierarchy filters for prefab instances; Screen Regions that move with the simulated keyboard; background preview with no visible Preview panel; shortcuts **P** (Pan tool) and **Ctrl/Cmd+U** (Find Usage); opt-in **Focus mode** asset syncing (file-system assets sync only when you return to Lens Studio); packages that carry preview media and a **Core Packages** section in the Asset Browser `+` menu; open lobbies in the Connected Framework.
- **Redesigned UI:** four colour schemes in Preferences (Classic is the default), title bar and main toolbar merged, Home opens on the Snapchat or SPECS page by project platform, one searchable preview **source picker**, a reorganised Scene Editor toolbar. Click paths and screen coordinates recorded on 5.24 are stale.
- **Changes that touch existing projects:** (1) **animation assets** move to a compact keyframe format — opening an older project that has them prompts a project update, and **afterwards it no longer opens in earlier Lens Studio versions**, so zip it first; (2) **Push to Device goes through the signed-in account** and Snapcode pairing is removed (see step 4 below); (3) Text2D custom materials **no longer need Batching Enabled**; (4) the MSAA picker offers **2x / 4x** instead of Low…Ultra, and **new Render Targets default to 4x**; (5) **export fails when SPIR-V shader compilation fails** instead of producing a broken Lens; (6) Window > Editors has one **Curve Editor** entry.
- **Editor API additions:** `Editor.Assets.VideoTexture` `autoPlay` / `volume`; `AssetManager.duplicate` (untested here — whether it reassigns GUIDs, unlike the broken `asset-graphql duplicateAsset`, is unknown); `Scene.physicsRootWorldSettings`; RenderTarget `resolutionScale` / `antialiasingQuality`; `Text.customMaterial`; **`LensStudio:LensPreview`** (run a Lens preview from a plugin with no Preview panel); `LensStudio:ConnectedLensMonitor`.
- **Known issue (5.25.0; fixed in 5.25.1 per its release notes):** licensed music may not play in the Preview panel while you are signed in, and lyrics/beat events do not fire (e.g. the "Music Lyrics and Beats" template). Published Lenses are fine. On 5.25.0, sign out and reopen the project to test music in Preview.
- **Client floor and scripting API:** the bundled `StudioLib.d.ts` header moved from Lens API 377 / Client 14.21 to **Lens API 387 / Client 14.31**. On 5.24 that header matched the measured **Minimum Client Version**, so expect lenses published from 5.25 to need **Snapchat 14.31+** — not yet measured; read the build config after the first publish. The scripting changes (null-typed returns, typed component tokens, deprecations) are in `scripting.md` § 5.25 typings changes.
- **MCP after the update (2026-11-22):** the client got `401` on connect right after the update — the token had **rotated** (most likely the update itself; the 5.24 update had kept it). Re-copy it via **Copy MCP Config**. The tool list has not been re-checked under 5.25, and a 5.24.1 → 5.25.0 project migration has not been measured.

**Preceding: Lens Studio 5.24.1** (released 2026-10-07), a patch on **5.24.0** (released 2026-09-10); what the patch changes is the next paragraph. Headline **5.24**: **Connected Framework** (a multiplayer matchmaking SDK on top of Connected Lenses) with Multiplayer Starter and Game templates and a **Game Manager** state machine; **Game Suite 2.0**; a **Physics 2D** starter template and package (Bitmoji ragdolls, vehicles, pinball); **AI Video Transform** and **AI Photo Duo** GenAI plugins; **SPECS Account** sign-in for SPECS 27 projects (SPECS and Snapchat accounts stay signed in side by side); **Custom 2D Text materials**. ⚠️ **Change that touches existing lenses: the default blend mode for 2D Text moved from PremultipliedAlpha to Normal.** Opening a project in 5.24 rewrites text components set to PremultipliedAlpha to Normal automatically; text on any *other* blend mode is left alone and Snap says it "may experience visual changes" — re-check every lens with text after the project update. Editor API: the callback `fetch(request, onSuccess, onFailure)` on `AssetListService` / `MusicListService` is removed (it could crash on shutdown); use `fetchAsync(request)` (to be renamed `fetch` later). Known issue: Leaderboard lenses published from 5.24 need Snapchat 14.23 (they error on 14.21 and 14.22). Intel Macs: 5.25 is the last Intel build; 5.26+ requires Apple silicon. Glasses: the 5.24.0 download page's Spectacles line reads "The current latest Spectacles Firmware does not support this Lens Studio version" (2026-09-11), and the notes say the SPECS content is for SPECS 27, not Spectacles (2024).

**5.24.1 (2026-10-07), a patch.** It fixes the **Text2D material preset**, whose materials were ignored in 5.24.0 because Batching Enabled was off; on 5.24.x, text materials already made from it in 5.24.0 still need that box ticked by hand (5.25 dropped the requirement; see `materials-rendering-vfx.md` § Custom Text2D materials) and a launch crash on Windows machines with no working GPU driver (now a system-requirements warning; see Common pitfalls). Per the notes, shaders with **Batching Enabled** now use much less CPU per frame. The SPECS 27 changes (`CursorVisualMode` renumbered, batched shaders fixed on device, and `createWorldAnchor` now declared to return a Promise, which is in the typings but not the notes) are in `interactivity-audio-text-ui-integrations.md` § Spectacles. Unchanged, checked 2026-10-09: the bundled `StudioLib.d.ts` header still reads Lens API 377 / Client 14.21, so the 14.21 floor measured on 5.24.0 should hold (a 5.24.0 → 5.24.1 project migration has not been measured); the MCP server exposes the same 40 tools as under 5.24.0; the Spectacles line and the Intel-Mac timeline are as above. The 5.24.0 known issue (Leaderboard lenses need Snapchat 14.23) is not mentioned in the 5.24.1 notes, so assume it still applies. **To see what a release really changed in the scripting API, diff the typings:** a project saved under the old build keeps `Cache/StudioLib/StudioLib.d.ts`, and the new build ships `ModelResources.bundle/ProjectTemplates/Default/Cache/StudioLib/StudioLib.d.ts` in its install directory (Windows layout; the macOS app bundle was not checked). The 5.24.0 → 5.24.1 diff is exactly two API changes, one of them missing from the release notes. A plain line diff stops working for larger releases: 5.24.1 → 5.25.0 is ~12,000 diff lines, 653 of them one mechanical change (`getTypeName(): string` → `TypeName<T>` on every class). Compare per-class member signatures instead (parse each `declare class` / `namespace` / `enum` scope, then list added, removed, signature-changed and newly `@deprecated` members); that reduced 5.25 to 26 removals, 13 deprecations, ~50 real signature changes and 155 additions.

**Measured: opening a 5.23.2 project in 5.24.0 (2026-09-11).** `model.openProject()` over MCP migrated it with no dialog. What it wrote: the `.esproj` (`studioVersion` → 5.24, **`iconHash` preserved**), a `//@component` line prepended to the legacy JS script (keep it in your source copy, or a rebuild from source strips it again), and every package in `Packages/` re-stamped (`package.native`: minor/patch/build, `UpdateCheckpoint` 102 → 107, `coreVersion` 372 → 377, `clientVersion` 14.16 → 14.21). Untouched: `Scene.scene`, the graph shader, the icon files. It also wrote its own `BackUp/5.23.2.26081320.zip` (83 entries) inside the project. The lens, its first-run tour, its taps and its persistent-store restore behaved identically afterwards. The build config reports **Minimum Client Version 14.21.0**, so lenses published from 5.24 need Snapchat 14.21 or newer. Zip the project yourself before opening it in a new version regardless; a lens folder is rarely under version control.

**Earlier: Lens Studio 5.23.2** (released 2026-08-17; 5.23.0 on 2026-07-28). The 5.23 line is framed around **SPECS 27**, so check the Spectacles firmware note before updating if you ship to glasses. Headline **5.23** additions: 3D Hand Mesh; Custom Texture Tracking for hands; **SVG import → Vector Composite** assets and **SVG Text** (5.23.1, per-run weight/italic/letter-spacing/horizontal alignment; 5.23.2 is bug fixes only); Variable Fonts; Vertex Snapping (hold `V`) and 3D Grid Snapping (`G`); Mix To Snap on Video Texture; CRISP compression for Gaussian Splatting (~14x smaller); Copy/Paste Component Properties; a **Script Update Order** panel. Preceding 5.22 additions ([versioned release notes](https://lensstudio.com/download)):
- **CLAD (Closed Loop Agentic Development)** — an agentic framework that can "one-shot an entire Lens" or invoke individual skills/agents to prototype, iterate, test, debug, move preview panels, check runtime state, optimize, and write Editor/Plugin code.
- **Binary graph files auto-convert to a new YAML format** on project load/import in 5.22+ (text-editable by external editors or AI); old binary graph-editor formats are deprecated.
- **Live JavaScript debugging** with breakpoints (experimental) — supported clients per the 5.22 notes: "VS Code built-in debugger, Cursor built-in debugger, or Any other VS Code fork" — **5.23 adds IntelliJ and WebStorm**, console forwarding, and editing variables while paused; scoped to SPECS contexts (SPECS 27 device, "No Simulation" and "Horizontal" preview panels). Plus **LEAF (Lens Evaluation & Automation Framework)** — a TypeScript integration-testing framework for SPECS Lenses: write test scenarios that simulate user actions, then assert against live scene state (see `assets-physics-and-collaboration.md`). ([v5 page](https://lensstudio.com/download))
- **Particle Orient Node** (VFX/particle system) consolidates Billboard, Velocity Align, and Look At in one node, plus an Advanced mode for custom forward/up axes and a Rotation Angle input.

> **Spectacles (2024) version pin — critical gotcha, and Snap's own pages will mislead you.** To develop for Spectacles (2024) use the pinned **Lens Studio 5.15.x line** (currently **5.15.4**), *not* the 5.2x mainline: "Lens Studio 5.15.x is the last anticipated Lens Studio update series for Spectacles (2024) and should be used for all subsequent Spectacles releases until further notice."
>
> ⚠️ **The trap:** the Spectacles setup docs are headed **"Download latest Lens Studio"** and name no version — follow that literally and you land on 5.2x, which the 2024 hardware does not run. The pin is stated on the *download* surface, not the *docs* surface. Verified 2026-08-10 on what was then `ar.snap.com/download` (now [lensstudio.com/download](https://lensstudio.com/download); the 5.25.0 page carries the same banner, re-checked 2026-11-22, and its Spectacles compatibility table still ends at "LS 5.15+ | 5.64.396+"), which carries "The following is for SPECS 27, and not Spectacles (2024). Spectacles (2024) users should continue using Lens Studio 5.15.xx," and lists 5.23.2's Supported Platforms as **Snapchat / SPECS 27 / Camera Kit** — Spectacles (2024) is absent. [ar.snap.com/spectacles](https://ar.snap.com/spectacles) separately serves 5.15.4 with Supported Platforms **Snapchat / Spectacles (2024) / Camera Kit**.
>
> Framework docs saying "Lens Studio v5.15 or later" are stating a **floor, not a ceiling** — the only compatibility chart in the Spectacles docs tops out at v5.15. Before upgrading past 5.15.x, confirm on [ar.snap.com/spectacles](https://ar.snap.com/spectacles) that Snap names a newer build for this device. ([compatibility](https://support.spectacles.com/hc/en-us/articles/27749036143380-Compatibility))

## Terminology (do NOT conflate)

- **Filters** = static/simple **2D overlays** on a Snap (frames, color, stickers, timestamp/temp/speed, Geofilters). No AR, no tracking, no code. Made on the web at create.snapchat.com, not in Lens Studio. On-Demand Geofilters were **discontinued in 2023** (submissions/support ended 2023-02-10; delivery stopped 2023-03-31). Never call Lens Studio a "Filter" tool. ([help](https://help.snapchat.com/hc/en-us/articles/7012334010772))
- **Lenses** = real-time **AR** built in Lens Studio; split into **Face Lenses** (front camera) and **World Lenses** (rear camera).
- **Spectacles Lenses** = a distinct target authored in Lens Studio with its own SDK (**Spectacles Interaction Kit / SIK**, **Sync Kit / Connected Lenses**, 6DoF) and the LS 5.15.x pin. On SPECS 27 in LS 5.25, SIK and Spectacles UI Kit are renamed **InteractionKit** and **UIKit 4.0** (see `interactivity-audio-text-ui-integrations.md` § Spectacles).

## Key components, assets & APIs

**Editor panels** (dockable; reset via **Window > Default Layout**; open any via the **Window** menu). Core: **Scene** (3D viewport), **Scene Hierarchy** (SceneObject tree; drag to reparent; per-object enable checkboxes; add via `+`), **Inspector** (add/edit/remove Components; Transform always present), **Asset Browser** (all project assets; the older "Resources" name is legacy), **Asset Library** (searchable prebuilt assets to drag in), **Preview**, **Logger** (open via **Window → Utilities → Logger**; log with `print('msg')`), plus component-specific editors (2D, Material, VFX, visual-scripting graphs). ([panels](https://docs.lensstudio.com/develop/foundation/lens-studio-workflow/lens-studio-interface/panels), [debugging](https://docs.lensstudio.com/develop/foundation/scripting/debugging))

**SceneObject + Component model.** Lens Studio uses a **composition (entity/component) model** familiar to Unity devs. ([SceneObject API](https://docs.lensstudio.com/api/lens-scripting/SceneObject))
- A **SceneObject** is a node in the hierarchy. It always holds a **Transform** and may hold zero or more Components and child SceneObjects. Key scripting properties: `enabled` (bool), `name` (string), `layer` (LayerSet — determines which Camera renders it). Key methods: `getComponent(type)`, `getComponents(type)`, `createComponent(typeName)`, `getChild(i)`, `getChildrenCount()`, `getParent()`, `getTransform()`, `destroy()`, `copySceneObject()` (shallow) / `copyWholeHierarchy()` (deep). A script reaches its own object via `script.getSceneObject()`. ⚠️ **Deprecated on SceneObject — do not use:** `getComponentCount()`, `getAllComponents()`, `getComponentByIndex()`, `getFirstComponent()`, `getRenderLayer()`/`setRenderLayer()` (use the `layer` property), and the misspelled `isEnabledInHiearchy` (use `isEnabledInHierarchy`).
- **Limits (verified):** global cap of **100,000 SceneObjects**; no limit on children per object, but hierarchy depth cannot exceed **256 levels**.
- A **Component** attaches behavior/visualization to a SceneObject. Base props `enabled`, `sceneObject`; methods `getSceneObject()`, `getTransform()`, `destroy()`. In scripting, access components by **exact type string**, e.g. `sceneObject.getComponent('Component.RenderMeshVisual')`, `'Component.ScriptComponent'`, `'Physics.BodyComponent'`. Prefer the real `Component.*` / `Physics.*` names from the API reference — e.g. the physics body is `Physics.BodyComponent` (not "PhysicsBody"), mesh visuals are `Component.RenderMeshVisual` / `Component.MaterialMeshVisual`. Always confirm a component's exact type string before hardcoding it. ([Component API](https://docs.lensstudio.com/api/lens-scripting/Component), [accessing components](https://docs.lensstudio.com/develop/foundation/scripting/accessing-components))

**Cameras.** The **Camera component** renders the scene using one of two projection types ([camera](https://docs.lensstudio.com/develop/foundation/lens-studio-workflow/scene-set-up/camera)):
- **Perspective** — realistic depth; uses **Field of View** (Perspective only); has a **Device** property (**None / Physical Aspect / Physical Fov / All Physical**) to match the real device camera. Use for 3D content.
- **Orthographic** — no perspective distortion; uses a **Size** property (viewing-box height) instead of FOV. Standard for 2D Screen Image / Screen Text / UI; the Overlay Camera preset is orthographic.

Key Camera properties: **Layers** (a camera renders only objects whose `layer` is in its set), **Render Target**, **Render Order** ("The lower the Render Order, the earlier that this camera's output texture will be added to the Render Target" — i.e. lower renders first), **Mask Texture**, **Depth Mode**, **Near/Far**, **Clear Color**, **Clear Depth**.

**Render Targets:** **Live Target** (what the user sees live), **Capture Target** (recorded snap output), **Overlay Target** — "the only Render Target that renders at the device's native display resolution" and "Overlay Target can not be added to the final captured Snap." Multiple cameras can share one Render Target for perf, or chain (feed one camera's Render Target as another's input texture). Typical setup: a perspective camera for 3D + an orthographic camera for UI.

**Scenes, Scene Manager & Prefabs.** A **Scene is fundamentally an Object Prefab.** The **Scene Manager** partitions a Lens into logical scenes/prefabs, loads/unloads them, and stacks them via **additive loading**; access via `global.sceneManager`, and loaded scenes can take a `parent`. **Prefabs** are reusable object trees created by dragging to the Asset Browser or right-clicking "Save as Prefab." ([scene manager](https://docs.lensstudio.com/develop/foundation/lens-studio-workflow/scene-set-up/scene-manager))

## How to build it

1. **Start from a template.** New Project opens a template chooser plus a blank project; each template maps to a tutorial and is the fastest start. (The exact current template names could not be verified against a live chooser — treat any specific names as illustrative and check the live chooser.) Beginner path: Built-In AR Effects → Add 3D Content → Customize → Test on Device → Text/Tweens/Interactions → Scripting → Publish. ([first lens](https://docs.lensstudio.com/get-started/snapchat))
2. **Build the scene.** Add SceneObjects in the Scene Hierarchy, attach Components in the Inspector, set up cameras (perspective for 3D, orthographic for UI), and pull assets from the Asset Browser / Asset Library. Organize with Prefabs and the Scene Manager.
3. **Preview** using the four Preview modes (open more via **Window > Preview**) ([previewing](https://docs.lensstudio.com/develop/foundation/lens-studio-workflow/previewing-your-lens)):
   - **Photo mode** — built-in face/world stills or import.
   - **Video mode** — prerecorded clips *with tracking data*, or import. Convert clips with the exact FFMPEG command: `ffmpeg -i my_video.MOV -vcodec h264 -acodec mp2 my_video.mp4`.
   - **Webcam mode** — live webcam.
   - **Interactive Preview** — walk the scene like on-device. Controls: move **W/A/S/D + Q (down) / E (up)** or arrow keys; **rotate** = hold **Shift + directional keys** *or* hold **Right Mouse Button and drag**; **Ctrl + scroll** to zoom; scroll wheel moves the camera forward/back; Lens Reset = **Ctrl+R** (Win) / **Cmd+R** (Mac).
4. **Push to a real device** (needs latest Snapchat + latest Lens Studio) ([pairing](https://docs.lensstudio.com/develop/foundation/lens-studio-workflow/pairing-to-snapchat)). **LS 5.25 removed Snapcode pairing** — Lens Studio now sends to the Snapchat account you are signed in with (docs re-checked 2026-11-22):
   - **Sign in to Lens Studio with your Snapchat account** and open Snapchat on a phone logged in to the same account. Until you sign in, **Preview Lens** is disabled (tooltip: log in to your Snapchat account to preview this Lens).
   - Click **Preview Lens** in the toolbar; it reads **Sending Lens**, then **Lens Sent**, and the Lens appears in your carousel (on the camera side set by **Activation Camera** in Project Settings). A send can be cancelled during export or upload.
   - **Multiple devices / Connected Lenses:** the arrow next to **Preview Lens** offers **Send to All**, **Send to All Snapchat**, **Send to All Snapchat with Lens Profiler**, **Send to All Camera Kit** and **Cancel Upload** — there is no "pair account" entry any more.
   - **Remove preview Lenses from Snapchat:** **Settings → Additional Services → Manage → Lens Studio → Pair Status → Unpair** (the path and its "pair" wording are as the docs page gives them on 2026-11-22, after pairing was removed; force-quit Snapchat to clear them at once).
   - On **5.24 and earlier**: click **Preview Lens** → scan the Snapcode in Snapchat → "Device Paired", then press **Preview Lens** again; extra accounts via the down-arrow next to **Send to Snapchat** → **Pair New Account**.
   - **On-device profiling:** tap the **Bug** button for **FPS**, **RAM**, **SIZE**, **LAT** (Lens Activation Time), plus a last-push timestamp.
5. **Publish.** Fill in **Project Info** (name, icon, hint, camera facing) → optimize (watch SIZE/RAM/FPS) → click **Publish** (top-right), which opens **My Lenses** (opens Project Info first if unconfigured). The Lens submits and shows **In Review**; on approval it's distributed via a **Snapcode + shareable Link** (download the Snapcode from the `...` menu; manage in the **My Lenses** portal). Sponsored/branded Lenses go through the commercial track. ([submitting](https://docs.lensstudio.com/publish/submit-and-review/submitting-your-lens), [snapcodes](https://docs.lensstudio.com/publish/distribution-and-discovery/snapcodes), [publish](https://docs.lensstudio.com/publish/submit-and-review/publishing-lens))

## Best practices

- **Match projection to content:** perspective for 3D; orthographic for UI/Screen Text/Image. Route crisp text/UI through the **Overlay Target** (native resolution) — remembering overlay content is excluded from captured snaps.
- **Use layers + Render Order deliberately** (lower = drawn first). Share a Render Target across cameras to save performance; chain cameras when one needs another's output as an input texture.
- **Test on real devices**, not just Preview, and watch the on-device **Bug** overlay (SIZE/FPS/RAM/LAT).
- **Organize with Prefabs + Scene Manager**; keep hierarchy depth modest (hard cap 256, object cap 100k).
- **Prefer unversioned doc URLs**; the canonical host is **docs.lensstudio.com** since Nov 2026 (old `developers.snap.com/lens-studio/*` paths 301 there; `docs.snap.com/lens-studio/*` reaches it in two hops; a few old pages land on the generic `get-started/snapchat` home, so check the page you arrive at). Older versioned URLs like `developers.snap.com/lens-studio/4.55.1/...` are stale.
- **For Spectacles (2024), pin to LS 5.15.x (currently 5.15.4)** and use SIK / Sync Kit — do not chase the 5.2x mainline. ([Spectacles](https://ar.snap.com/spectacles), [compatibility](https://support.spectacles.com/hc/en-us/articles/27749036143380-Compatibility))

## Common pitfalls

- **Nothing renders / object invisible** → the object's `layer` isn't in the Camera's **Layers** set, the object/parent `enabled` is false, or it's on the wrong Render Target.
- **UI text blurry** → rendered through a perspective/live camera instead of the orthographic **Overlay Target**.
- **UI/2D shows in preview but missing from the captured snap** → it's on the **Overlay Target**, which is excluded from final captures by design.
- **Effect content under a UI camera that must be in the snap** (a masked second-camera window) → give
  that camera the main Render Target and a `renderOrder` after the post-effect camera (Editor API:
  `cam.renderTarget = rt; cam.renderOrder = n`); the Overlay Target is capture-excluded. Measured Sep 2026.
- **Wrong draw order / z-fighting between 3D and 2D** → misconfigured **Render Order** (lower = first) or clashing **Clear Depth**.
- **Preview Lens greyed out / push fails** → on 5.25 you are not signed in to Lens Studio, or Snapchat on the phone is logged in to a different account; also check that both apps are on latest and force-quit Snapchat. (On 5.24 and earlier: re-scan the Snapcode.)
- **Lens Studio shows the system-requirements warning at launch and quits (Windows)** → no working GPU driver: Windows is offering only the Microsoft GDI Generic renderer (OpenGL 1.1). Install or repair the GPU vendor's driver; reinstalling Lens Studio will not help. Builds before 5.24.1 crashed here instead of warning.
- **Preview video shows no face effects** → the clip lacks tracking data, or isn't H.264 MP4 (convert with the FFMPEG command above).
- **Pre-rendered Lens Previews look different from the Preview panel** (the stock clips in the Lens Thumbnail panel, e.g. Idle / Smile / Object Tracking) → those clips render the Lens as the **back (rear) camera**: `CameraBackEvent` fires. The Preview panel and `LensStudio:LensPreview` captures run as the **front** camera. So any logic gated on `CameraFrontEvent` / `CameraBackEvent` shows its back-camera branch in the generated store preview even on a selfie clip. To get the front-camera look, disable the camera-side switch, generate the preview, then re-enable it before submitting (the chosen video is a file and keeps its look). Also: editor captures never exercise the back-camera branch; check it on a phone. Measured on 5.25.1, Dec 2026.
- **Push to Spectacles fails after updating LS** → you left the 5.15.x pin; roll back.
- **Stale tutorials** → many older/4.55.1 and third-party tutorials predate LS 5's SceneObject / Scene Manager / YAML-graph changes; verify against current docs.lensstudio.com docs.

## Driving Lens Studio over MCP / the Editor API — field notes

- ⚠️ **`model.openProject(new Editor.Path("…/X.esproj"))` switches projects IN-PROCESS.** No app restart: the MCP server, its auth token, and loaded plugins all survive; ~40 s to import. That is the difference between a 40-second and a 3-minute loop when working across a family of lens projects. `setDefaultProject()` / `setEmptyProject()` also exist on `Editor.Model.IModel`.
- ⚠️ **Plugin "Trust and Load" dialogs gate MCP tool registration.** After each app launch the server answers HTTP but returns `Tool not found` until a human clicks through the per-plugin filesystem-permission prompts. The **"Trust External Plugins"** preference did *not* suppress them in 5.22, and grants aren't persisted in project prefs, global `PluginsPreferences`, or the registry. Mitigate by batching work per launch and preferring in-process `openProject` to restarting.
- The MCP auth token is **keychain-backed across app restarts** (log: `McpHttpServer::initializeAuthToken] Loaded existing authentication token from keychain`) **but rotates when the MCP server is stopped and started from inside Lens Studio** — after any server restart, re-copy it via the MCP panel's **Copy MCP Config** and update the client's `.mcp.json`. Lens Studio writes that `.mcp.json` into the **currently open project's directory**, not the workspace root, so a client launched from a parent folder can read a stale copy. Default port **50040**; a second concurrent instance takes **50041** with a *different* token — keep one instance open.
- ⚠️ **Three MCP failures that look alike — triage by the exact symptom, because the fixes differ:**
  - **`401` / auth error on every call** → the token rotated. This happens when the server restarts inside LS. It was also observed on 2026-11-22 right after the 5.24.1 → 5.25.0 app update; the 5.25.1 patch kept the token. Re-copy the MCP config into `.mcp.json` and restart the client.
  - **Server answers, but every call returns `Tool not found`** → the plugin "Trust and Load" dialogs (bullet above) have not been clicked yet. Click through them in Lens Studio; tools register afterwards.
  - **The client lists no lens-studio tools at all** → the client session started before the server was up, or it read a stale `.mcp.json` from the wrong directory. Restart the client from the open project's directory — MCP servers only load at client startup. Measured 2026-08-11: a valid token + a healthy server + a correct `.mcp.json` still yields no tools if the session predates the server.
  - A stale token has also been *reported* as `Tool not found` (Sep 2026, not reproduced). If the dialogs are already clicked and it persists, re-copy the token before anything else. Whatever the symptom, never fall back to raw HTTP against the port — stop and report.
- ⚠️ **`metaInfo.lensName` has a working setter but `project.save()` reverts it.** Set the published name in the Publish dialog.
- Camera `renderLayer` rejects a raw layer-set mask through generic setProperty (use the Editor API `LayerSet`), while SceneObject layers do accept `setLayers(mask)`.
- Knowledge-base and generative tools (`QueryLensStudioKnowledgeBase`, `GenerateLensIcon`, …) require being **signed into Snapchat inside Lens Studio** (My Lenses → Login); otherwise they fail with auth/connection errors.
- `PreviewPanelTool action:screenshot` needs LS **5.23+**; on 5.22 use `CapturePanelScreenshotTool` with `pluginId: Snap.Plugin.Gui.PreviewPanel`. Changing the preview source can leave playback **paused** — send `resume` after `setConfig`, and prove motion by diffing two captures rather than trusting one frame.

- ⛔ **CRASH (LS 5.23.1, Aug 2026): never use `setEmptyProject()` as a "force reimport / reload" trick, and never chain `setEmptyProject()` + `openProject()` in one `ExecuteEditorCode` call.** Verified hard crash: after rapid empty→reopen, LS asserts while a transaction still holds refs into torn-down project storage:

  ```
  Failed attempt to access AssetImportMetadata with Uid <graphShader-meta-uid> in removed storage
  Stream was removed while group is held!
  ES_ASSERT: (false)
  ```

  Symptom for the user: Lens Studio dies mid-agent turn, MCP port 50040 drops, next launch shows "Report an Issue" / "Previous session crash detected". Logs: `%LOCALAPPDATA%\Snap\Lens Studio\logs\LensStudioLog-*.txt` ends with that `ES_ASSERT`.

  **Safe alternatives (prefer in order):**
  1. **Stay on the open project.** Patch only the GLSL string inside `codeNode.graphShader`, then `PreviewPanelTool action:refresh`. Code-node GLSL hot-reloads without a project switch.
  2. **Park on a different *real* project** (another `.esproj` you keep as a parking lot — not empty), edit files on disk for the closed project, then `openProject` back. Use **separate** tool calls with time for the UI event loop to settle; do not chain unload+load in one async body.
  3. If the human must restart LS, tell them — do not script a crashy reload.

  **On 5.25.1+**, the import destination must resolve inside `Assets/`; a source outside the project is fine (see "5.25.1" under Current version). **Also do not** call `assetManager.importExternalFileAsync` / `importExternalFile` on a path that is **already** an asset inside the open project (e.g. re-importing `Assets/Glass Blocks/codeNode.graphShader` to "force recompile"). That creates duplicates (`codeNode 2.graphShader`), leaves stale `AssetImportMetadata` UIDs, and participates in the same removed-storage race on the next project switch.
- **Diagnosing "effect does nothing" before thrashing reloads:** check the compiled `Cache/**/codeNode.glsl` fragment `main()`. An empty `void main() {}` means the code-node graph failed to emit fragment code (bad graph structure or failed compile) — fix the graph (or restore a known-good scaffold) rather than cycling `setEmptyProject`/`openProject`. Structural `.graphShader` edits can break materials (property panels still LOOK fine, pass renders nothing). GLSL-string edits to a code node **do** hot-reload via preview refresh.

### Verifying a lens over MCP without lying to yourself (5.23.2, Sep 2026)

- **5.24 (2026-09-11): the MCP link survived an app update and restart** (the bearer token is keychain-backed) - the
  first `RunAndCollectLogsTool` call after the update already reported the new log file. **After the 5.25.0 update it did
  not (2026-11-22): `401` on connect. The 5.25.0 → 5.25.1 update kept it (2026-12-01). It varies by
  update, so check the token after every update.** **`ExecuteEditorCode` now
  compiles as TypeScript:** `let info = {}; info.x = 1;` fails with TS2339 and nothing runs; declare `const out: any = {}`
  and cast (`(model.project as any).metaInfo`). Screenshot pixel size follows the preview panel (162x903 with chrome
  after the update, 324x1806 before), so compare captures by content, never by dimensions.
- **5.24 crashed to the desktop, with no log line, twice in one session (2026-09-11), each time seconds
  after a batch build rewrote the OPEN project's `codeNode.graphShader` on disk and the project was then
  switched with `openProject`.** Opens without a preceding disk write never crashed. Park Lens Studio on a
  project outside the batch before any on-disk rebuild, and make the build refuse while
  `<name>.esproj.*.lock` exists and Lens Studio is running (the lock file marks the open project). After
  `openProject`, wait for the icon-compression line or the lens's start print in the log before the first
  preview call: the first crash's last log line was the preview panel being created. A background
  `until grep -q ... ; do sleep 1; done` on the newest log is the clean wait.
- **In 5.24 `includeChrome:false` returned a real 720x1280 frame on every project tried** (pixel std ~58),
  so prefer it for captures and keep the chrome-plus-crop route only as the fallback for a flat stub.
- The editor's persistent store did not survive an app crash: the next run printed `restored false` and
  replayed the first-run tour. Measured later the same day: after a plain `openProject` the first run also
  printed `restored false` and re-toured while the store still held the saved mode, and the very next reset
  printed `restored true`. The store loads late in the editor, so prove persistence with one extra reset
  after any open or relaunch; the crash case is probably the same effect.
- A tap injected within ~2.7 s of a lens reset lands after the first-run tour has already stepped a preset,
  so the capture is one preset off the tap count. Cancel the tour with a tap first, or label captures from
  the print lines.
- After a crash, relaunch with `Start-Process 'C:\Program Files\Snap Inc\Lens Studio\Lens Studio.exe'`;
  the server answers within seconds but every tool is `Tool not found` until the plugin registry finishes
  (~40 s, `Services started` in the log). The bearer token survives the relaunch.
- **`PreviewPanelTool action:screenshot` with `outputPath` does not create the directory.** It reports
  "Screenshot saved to ..." and writes nothing when the folder is missing (a whole capture pass was lost
  this way, 2026-09-11). `mkdir` first and check the file exists before reading it.
- **scene-graphql `setProperty` on a script-component input resets the lens** (`Node Change` then
  `Lens has been reset`, then the start print again). The restore path runs each time, so read the new
  start print before capturing and expect the first-run tour when nothing is saved. The reset is itself
  a persistence check. Put debug inputs back to their defaults before the human publishes.
- **Publish does not save the project:** `.esproj` mtime and `iconHash` were unchanged after five
  Publishes on 5.24 (2026-09-11), so the icon-hash rule only bites on an explicit Save.
- **The editor lens's `new Date()` ran about one hour behind the system clock** (20.53h printed at
  21:32 local). Do not trust the editor for clock-driven looks: drive them through a debug input and
  confirm the hour-to-look mapping on a phone.
- **Moving a project folder after Publish** (from a working folder to a submitted one): switch Lens Studio to another
  project first (it deletes the `.esproj.*.lock` on switch), then rename with `os.rename` on the same
  volume. `shutil.move` falls back to copy + delete when the rename is blocked and left an empty source
  folder behind; a shell whose cwd is inside the folder is enough to block it, so never `cd` into a
  project directory.
- A clean quit ends the log with `Application destroyed` / `Policy destroyed`; a `CrashLog-*.txt` is
  written beside every session's log, so its existence is not evidence of a crash. After the human
  relaunched, the MCP client reconnected by itself (token from keychain, `Client connected` in the log)
  with no `.mcp.json` change.
- **`PreviewPanelTool action:screenshot` with `includeChrome: false` can write a flat white stub** - on one
  project every chromeless capture was a 5848-byte 720x1280 PNG with extrema 255, while `includeChrome: true`
  wrote the real panel (324x1806 here, phone screen at rows ~600-1180). Measure the crop mean of every capture
  before believing it; a stub and a dead shader look identical until you do.
- **Capture latency:** an injected tap followed by a screenshot lands ~1.2 s later; a `refresh` followed by a
  screenshot lands after a 2-2.6 s develop sequence has already finished. Nothing shorter than ~1 s can be
  caught by timing. Give timed lenses a debug input - `//@input float holdProgress = -1.0` that pins the
  sequence when non-negative, or `debugOpen` for a toggle - and set it with `scene-graphql setProperty` on
  the ScriptComponent (worked first time), then capture exact frames at 0.03 / 0.15 / 0.45 / 0.8 / 1.0.
  The script must release cleanly when the input goes back to -1.
- **`getTapPosition()` is y-down, `screenUV` is y-up**: a portal that opens where the finger is needs
  `cy = 1.0 - p.y`.
- An agent verifying through these tools spends turns on tool discovery and on viewing PNGs. Give it exact
  tool arguments (they are stable within a version), tell it not to view images, and have it print one
  Python line of per-file size and crop mean instead; a human or a second agent judges the pixels.

### Headless preview from a script: test captures and store videos (LS 5.25, Nov 2026)

`LensStudio:LensPreview` (5.25+) runs the open project's Lens offscreen, with no Preview panel. You
feed it a video or still image as the camera, then screenshot or record it. It is the most dependable
way for an agent to make test sheets and the store preview video. It was measured across dozens of
lenses on 5.25.0 and 5.25.1, including ML lenses.

```ts
// ExecuteEditorCode { path: "<abs>/capture.ts", args: { clip, out, ms? } }; project already open
const a: any = args;                                  // cast, or TS rejects unknown props
const LP: any = await import('LensStudio:LensPreview');
const PV: any = await import('LensStudio:Preview');
const G: any = globalThis as any;
if (!G.__prev) {                                      // ONE instance for every script, ever
  G.__prev = new LP.LensPreview(pluginSystem);
  G.__prev.setViewport(new Editor.Size(720, 1280));   // 9:16 store-preview size
}
const prev = G.__prev; prev.resume();
const cfg = new PV.Config(); const inp = new PV.Input();
inp.type = PV.StreamType.Multimedia;                  // a video file or a still image
inp.sourcePath = new Editor.Path(a.clip); cfg.input = inp;
prev.config = cfg;
await new Promise<void>((r) => { prev.onLensReset.connect(() => r()); prev.refresh(); });
for (let k = 0; k < 6; k++) await prev.screenshot();  // let tracking / ML settle
if (a.ms) {                                           // store video
  const vid = await prev.recordVideo(a.ms);           // 3000 → 720x1280, 30 fps, H.264
  const sv: any = vid.save(new Editor.Path(a.out)); if (sv && sv.then) await sv;
  for (let k = 0; k < 5; k++) await prev.screenshot(); // keep alive while the encoder flushes
} else {
  (await prev.screenshot()).save(new Editor.Path(a.out));
}
prev.pause();                                         // or it keeps rendering in the background
return a.out;
```

Rules, each learned from a failure:
- **Reuse one instance and `pause()` it before returning.** Every `new LensPreview()` keeps rendering
  after the script ends, so ad-hoc instances pile up and load the GPU until Lens Studio restarts.
  5.25.1 exposes `dispose()` / `isDisposed`, which is untested here. Keep the instance on `globalThis`
  so every script shares it.
- **One capture call at a time.** Two `ExecuteEditorCode` calls sent together drive the same shared
  instance and corrupt each other's frames.
- **Wait for `onLensReset` after `refresh()`, then let a few frames pass.** The first frames after a
  reset come from before tracking or ML has settled. Discard the first capture after opening a
  project: run one warm-up capture.
- **An occasional frame comes out with no effect**, especially on ML lenses in a batch of stills.
  Recapture that one image on its own before blaming the lens. `autoReload = false` (5.25.1) does
  not prevent it.
- **Batch in small chunks** (about 4 stills per call). A call that "times out" has often saved its
  files anyway, so check the output folder before re-running.
- **`setTimeout` waits inside `ExecuteEditorCode` never fire.** The call hangs until the tool's
  30 s limit. To wait, `await prev.screenshot()` in a loop (each one advances a frame), or make a
  separate tool call such as `RunAndCollectLogsTool` with `maxWindowMs`. Open, save and capture
  belong in separate calls.
- The capture is a local render. A frame only leaves the machine if you upload it, so keep private
  test images in a folder outside every project and never import them as assets.

## Lens icons — full-bleed squares that stick (verified Aug 2026, LS 5.23)

Snapchat's carousel still draws a **circular frame** around every lens button. You cannot ship a free-form non-circle UI chrome. What *does* work — and reads as a stronger "square" tile — is **full-bleed art with no pre-drawn circle, no white margins, no letterbox**. Edge-to-edge pixels fill the circle crop; soft vignette / grade fills the corners instead of empty padding.

Docs also allow **transparent PNG** icons with an optional Project Settings **Background** color under the alpha ([Configuring Project Info](https://docs.lensstudio.com/publish/project-settings-and-store-listing/configuring-project-info)). Transparency is good for cutout glyphs + solid fill; for grade/film looks prefer **opaque full-bleed RGB**.

### Art rules (must)

| Do | Don't |
| --- | --- |
| **Exactly 320×320** PNG: author larger if you like, but downscale before installing | Any other size, including a larger square (the upload comes back **invalid**) |
| **Full bleed** — color/texture to every edge | White/black ring, circle mask, rounded-rect "button" in the art |
| High-contrast thumbnail that reads at ~64 px | Tiny centered motif on empty field |
| One signature look matching the lens | Props/logos/text that fight the carousel circle |

**Size is enforced at submission (measured Dec 2026, LS 5.25.1).** A lens whose installed icon is a
1024×1024 PNG (copied straight from an image generator into `Assets/Icons/lens_icon_<name>_320x320.png`, so
the filename says 320 and the pixels do not) uploads fine, then comes back from review as **invalid**. The
same art resized to exactly 320×320 passes. Lens Studio does not warn about the size and does not
resize on import, so resize in the install step itself and assert `(320, 320)` on `Assets/Icons/*.png`,
`icon.png` and `Cache/icon.png` before uploading.

### Why icons "don't hook" in Project Settings / Publish

Critical mechanics (measured LS 5.23):

1. **`metaInfo.setIcon(path)`** writes `Cache/icon.png` and may flip `isIconSet` **in the current session**, but it **does not register the icon into Project Settings** for the open project by itself.
2. **`.esproj` `iconHash`** is what LS re-reads **on project open**. Patch it on disk to MD5 of `Cache/icon.png`.
3. **You must reopen the project** after the hash patch so metaInfo is rebuilt from the `.esproj`. Until reopen, Project Settings still shows "Import Image" even if `setIcon` just ran.
4. **`project.save()` clears `iconHash` to `""`.** Empty hash → next open falls back to `:/Model/Icons/metainfo/lens_default_icon_320.png` and `isIconSet: false`. **Do not save after patching the hash.**

### Durable MCP / agent recipe (order matters)

```
1. Author 320×320 full-bleed PNG (no circle, no margins)
   → Assets/Icons/lens_icon_<name>_320x320.png
   → also copy to project root icon.png and Cache/icon.png

2. Project open on this lens — ExecuteEditorCode:
     project.metaInfo.setIcon(
       new Editor.Path("<abs>/Assets/Icons/lens_icon_<name>_320x320.png")
     );
     // writes Cache/icon.png; do NOT project.save()

3. Python on disk (BOM-less .esproj write):
     iconHash = md5(Cache/icon.png)
     patch .esproj:  iconHash: <32-hex>

4. REOPEN the project (park on another REAL .esproj, then open this one).
     NEVER setEmptyProject() — hard crash.

5. Confirm: metaInfo.isIconSet === true
            metaInfo.iconPath ends with .../Cache/icon.png

6. Triad before publish:
     md5(Assets/Icons/…) == md5(Cache/icon.png) == iconHash in .esproj
```

**Never `project.save()` after step 3.** If the human hits Save and the icon disappears, re-run 2→6.

**LS 5.25 refinement: keep `icon.png` and `preview.mp4` in the PROJECT ROOT** (measured Nov 2026
across a dozen cloned projects). On open, Lens Studio loads the icon and the store preview from
`<project>/icon.png` and `<project>/preview.mp4`; `Cache/` holds copies. If the root files are
missing, the log says `Project info icon is missing` on open, and the **next save writes
`iconHash` and `videoPreviewHash` as `""`**. Both icon and preview then vanish from Project Settings
and Publish. This is the usual cause of "my clones lost their icon" when a project folder was
copied without its root files. A `metaInfo.setIcon` / `setVideoPreview` + save does not persist on
its own.

Recipe, run while parked on another project:
1. Put the files at `<project>/icon.png` and `<project>/preview.mp4`, and copy both into `Cache/`.
2. Write `iconHash` = MD5(icon.png) and `videoPreviewHash` = MD5(preview.mp4) into the `.esproj`.
3. Reopen the project, save, then re-read the `.esproj` to confirm both hashes are still there.

With the root files present, the hashes survived reopen and save on 5.25.

API surface: `project.metaInfo` → `setIcon`, `isIconSet`, `iconPath`, `lensName`, …

## Go deeper

- [Lens Studio overview & getting started](https://docs.lensstudio.com/get-started/start-here/lens-studio-overview)
- [Camera, render targets & render order](https://docs.lensstudio.com/develop/foundation/lens-studio-workflow/scene-set-up/camera)
- [Scene Manager, scenes & prefabs](https://docs.lensstudio.com/develop/foundation/lens-studio-workflow/scene-set-up/scene-manager)
- [SceneObject scripting API (limits, methods)](https://docs.lensstudio.com/api/lens-scripting/SceneObject)
- [Previewing your Lens (modes & controls)](https://docs.lensstudio.com/develop/foundation/lens-studio-workflow/previewing-your-lens)
- [Pairing & pushing to Snapchat](https://docs.lensstudio.com/develop/foundation/lens-studio-workflow/pairing-to-snapchat)
- [Submitting & publishing a Lens](https://docs.lensstudio.com/publish/submit-and-review/submitting-your-lens)
- [Release notes (all 5.x versions)](https://lensstudio.com/download) · [Spectacles compatibility (5.15.x pin)](https://support.spectacles.com/hc/en-us/articles/27749036143380-Compatibility)