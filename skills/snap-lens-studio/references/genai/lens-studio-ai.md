# Lens Studio AI: Easy Lens chat and AI Enabled Components

## Easy Lens in Lens Studio

Builds a whole Lens from a plain-English chat. An LLM composes it from **AI Enabled Components** ("Blocks") and wires them with a generated controller script, `LensController.js`. [Doc](https://docs.lensstudio.com/build-with-ai/lens-studio-ai/creator-mode)

- **Surfaces:** Snapchat and Camera Kit. The panel follows the project's target: Snapchat projects get Easy Lens, and Spectacles projects get the Lens Studio AI agent instead.
- **Your own coding agent** (Claude Code, Codex, Cursor) connects through the Lens Studio MCP server, which works for every target (`../fundamentals-and-workflow.md` § MCP / Editor API).

### Use

1. Open the panel (toolbar **Lens Studio AI**, or the Window menu; the GenAI workspace docks it left of the Preview).
2. Press **+** next to Easy Lens to start a chat. It asks clarifying questions with suggested answers.
3. **"Just make a Lens!"** ends the questions and builds the Lens. Preview it and publish as usual.

Built-in Blocks include stickers, 3D Asset Generation, eyewear, headwear, hair and facial hair, Background Generation, Beautification, Color Filter, Face Deformation, Face Mask Generation, Garment Generation, Head Text, Screen Text, a "What X are you" randomizer, Face Art, Lens Frames, Bitmoji Animation Generation, Window Cutouts and Head Morph collections. Install more from the Asset Library, or write your own (below).

### Tips

- Plain, concise English; use the suggested replies.
- **Build step by step,** one component per turn: "make me a cowboy", then "add a desert background", then "add a cowboy hat".
- "Remove [thing]" drops a component.
- If coded logic fails, retry, rephrase, or read `LensController.js`.
- It names the Lens and makes an icon; change both in Project Settings.
- **Don't** use non-English prompts (no reply), ask off-topic questions, or ask for back-camera Lenses (not optimized for them).
- **One-way street:** you can edit by hand after using it, but hand edits made **before** are not carried into Lens Studio AI.

## AI Enabled Components (Blocks)

Make your own Custom Component usable by Easy Lens by attaching a markdown file named exactly **`AiMetadata.md`**. It tells the LLM how to add the component, set its inputs, fill them with generated assets, call its functions and handle its events. [Concept](https://docs.lensstudio.com/build-with-ai/lens-studio-ai/ai-custom-components) · [Tutorial](https://docs.lensstudio.com/build-with-ai/lens-studio-ai/ai-cc-example) · examples: github.com/Snapchat/lens-studio-custom-component

- **Surfaces:** Snapchat only.
- **Find them:** in the Asset Library under Custom Components (the **AI** icon), or search "AI Enabled". **Install** makes one visible to Lens Studio AI; uninstall from the Package Manager.
- **Start a new conversation after installing.** Old chats don't see new components.
- **Additional Libraries** in the Package Manager share components privately with a team.

### Adding the metadata

- By hand: Asset Browser **+ > Markdown File**, select the component, **+ Add Attachment**, pick the file.
- Automatic: install the **Generate AI Metadata** plugin, then right-click the component script > "Add files to make script AI Enabled".

### AiMetadata.md format

- `# Name`, a description, and **Render Layer**: 2D Pre Background, 3D Background, 2D Background, 3D Face, 3D Foreground, Post Effect, 2D Foreground, 3D UI, 2D UI (first to last), or null for no camera.
- `## Composition Notes` (when to use it, what it conflicts with), `## Design Notes` (rules for starting values), `## Coding Notes` (how `LensController.js` should use it).
- `## Inputs`, one `### name` each: description, type (string, int, float, boolean, ScriptComponent, vec2-4, texture, glb, mask, fbx), default. Optional **Asset Provider** plus **Asset Style**, which is the generation prompt and is required with a provider.
- `## Functions`, `## Events`, and optional `## Examples` (vectors as `[0,1,1]`).

**Asset providers:**
- **Image:** full-screen, fixed **4:7** aspect.
- **Sticker:** transparent background with a white outline.
- **Sprite:** like Sticker, no outline.
- **3D Object:** an `Asset.ObjectPrefab` you must instantiate.

### Best practices

- Anything the component spawns must use the component's render layer; Lens Studio AI sets the layer only on the component itself.
- 2D layers add a Screen Transform and use a Canvas with **Unit Type = World**; size 2D content for that.
- Use getter/setter properties so the controller's input changes take effect.
- Test inside mixed compositions. Too generic a name and the AI may pick the wrong component.
- Each push to your library bumps the component's version. Snap recommends uninstalling from the library instead of pulling, to keep versions matched.

## Known issues

None recorded yet.
