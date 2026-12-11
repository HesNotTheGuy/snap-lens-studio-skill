# Body Generator (Body Morph)

Generates a **3D full-body costume** placed on the user as a **Body Morph** object. It can be animated with Mixamo or with Character Animation's Body Morph tab. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/body-morph-generation)

- **Surfaces:** Snapchat only.
- **Where:** Lens Studio AI > GenAI Home Page; scroll for the card.

## Inputs and settings

- **Text prompt** (Surprise me available).
- **Image prompt:** a reference image of the costume, plus text details.
- **Image Input Editing:** describe a change in short words, **Refine Image**, **Confirm Changes**, then generate.
- **Intensity:** how much the body deforms.
- **Remove Head** (advanced): a costume with no head. Describe only the costume from the neck down; head details are ignored.
- After generation: **Change Geometry** or **Change Texture** (add details, adjust intensity, **Update Asset**; each makes a new Gallery entry), or **Import to Project**.

## Writing the prompt

- **Short 2-3 word comma phrases,** precise enough to read as a costume. Vague prompts give random costume types.
  - Works: `Cybernetic samurai, neon-lit armor, sleek black and red design, robotic limbs, detailed plating, high-tech visor`.
  - Works worse: the same content as one long sentence.
- **Build up step by step:** "Green alien", then add "white space suit, gloves", then "big shoes, huge head, small body".
- **First words weigh most.** Quality words go last.
- Too many color phrases cause visual problems.
- **Keywords:** High-poly, 3D printed, Anatomy, Hyper-realistic, Biomorphic.
- **Weighting (this tool's own syntax):**
  - `(word)` = importance x1.1; `[word]` = importance ÷1.1; `(word:2.0)` = explicit, from 0 up.
  - `(Old) person` = a bit older. `Bright [sunny] (autumn:2.0) day` = less sunny, much more autumn. `A (dark blue:0.5) suit` = a lighter suit.
  - This page documents only this syntax; the Style Generator's `+` / `-` form is a different one.

## Reference images

- Best: only the costume, full body, front view.
- Worse: cluttered images, extreme lighting, head only.

## Animating with Mixamo

1. Download Snap's prepared rig `.fbx` (linked on the doc page) and upload it to Mixamo with **Upload Character**.
2. Pick an animation and download it as `.fbx` **With skin**.
3. Import the generated body (it lands under the camera as **Body Morph**) and drag the Mixamo `.fbx` into the Scene Hierarchy.
4. Copy its **Animation Player** component onto the Body Morph root. Delete the Mixamo template object and the Body Morph's **Object Tracking 3D** component.
5. To stand it on a surface, move Body Morph out of the camera hierarchy and add **Device Tracking** (Surface mode) to the camera.

## Known issues

None recorded yet.
