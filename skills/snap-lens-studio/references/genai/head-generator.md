# Head Generator (Head Morph)

Generates a **3D head** that the user's facial expressions drive, similar to Face Morph. The subject can be human, an animal, a creature, an object or a stylized character. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/head-morph-generation)

- **Surfaces:** Snapchat full; Spectacles partial; Camera Kit not supported.
- **Where:** upper part of the GenAI grid, beside Body Generator. If missing, install the **Head Morph** plugin.

## Inputs and flow

- **Prompt** (Surprise me available) and/or an **Image reference**. Snap says an **image ref currently gives the highest-quality heads.**
- **Seed:** optional, for variety.
- **Generate previews** shows 4 options; **Regenerate** gives 4 new ones.
- Pick one and **Generate asset**: up to about **1 hour**.
- In the detail view, **Copy settings** to iterate or **Import to Project**.
- The import adds a **Head Binding** object with a Head component that drives the head.

## Writing the prompt

- **Split it into 2-3 word comma phrases.** Strong: `1 human head, big sunglasses, red curly hair, realistic portrait, green lizard skin, snake teeth, opened mouth, good quality, highres`. The same ideas as one run-on sentence are weaker.
- **Most important words first;** quality words go last.
- Snap's descriptor groups, a few each:
  - **Character:** rhino, medieval king, clown, alien, robot.
  - **Features:** horn, fur, spiky hair, elf ears, opened mouth.
  - **Details:** crown, wizard hat, pilot helmet, glasses.
  - **Emotions:** smiling, angry, excited, scared.
  - **Style:** realistic, cartoon, steampunk, anime, retro.
  - **Color:** helps control, but too many color phrases cause artifacts.
- **Keywords:** High-poly (more detail), 3D printed (geometric, few overhangs), Anatomy (detailed human or animal), Hyper-realistic, Biomorphic (smooth abstract shapes).
- No weighting syntax is documented.

## In a chain

In Animated Selfie Attachments & More it gets its own camera and render layer, renders into the shared Render Target, and the Style Generator goes on top. Scale it to fit (`chaining.md`).

## Known issues

- **The head sits off the face** after import → misalignment → adjust the Head Binding's **Transform**.
