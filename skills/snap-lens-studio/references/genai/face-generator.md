# Face Generator

A trained ML effect that restyles or transforms the **head and the area around it**: subtle morphs, hairstyles, characters, animals, age, facial hair, beauty, accessories, and (Advanced) mask-style face textures. Inputs are a text prompt, images, or both. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/face-ml-generation)

- **Surfaces:** Snapchat only.
- **Where:** Lens Studio AI > GenAI Home Page; scroll for the card.

## Models

| | Enhanced | Advanced | Original |
|---|---|---|---|
| Best for | Morphs, characters, animals while keeping identity; the most realistic textures | Higher quality, stronger prompt control, more expressive edits; takes almost any ref | Classic face transforms with presets |
| Text | up to 500 chars | up to 500 chars | up to 200 chars (Text tab) |
| Images | yes | yes | up to 5 (Image tab) |
| Text + image together | yes | yes | **no**: Text tab or Image tab |
| Settings | Reference Strength, Attributes Preservation, Seed | prompt and image | preset, Effect Intensity, identity controls |
| Preview | up to 5 min | up to 3 min | up to 15 min |
| Training | up to 2 h | up to 2 h | not stated |

Lens Studio 5.25 adds an **Animated** model type (release notes). The doc page doesn't describe it yet.

## Settings

**Enhanced:**
- **Reference Strength:** higher follows the ref more and the user less (doc examples 2.35, 5.50, 7.75).
- **Attributes Preservation:** acts mostly on hair and headwear. Higher keeps the user's hairstyle and hats.
- **Seed:** the same number recreates a look.

**Original:**
- **Presets:** Default, Emotions, Beauty (makeup, beautification), Cartoon, Fun, Creepy (horror morphs).
- **Effect Intensity:** higher is a stronger style.
- **User Identity:** Off (strongest stylization), Low, Mid, Max (keeps the most identity).
- **User Skin Texture:** on keeps more of the original image everywhere (background, eyes, skin texture), at higher resolution but with a weaker effect.
- **User Skin Tone:** on matches the target style's skin tone to the user's own.
- **Per-feature identity:** Eyes, Mouth, Ears and Hair (Off / Low / Mid / Max); Nose, Brows and Face Contour (Off / Max). Off applies the full effect to that feature; Max keeps the user's own.

## Writing the prompt

**Enhanced and Advanced:**
- Start short and refine; describe only the changes; skip the background; use style adjectives (3D, cartoon, realistic).
- Weighting uses the Style Generator syntax (`style-generator.md`).
- Advanced: name the hair color, hairstyle or accessories in text to steer how it reads the image.

**Original:**
- Be specific. A long comma list of face parts beats a one-line idea: `baby face, elf ears, big dark eyes, small mouth, freckles, glossy lips` instead of "baby elf".
- Describe the face parts to change (huge head, big cheeks) and how the person should look overall (metalhead in 1980s California).
- Special words: the Style Generator list minus "close-up".

## Reference images

- **Enhanced:** high quality, solid background, front-facing, with face-like features (eyes, lips). A strawberry whose seeds are meant as eyes fails; a strawberry with drawn eyes transfers well.
- **Advanced:** takes a far wider range, including refs with no human face. It can also apply a complex shape 1:1 with recoloring, which does not keep the user's features.
- **Original (Image tab):** several consistent images make the effect stronger. Style-only images (nature, still life) work with the Cartoon preset at intensity 1. Use sharp, large images, an evenly lit face with no hard shadows, and a face filling about 2/3 of the frame.

## Wiring

- The input is the **Face Crop Texture** asset (right-click > Select). Set its **Input Texture** to a previous Render Target to chain it, and its **Tracking Scope** to a Texture Tracking Scope when the input is a generated image (`chaining.md`).

## Known issues

- **The trained model flickers** (ears change shape as the head turns) → previews differ from person to person → change the prompt or settings until the previews match; Snap suggests lowering Attributes Preservation.
- **Part of the design is cut off** → only the head and the area around it change → keep the design inside that area.
- **Less identity and realism with Advanced** → a trade-off of that model; Enhanced keeps more identity.
