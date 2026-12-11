# Dreams Animated

A Lens that turns a photo into a **stylized, non-realistic animated video** from one fixed prompt: it restyles the photo, then plays out as an animated sequence. It works on a captured photo. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/dreams-animated)

- **Surfaces:** Snapchat only. **Lens+ subscribers only** (`README.md`, cross-tool rules).
- **Where:** Lens Studio AI > GenAI Home Page. The first visit shows an intro with **Try Now**.

## People mode

- **One Person** (default): the user's own photo.
- **Two People:** adds a friends carousel; the chosen friend appears in the clip too.
- The mode decides which component is imported, so pick it before generating.

## Limits and flow

- Generation takes up to about 1 minute; **up to 10 previews per hour.** No training step.
- Choose the mode > prompt (Surprise Me inserts an example for that mode; a counter shows length) > **Generate previews** > regenerate as needed > **Import**.

## Writing the prompt

Snap's tip: include the **style, the place and the motion**.
- **Style:** `a <art style> <character> <doing X> in <place>` (1980s anime, claymation, pixel art, watercolor).
- **Scene:** `a <character> in <place with light and one or two props>, <doing X>` (a space station with Earth in the window, a rainy neon street).
- **Motion:** `a <character> <doing X> in <place> as <something moves>`. The mover can be the person, something around them, or a camera push or pull.
- **Two People:** `<both people> <doing X> in <place> as <something moves>`. Describe the pair; the user picks the friend in the Lens, not in the prompt.

## Known issues

- **The output doesn't look realistic** → stylized, non-realistic output is by design.
- **Preview shows the same clip and the default person** → Lens Studio Preview plays the imported preview video; in Two People mode the carousel shows sample friends → test on a phone with Preview Lens.
