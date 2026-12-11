# 3D Asset Generation

Generates **one 3D model** (mesh plus texture) from a text prompt, with an optional reference image. The Lens Studio card is called **3D Asset**; it imports as a **Generative 3D Package** (an object prefab holding the mesh). [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/3dag-generation)

- **Surfaces:** Snapchat, Spectacles, Camera Kit Web and Mobile.
- **Where:** near the end of the GenAI grid. If missing, install the 3D Asset plugin.

## Inputs and flow

- **Prompt:** required, even with an image (the tool uses both). Surprise me available.
- **Image Reference:** optional.
- **Negative Prompt:** what to keep out.
- **Generate Previews** shows 4 options; pick one or **Regenerate**.
- **Generate Asset:** about **10-15 minutes**.
- **Update the Asset** > Change Geometry or Change Texture > add details or a ref > **Update Asset** (a new Gallery entry).
- **Import dialog, Asset Quality:** Low / Medium / High / Max. Higher means more polygons, a bigger texture and a bigger Lens. Snap's High example: 15,000 polygons and a 1024 texture. Weigh it against the Lens size budget.

## Writing the prompt

- **A few key attributes.** Heavy detail hurts: `dragon with emerald green scales, large wings, fiery eyes`.
- **2-3 word comma phrases,** not sentences: `unicorn, white fur, spiraled horn, golden hooves, highres`.
- **Don't say "3D model";** it can reduce detail.
- **Describe one object, not a scene:** `an american eagle statue, high quality`.
- **Concept first;** the first words weigh most.

## Reference image

- **Near-square** (the tool center-crops): 4:3 and 1:1 work; 16:9, 9:16 and wider don't.
- **One object,** clearly separated from its background, **whole object in frame, no people.**
- Bad refs: a head with the body cut off, a party table full of kids, a forest, two animals.
- Write a prompt that matches the image.

## Known issues

None recorded yet.
