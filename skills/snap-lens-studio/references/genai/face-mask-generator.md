# Face Mask Generator

Generates a **2D face texture** from a text prompt and applies it with a **Face Mask component** (`FaceMaskVisual`). It is a texture on the tracked face mesh, not a trained model, so it runs live. [Generator doc](https://docs.lensstudio.com/build-with-ai/genai-suite/face-mask) · [Face Mask component doc](https://docs.lensstudio.com/develop/capabilities/ar/face/face-mask)

- **Surfaces:** the generator page says Snapchat full and Spectacles partial; the component page says Snapchat and Camera Kit full, Spectacles not supported.
- **Where:** the Face Mask card near the end of the GenAI grid. If it's missing, install the Face Mask plugin.
- The Lens Studio AI assistant can make the same kind of texture with its **GenerateFaceMaskTexture** tool.

## Inputs and flow

- **Prompt:** up to 200 characters (Surprise Me available).
- **Negative Prompt:** up to 200 characters: colors, shapes, styles and texture-quality problems to avoid.
- **Seed:** change it for different results.
- **Generate texture** (up to about 7 seconds), then **Regenerate** or **Import to project**.
- No image input and no training.
- The import puts the texture in a **Generated Face Masks** folder and adds a Face Mask material plus a Face Mask component on a scene object. The Inspector shows the component and the Preview shows the mask.

## Face Mask component settings

Texture assignment, anchor-point editing and Draw Mouth are covered in `../face-tracking-and-effects.md`. Blend Mode, Alpha, the teeth and lips fixes and the other settings are on the [component doc](https://docs.lensstudio.com/develop/capabilities/ar/face/face-mask).

## Known issues

None recorded yet.
