# 3D Capture

Rebuilds a **real object** as a **Gaussian splat** from a short video you record. On import, Lens Studio adds a scene object with a Gaussian Splatting visual. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/3d-capture)

- **Surfaces:** Snapchat and Spectacles; Camera Kit not supported.
- **Where:** near the end of the GenAI grid. If missing, install the 3D Capture plugin.

## Inputs and flow

- **Video:** about 30 seconds (typically 20-50 s and about 40 MB). Formats: `.webm`, `.mov`, `.mp4`, `.3gp`, `.hevc`, `.mkv`.
- **Object to select:** describe the object in text. **Generate Capture** draws a yellow box on the preview; if it picked the wrong thing, change the text and **Regenerate**.
- **Submit Selection** starts generation: about **10-15 minutes**. Then preview and **Import to Project**.

## Recording

- **Do:** shoot from every angle, stay far enough back to include some background, light the scene well, and use a **textured** background.
- **Avoid:** a plain white wall, shaking, getting too close, and letting the object leave the frame.

## Known issues

- **Training fails** → a plain white wall behind the object, so the camera positions can't be solved → record against a textured background.
- **Poor back or sides** → those sides weren't recorded → film from every angle.
