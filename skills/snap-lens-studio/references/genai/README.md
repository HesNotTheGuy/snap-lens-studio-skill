# GenAI Suite in Lens Studio: index

The GenAI Suite (Lens Studio 5.0+) is a set of Snap-hosted generators inside Lens Studio. You sign in, generation runs in Snap's cloud, and the result (a trained ML effect, a texture, a 3D asset, or a ready capture Lens) is imported into the project and runs on the phone. This folder has one file per generator plus two shared files:

- This file: where the tools live, which one to pick, the shared UI flow, and cross-tool rules.
- [`chaining.md`](chaining.md): stacking effects through Render Targets, and performance.

Each file starts from Snap's doc page for that tool and links to it. Each tool file ends with **Known issues**: tool bugs, broken settings, wrong docs, error messages and limits, written as *symptom → cause → fix* with the Lens Studio version. When something here or in Snap's docs turns out wrong, correct it in place.

For custom SnapML models (bring your own `.onnx` / `.tflite`), see `../snapml-and-generative-ai.md`.

## Open a generator

- **Toolbar > Lens Studio AI > GenAI Home Page** tab. The panel opens on the GenAI Suite grid; scroll to find a card.
- **Card missing?** Install the tool's plugin from the **Asset Library** (Style Generator, Face Mask, Selfie Attachments, Head Morph, 3D Asset, 3D Capture, Texture Generator, Character Animation). After install it also opens from the Asset Browser.
- Most tools have a **Creation Panel** (make and edit), a **Gallery** (every effect with its status) and **Search**. You can close the tool while a job runs; the Gallery tile shows progress.
- **No clicking needed:** an agent can run Style Generator, Face Generator and AI Edits (and AI Portraits previews) from editor code. See [Run generators from editor code](#run-generators-from-editor-code).

## Pick a tool

S = Snapchat, Sp = Spectacles, CK = Camera Kit. "Partial" means some features only.

### Live effects on the camera

| Tool | What it makes | Train / generate time | Surfaces | File |
|---|---|---|---|---|
| Style Generator | Full-frame style model: restyles people, objects and background | previews 5-15 min, training 2-5 h | S; Sp partial | [style-generator.md](style-generator.md) |
| Face Generator | ML effect on the head and the area around it | previews 3-15 min, training up to 2 h | S | [face-generator.md](face-generator.md) |
| Face Mask Generator | 2D texture painted on the face mesh (no ML) | about 7 s | S; Sp partial | [face-mask-generator.md](face-mask-generator.md) |
| Garment | Generated upper-body garment as a try-on | no training | S, CK | [garment.md](garment.md) |
| Selfie Attachments | 3D splat prop on head, face, neck or shoulders | 5-10 min static, about 2 h animated | S, Sp | [selfie-attachments.md](selfie-attachments.md) |
| Head Generator | 3D head driven by the user's expressions | about 1 h per asset | S; Sp partial | [head-generator.md](head-generator.md) |
| Body Generator | 3D full-body costume (Body Morph) | not stated | S | [body-generator.md](body-generator.md) |
| Face Animator | Animates a face to mimic an uploaded clip | training about 7 h | S | [face-animator.md](face-animator.md) |
| Character Skin Generator | Full-body digital character from one image | training about 8 h | S | [character-skin-generator.md](character-skin-generator.md) |

### Captured photo or video (the user taps or records first)

| Tool | What it makes | Train step | Lens+ only | File |
|---|---|---|---|---|
| AI Edits | One fixed edit on a frozen camera photo | none | yes | [ai-edits.md](ai-edits.md) |
| AI Portraits | A new still of the user from Person / Action / Scene | up to 3 h, 1 per 4 h | not stated | [ai-portraits.md](ai-portraits.md) |
| AI Photo Duo | One edited still of the user and a chosen friend | none | yes | [ai-photo-duo.md](ai-photo-duo.md) |
| AI Clips | A 5-second video from one photo | about 1 min, 1 per 4 h | yes | [ai-clips.md](ai-clips.md) |
| AI Video Transform | Edits a recorded clip, keeps its motion | none | yes | [ai-video-transform.md](ai-video-transform.md) |
| Dreams Animated | Stylized animated clip from a photo (one or two people) | none | yes | [dreams-animated.md](dreams-animated.md) |

All six are Snapchat only.

### Assets

| Tool | What it makes | Time | Surfaces | File |
|---|---|---|---|---|
| 3D Asset Generation | One 3D model (mesh + texture) | 10-15 min | S, Sp, CK | [3d-asset-generation.md](3d-asset-generation.md) |
| 3D Capture | Gaussian splat of a real object from a video | 10-15 min | S, Sp | [3d-capture.md](3d-capture.md) |
| Texture Generator | One texture asset | about 5 s | S, CK; Sp partial | [texture-generator.md](texture-generator.md) |
| Character Animation | Body animation for Bitmoji 3D or a Body Morph | varies | S, Sp, CK | [character-animation.md](character-animation.md) |
| Lens Icon Generator | Icon options in Project Settings | seconds | all | [lens-icon-generator.md](lens-icon-generator.md) |

### Lens Studio AI

Chat-built Lenses (Easy Lens in Lens Studio) and making your own components usable by it (AI Enabled Components): [lens-studio-ai.md](lens-studio-ai.md).

## The shared flow

Most generators follow the same steps:

1. **Surprise me** (optional) fills in an example prompt.
2. Write the prompt and/or add a reference image. Set the seed and other settings.
3. **Generate previews.** A tile with a progress badge appears in the Gallery.
4. Open the tile. Side arrows step through Snap's sample people; a bottom-right button shows the original photo.
5. **Copy Settings** makes a variant as a new Gallery effect. The original stays for comparison.
6. **Train model** (trained tools only), then **Import** on the tile or **Import to Project** on the details page.
7. Test on a phone with **Preview Lens**.

Steps 2-6 can also run from a script; see the next section.

## Run generators from editor code

The GenAI panels are a front end for Snap's ML service. With Lens Studio open and **signed in**, editor code (the Lens Studio MCP's `ExecuteEditorCode`) can make the same calls itself, so nobody has to click through the panel. Snap doesn't document these endpoints and they can change. **Before the first create, read an existing item on the account:** list effects or dreams (below), then `GET` one by id. That shows the current `effectTypeId`, `dreamType` and `settings` shapes to copy. Only if the account has none, make one in the panel first. Used this way on Style Generator, Face Generator and AI Edits end to end, and on AI Portraits previews (LS 5.25, Nov-Dec 2026). For MCP basics see `../fundamentals-and-workflow.md` § Driving Lens Studio over MCP.

**Transport.** `const Network = await import('LensStudio:Network')`. Build a `new Network.HttpRequest()` and set `url` and `method` (`Network.HttpRequest.Method.Post` / `Get` / `Delete`). For a body, set `body = JSON.stringify(...)` and `contentType = 'application/json'`, or set `body` to a `Network.FormData` for uploads. Send it with `Network.performAuthorizedHttpRequest(req, resp => ...)`. That call adds the signed-in account's auth. Read `resp.statusCode` and `resp.body.toString()`. Wrap the callback in a Promise and `await` it.

**Trained effects (Style Generator, Face Generator):**

| Step | Call |
|---|---|
| Reference image (optional) | `POST https://ml.snap.com/api/attachments`, multipart field `file`. Put the returned object into the effect's image-prompt setting. |
| Create | `POST https://ml.snap.com/api/effects` with `{userNotes, effectTypeId, settings}`. Returns 201 and an `id`. |
| Previews | `POST https://ml.snapchat.com/api/postprocessing-previews` with `{effectId, postprocessingSettings}`. Poll `GET https://ml.snap.com/api/effects/{id}` until `previewUrl` is set, or `GET https://ml.snapchat.com/api/postprocessing-previews?effectId={id}` until it lists samples. The effect's `state: SUCCESS` and `percentComplete: 100` arrive within about a minute and don't mean the samples are ready. |
| Train | `POST https://ml.snap.com/api/effects/{id}/models` with the model settings and postprocessing settings. Poll `GET .../effects/{id}/models` until `trainingState` is `SUCCESS`. Training takes hours and fills a slot, so get the user's OK first. |
| Model file | The trained model's `objectLsUrl` is a signed link to a `.lsc` of a few MB. Fetch it with plain `Network.performHttpRequest`, write `resp.body.toBytes()` with `LensStudio:FileSystem`, then import it with `assetManager.importExternalFileAsync(path, new Editor.Path('/'), Editor.Model.ResultType.Auto)`. |
| Wire it | As the panel's Import does: an orthographic camera that renders after the main camera, a child with a `ScreenRegionComponent` set to Full Frame, and under that a `ScriptComponent` whose script is the imported asset and whose `inputTexture` is a Device Camera Texture. |
| List, delete | `GET https://ml.snap.com/api/effects`, paged with `nextPageToken` / `?pageToken=`. `DELETE https://ml.snap.com/api/effects/{id}`. |

**Captured-photo tools (AI Edits; AI Portraits previews):**
- **List:** `GET https://ml.snap.com/api/dreams?maxPageSize=100`, paged. Read a dream by id to see its type and prompt shape.
- **Create:** `POST https://ml.snap.com/api/dreams` with `{prompt, seed}`. The seed is an integer sent as a string. `dreamType` picks the tool: with no `dreamType` the job is an AI Portrait. Read the value for AI Edits off a dream made in the panel.
- **AI Portraits prompt:** the panel joins its Person / Action / Scene fields into one `prompt` string. Read an existing portrait dream to copy the format. Only creating and polling portrait previews is covered here.
- **AI Edits image prompt:** `POST https://ml.snap.com/api/uploads` (multipart field `media`), then pass the returned `uid` as `referenceUploadUid`.
- **Poll:** `GET https://ml.snap.com/api/dreams/{id}`. It goes QUEUED, RUNNING, then SUCCESS or FAILED, then auto-packs to PACK_SUCCESS (about 90 s for AI Edits).
  - `augmentedPrompt` shows Snap's rewrite of the prompt. `augmentedPrompt: null` with FAILED means the text filter rejected the wording: change the words.
  - `previews[0].targetImageUrl` is a short mp4, not an image.
- **Import:** do what the tool's plugin importer does. Import the plugin's own `.lsc`, add an orthographic camera with a Full Frame Region and a ScriptComponent, and set the inputs the plugin's config names (the dream's `packId`, the preview video).
- **Delete:** `DELETE https://ml.snap.com/api/dreams/{id}`. A `GET` should then return 404.

**Known issues (LS 5.25):**

| Symptom | Cause | Fix |
|---|---|---|
| Lens Studio hangs | preview files downloaded inside `ExecuteEditorCode` | write the URLs to a file and fetch them outside Lens Studio (the single `.lsc` fetch above is fine) |
| 400 with a limit message on create, or a preview request refused | 5 effects already generating | wait for one to finish, then retry |
| 400 `Model creation limit reached: 20` on train | per-account training cap (20 seen, not the 5 the docs list) | wait, or delete an unwanted training effect: that frees its slot at once |
| 400 `Invalid effect settings` | a setting outside its range, or a prompt over the length limit | compare against a panel-made effect |
| 400 asking for a prompt that meets community guidelines | the text filter rejected a word | change the wording |
| No sample images yet, though the effect says SUCCESS | the effect is created before its samples | wait for `previewUrl` / listed samples |

## Cross-tool rules

**Three weighting syntaxes**, each documented only for its own tools:

| Tool | Syntax |
|---|---|
| Style Generator, Face Generator | `word+` = x1.1, `word-` = x0.9, signs stack, `(phrase)1.3` explicit, range 0-2. Snap: no more than `+++`. |
| Body Generator | `(word)` = x1.1, `[word]` = ÷1.1, `(word:2.0)` explicit, range 0 and up |
| AI Portraits | None. Word order is the only emphasis. |

Other tools document no weighting.

**Prompt form differs by tool:**
- **Short comma phrases:** Style Generator, Face Generator, Head Generator, Body Generator, 3D Asset.
- **Full sentences:** AI Portraits.
- **Edit commands** (change / add / replace / remove): AI Edits, AI Photo Duo, AI Video Transform.
- **A small scene or story:** AI Clips, Dreams Animated.
- **The first words weigh most** in Garment, Head Generator, Body Generator, 3D Asset, AI Portraits and AI Clips. Lead with the concept, and put quality words last.
- **Don't write "3D model"** in Garment or 3D Asset prompts; Snap says it can reduce detail.

**Concurrency and rate limits:**
- Style Generator: 5 effects generating and 5 training at once.
- Face Animator: 5 previews, 2 training at once.
- AI Portraits and AI Clips: 1 model trained per 4 hours.
- AI Edits, AI Photo Duo and Dreams Animated: 10 previews per hour.

**Rules for the captured photo and video tools:**
- Lenses from AI Edits, AI Photo Duo, AI Clips, AI Video Transform and Dreams Animated work only for **Lens+ subscribers**. Push to Device sends the Lens, but it opens only on an account with an active Lens+ subscription.
- Building one does not enroll you in Lens+ Payouts; apply separately (`../performance-and-publishing.md`).
- **No music, no Music Lyrics component, no Face Animator** in these projects. They don't work with the plugins and can block publishing.
- The Lens Studio Preview shows only the default person (Dreams Animated plays the imported preview video). Test other people and real generation on a phone with Preview Lens.

**Content:** generated output is moderated like any other Lens, and you are responsible for what it produces. Snapchat is 13+. See Snap's [content rules](https://docs.lensstudio.com/build-with-ai/easy-lens/content-rules-and-moderation) and the [Submission Guidelines](https://docs.lensstudio.com/publish/submit-and-review/submission-guidelines).

## Versions

- GenAI Suite, Lens Studio AI, native TypeScript: **Lens Studio 5.0**.
- AI Video Transform, AI Photo Duo: **5.24**.
- AI Edits, Dreams Animated, and an **Animated** Face Generator model: **5.25**. The Face Generator doc page still lists only Enhanced, Advanced and Original.
- The doc pages live under `docs.lensstudio.com/build-with-ai/genai-suite/<tool>`. Check them for current limits; times and caps change between versions.
