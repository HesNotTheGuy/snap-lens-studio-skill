# Character Skin Generator

A trained ML model that turns the user into a **full-body digital character** from **one image** of that character. It reads the user's figure (head, arms, legs) and paints the character's colors and textures over it. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/character-skin-generator)

- **Surfaces:** Snapchat only.
- **Where:** Lens Studio AI > GenAI Home Page; scroll for the card.

## Inputs and times

- **Image Reference** is the only input. There is no text prompt.
- **Preserve user's face** (checkbox): puts the user's own face into the character. It works only if the ref has recognizable human facial features.
- **Generate previews:** up to about 5 minutes.
- **Train model:** up to about **8 hours**. Then **Import** / **Import to project**.

## Reference image

Any image works, but the best results come from:
- high quality, **at least 720 px tall**;
- a plain, **high-contrast** background (white, black, or a transparent PNG);
- a front-facing subject, the **full body head to toe** in an **A-pose or T-pose**;
- a **larger head** with clear facial features;
- basic textures, and nothing sticking out.

The tool auto-crops to the figure and its key points.

## Supported

- **Best:** 2D characters with clear shapes, stylized humanoids, basic 3D styles, objects with simple textures. Snap's ideal examples: a skeleton, a gingerbread figure, a cucumber character.
- **Not supported:** accessories or objects held in the hands (may be cropped), and anything beyond the body outline (antlers, things above the head).

## Known issues

- **Model too dark, or lit from one side** → colors, textures and lighting transfer straight from the ref → fix brightness and saturation in the ref before upload.
- **Glow along the outline, a wrong figure, or background leaking in** → low contrast between figure and background → use a plain white, black or transparent background.
- **Poor face** → a tiny head, or a realistic face (stylized or hand-drawn faces transfer better) → use a larger, stylized head.
