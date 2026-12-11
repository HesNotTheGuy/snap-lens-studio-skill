# Selfie Attachments

Generates a **3D prop** (a Gaussian splat `.ply`) attached to the user's **head, face, neck or shoulders**, static or animated. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/selfie-attachments)

- **Surfaces:** Snapchat and Spectacles full; Camera Kit not supported.
- **Where:** lower part of the GenAI grid, beside Face Mask. If missing, install the Selfie Attachments plugin.
- **Creation Panel:** Attachments Prompt, Image Reference, Seed, Animation Prompt (optional), Style.

## Inputs and times

- **Style:** Default (balanced), Cartoon, Realistic.
- **Image Reference** is optional. Snap says **text prompts give the best attachments today**; use an image only as a supplement.
- Leave the **Animation Prompt** empty for a static prop; fill it in for an animated one.
- Static: about 5-10 minutes. Animated: about 2 hours.

## Flow (animated)

1. Prompt, seed, style. **Generate previews** shows 4 static options; pick one.
2. **Preview animations** shows 4 animated options; pick one.
3. **Generate Attachment** (about 2 hours).
4. Open it: **Change animation** keeps the prop and redoes the motion; **Change attachment** redoes everything. The **Static** tab with **Include animation** cleared imports the static version.
5. **Import to project** adds a prefab under the main camera.

An older static attachment can be animated later with **Add animation**.

## Component settings (animated)

Start Events, Delay, Playback Speed, Loop Options (loop, ping-pong) and Infinite Loop. Fix misalignment with the **Transform** in the Inspector.

## Writing the prompt

- **Instruction style works best:** say what to make and where it goes, like briefing an artist ("a silver monocle over the right eye"). Description style ("a Roman helmet with a red plume") and vibe style (a mood or theme) also work.
- One to three sentences.
- **Spell out the placement** when it could be ambiguous: on top of the head, covering the face, resting on the shoulder.
- **Don't describe the person.** The tool only makes the prop.
- **One prop per generation,** within head, face, neck and shoulders.
- **Anchor animals and big objects exactly.** Animals tend to swallow the whole head. Describe the anchor: "a burger whose bottom bun sits just above the forehead", "a fish whose upper jaw is on the head and lower jaw around the neck".
- **Not supported:** transparent glasses, makeup, tattoos, full-body wearables, and anything on the hands, feet or lower body.
- Expect retries: change the seed and regenerate.

## Cleaning stray splats (Supersplat)

1. Find the `.ply` under Selfie Attachments Package > Accessories > head, open it in the file browser and copy it out.
2. Drag it into the web **Supersplat** editor. Turn on **Splat Mode**, lasso the stray splats (rotate to see them), and delete.
3. **File > Export > PLY.**
4. Drag the cleaned file into the project and set the **Gaussian Splatting** component's **Asset** to it.

## In a chain

Animated Selfie Attachments & More puts it with Head Generator in a shared Render Target, with Style Generator on top (`chaining.md`).

## Known issues

- **Stray splats around the prop** → splat output can carry them → clean them in Supersplat (steps above).
