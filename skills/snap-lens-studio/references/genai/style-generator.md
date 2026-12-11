# Style Generator

A trained, full-screen ML style effect that restyles the **whole camera frame**: people, objects, pets and background. Looks range from refined realistic texture, color and light to bold 2D, 3D, vector, anime or pop art. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/style-generator)

- **Surfaces:** Snapchat full; Spectacles partial; Camera Kit not supported.
- **Where:** the card sits near the top of the GenAI grid. If it's missing, install the Style Generator plugin.
- **Import builds:** an orthographic camera, a Device Camera Texture, a Full Frame Region, and an ML component holding the model. It runs live.

## Effect types

| Type | What it does | Inputs |
|---|---|---|
| **Enhanced** | Wide range of styles while keeping identity; realistic to highly stylized. The most settings. | Effect Prompt **and** Image Reference together, plus Reference Strength and Seed |
| **Cartoonish** | Turns the user into a character from an animated film, comic or artwork | **One** input: text **or** image |
| **Realistic** | Keeps a natural, lifelike look | not spelled out on the page |

## Limits and times

- Effect Prompt up to **500 characters**; up to **5** reference images.
- **5 effects generating** and **5 models training** at once.
- Previews take up to about 5 minutes, or 10-15 minutes by type. Training takes 3-5 hours, or up to 2 hours by type.

## Settings

- **Reference Strength:** higher follows the ref more closely and keeps less of the user's photo. Snap's examples use 4, 7 and 9.
- **Seed:** the same number recreates a look, and other numbers give new variants. Snap calls picking the right seed "often crucial"; its four example seeds give four clearly different results.

## Writing the prompt

Snap's rules:
- Combining an Image Reference with the prompt works best. Name in the prompt which elements of the ref to carry over, and add details there (for example, a new outfit color).
- Start short and refine; the model reads literally. Describe only the change. Leave out the background unless it's part of the design.
- Steer with style adjectives (hand-drawn, 2D, 3D, cartoon, realistic).
- Split long text into short comma phrases, for example: `cute cartoon anime, kawaii romantic colors, immersive, photorealism`.
- Long prompts with tuned settings help when you want a distinctive design.
- Snap's Cartoonish examples are art-medium phrases: `black and white chalk drawing`, `knotted handmade doll out of fabric and yarn`, `neon lights, long exposure of light, luminous, radiant`.

Snap groups descriptors into categories. A few from each (the page has full lists):
- **Style:** oil painting portrait, vector art, comic art, 3D papercuts, risograph effect, charcoal courtroom sketch.
- **Colors:** dark sepia color palette, pastel color palette theme, magical pink, soft colors.
- **Patterns** (add texture and depth to flat surfaces): heavy thick brush strokes, houndstooth, herringbone patterns, polka dots, plaid, argyle, marble.
- **Light, shading, lines:** natural light, soft focus, detailed shading, flat shading, precise lines.
- **Mood:** calm, mysterious, dreamy, playful, cozy, bold, celebratory.

**Special words** Snap documents:
- **close-up:** tight framing on the subject's features.
- **high quality:** clear, sharp, appealing.
- **detailed:** many small, intricate elements.
- **flat shading:** shading without gradients.
- **HD:** high resolution and extreme detail, for very realistic output.
- **maximalistic:** rich, complex, decorative.
- **high definition:** high resolution.
- **fine luster:** a touch of shine or gloss.

**Weighting:**
- `word+` = x1.1, `word-` = x0.9, after a word or a `(phrase)`: `art+`, `(comic art)-`.
- Signs stack: `++` = 1.1², `--` = 0.9².
- Explicit weight: `(comic art)1.1`, range 0-2, default 1.
- Nesting multiplies: in `retro (comic (art)1.3)1.1`, "art" is 1.3 x 1.1.
- **Use no more than three `+`.** Snap says more can break the visuals.
- Snap's demos: `retro` from `---` to `+++++`, and `mountains` from no weight to `+++`. At `+++` the mountains appear in the background **and on the person's sweater**, so an over-weighted word spreads.

## Reference images

- Use high-quality refs, ideally a person or character with refined textures. The ref's look and subject directly set how good the result is.
- Pair the ref with a prompt that names which elements to carry over; add a custom prompt to recolor the outfit or add details.
- Snap's good examples: a bright painted pine forest with a stream, an anime character in a pastel city at night, an iridescent glittering pastel fabric swatch, and a detailed pencil drawing of a face.
- The page shows one photo three ways (prompt only, ref only, prompt + ref); prompt + ref is the recommended path.

## Wiring

The component's **Input Texture** defaults to the Device Camera Texture and can point at any Render Target; that's how it chains (`chaining.md`).

## Known issues

- **Covers the Snapchat watermark** at the end of a chain → see `chaining.md`.
