# AI Photo Duo

A Lens that makes **one AI-edited still of two people**: the user and a friend they pick from a carousel. One fixed prompt changes style, outfit, props, appearance or background for both. It works on a captured selfie, not live. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/ai-photo-duo)

- **Surfaces:** Snapchat only. **Lens+ subscribers only** (`README.md`, cross-tool rules).
- **Where:** Lens Studio AI > GenAI Home Page; scroll for the card.

## Limits and flow

- Previews take up to about 1 minute; **up to 10 previews per hour.** No training step.
- Prompt (Surprise Me available) > **Generate previews** > regenerate as needed (each run is a new effect) > **Import** / **Import to project**.
- The component includes the logic, the friends carousel and a hint.

## Writing the prompt

- **It's an editor, not a storyteller.** Describe the visual changes to a two-person selfie. Anything you don't mention stays as it was. Both people change together by default.
- **Order:** subject change > background or scene change > optional full-scene style, each as its own short command.
- **Edit verbs:** change background to / add / change style of / replace / remove / transform.
- For anything new, give materials, colors, patterns, scale and condition, not just the category.
- **Length:** under 15 words for one edit; **20-60 words for most edits**; over 80 only for multi-part edits, with no story beats.
- Prefer "subjects", "any people", "background" and "full scene" over first-person story. Turn casual ideas into commands: "make them pirates" becomes `add pirate outfits on the subjects, change background to a ship deck at sunset`.
- To make both people match, say so ("dress any people in ...").

## Testing

The Lens Studio Preview shows a limited experience. Test friend selection and generation on a phone. No music, Music Lyrics or Face Animator in the project.

## Known issues

Snap's fixes when a result goes wrong: make fewer simultaneous edits with more concrete details, and do one main change first; use commands, not poetic, abstract or vibe-only words; keep both people in **one** concept (a different concept per person lowers consistency).

- Multi-step stories don't work.
- Fine detail softens under big changes.
- Small props may be skipped.
