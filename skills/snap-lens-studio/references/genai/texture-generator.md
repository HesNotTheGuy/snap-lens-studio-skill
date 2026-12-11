# Texture Generator

Generates a **texture image** from a text prompt and imports it as an ordinary texture asset. Snap's suggested uses: city landscapes for backgrounds, fabric patterns, metal surfaces, wood, abstract visuals. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/texture)

- **Surfaces:** Snapchat and Camera Kit full; Spectacles partial (the texture is a normal asset, usable in any Spectacles material).
- **Where:** near the end of the GenAI grid. If missing, install the Texture Generator plugin.

## Inputs and flow

- **Prompt:** up to **200 characters** (Surprise Me available). No negative prompt, seed or image input is documented.
- **Generate texture:** up to about **5 seconds**. Then **Regenerate** or **Import to project**.
- The result lands in an Asset Browser folder named **Texture Generation Result**. Assign it to any material.

## Tiling and PBR

The plugin page describes a single texture and says nothing about tiling. The Lens Studio AI assistant has the same generator as its **GenerateTexture** chat tool, which makes **PBR textures, and patterns that tile when you ask for them** in the chat.

## Known issues

None recorded yet.
