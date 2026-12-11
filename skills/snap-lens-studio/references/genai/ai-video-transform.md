# AI Video Transform

A Lens that AI-edits the user's **recorded** clip with one fixed prompt. It can change style, outfit, props, the subject or the background, and keeps the original motion, timing and camera movement. The user records a short clip, then the Lens transforms it. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/ai-video-transform)

- **Surfaces:** Snapchat only. **Lens+ subscribers only** (`README.md`, cross-tool rules).
- **Where:** Lens Studio AI > GenAI Home Page; scroll for the card.
- Previews take up to about 1 minute; no training step. Prompt > **Generate previews** (each run is a new effect) > **Import**. The component includes the logic and a hint.

## Writing the prompt

- **This is video editing, not generation.** Describe only the changes; anything unmentioned stays as in the source.
- **Order:** subject change > background or scene change > optional style, each as its own short command.
- **Edit verbs:** change background to / add / change style of / replace / remove.
- It's the one GenAI tool whose wording separates **"main subject"**, **"background"** and **"full scene"**. Use those words.
- Give materials, colors, patterns, scale and condition for anything new.
- **Length:** under 15 words for one edit; about 20-60 for most; over 80 for multi-part edits. **Never add new actions or camera moves;** they won't match the source.

Snap's template families:
- **Outfit:** `add <a full outfit with color, material, silhouette and era> on the main subject`.
- **Background:** `change background to <a concrete place with light, props and atmosphere>`.
- **Style transfer:** `change style of the <main subject | full scene> to <2D anime / 3D CGI / pixel art / clay animation / watercolor>`.
- **Props:** `add <a prop> on the main subject` plus an element in the background.
- **Concept-to-edit:** one theme turned into matched subject and background edits, plus an optional full-scene style.

## Testing

Lens Studio Preview shows only the default person; test on a phone. No music, Music Lyrics or Face Animator in the project.

## Known issues

Snap's fixes when a result goes wrong: fewer edits with more concrete details, one main change first, no poetic language. Remove invented actions, camera moves and on-screen text.

- Multi-step stories don't work.
- Fine detail softens.
- Small props may be skipped.
