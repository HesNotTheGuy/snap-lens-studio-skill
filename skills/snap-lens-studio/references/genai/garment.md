# Garment (Garment Generation)

Generates a garment image from a text prompt as a **try-on attached to the upper body**: a 2D garment that is already segmented and attached. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/garment-generation)

- **Surfaces:** Snapchat, Camera Kit Web and Camera Kit Mobile full; Spectacles not supported. One of the few GenAI tools that works in Camera Kit.
- **Where:** Lens Studio AI > GenAI Suite; scroll for the card.
- **Types:** Hoodie, Sweater, T-shirt, Dress Suit, Bomber.

## Flow

1. Pick the garment type.
2. Write the prompt (up to **200 characters**; Surprise me available).
3. **Generate texture**, and **Regenerate** until you like it.
4. **Import to Project.** No training step. No image input or seed is documented.

## Writing the prompt

- **Aim for 20-30 words.** Keep every essential detail and be direct about fine garment details.
- **Lead with the concept;** the first words weigh most.
- Name styles and colors; leave out the background.
- **Don't write "3D model".**
- No real people, brands or characters; add "without logo" if needed (Snap and Snapchat are allowed). No NSFW, drugs, alcohol, weapons, violence, self-harm or hate.
- One-word prompts work too and give an all-over print: summer, flamingos, sunset, galaxy, patchwork.

## In a chain

- No input texture is documented. In Snap's Style Gen chain Garment renders first, so the Style Generator restyles it too (`chaining.md`).
- To put a garment **on top of** an already styled frame, use the Garment Transfer component with its Target Image set to a Render Target (`chaining.md`).

## Known issues

- **Text from the prompt doesn't print on the garment** → text prints aren't supported yet.
- **Only the upper body changes** → Garment covers the upper body only.
