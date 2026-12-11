# Chaining GenAI effects through Render Targets

Each effect renders into its own Render Target, and that target becomes the next effect's input. Snap documents three chains (below), each with a video version on its page.

## Input hooks

| Effect | Where its input is set |
|---|---|
| Style Generator | the component's **Input Texture** (defaults to Device Camera Texture) |
| Face Generator | the **Face Crop Texture** asset (right-click it > Select): **Input Texture**, and **Tracking Scope** when the input isn't the camera |
| Face Animator | **Custom Input Texture** on, with the texture in its Texture field |
| A Render Target | **Clear Color Option = Texture**, **Input Texture** = the previous target |
| Garment | none documented; in Snap's chain it goes first |

## Style Gen with Face Gen & More

Snap's tutorial chains **Garment > Face Animator > Face Generator > Style Generator**. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/style-gen-and-more) (Snapchat; Camera Kit partial).

1. Import one effect from each tool.
2. Add an **Orthographic Camera** per effect ("Garment 1", "Face Animator 2", "Face Generator 3", "Style Generator 4").
3. Add a **Render Layer** per camera. Garment reuses the existing Orthographic layer. Assign each camera its layer in **two places**: the top-right dropdown and the **Layers** field.
4. Drag each effect, **with its parent Full Frame Region**, under its camera, and set the effect's render layer to match.
5. **Render Order:** Camera Object 0, then 1-4 in chain order (check under Scene in the Inspector).
6. Give each camera its own Render Target ("RT 1 Garment" ... "RT 4 Style Generator"). **RT 4 is the Capture Target and the Live Target.**
7. Feed the chain:
   - RT 4 and RT 3: Clear Color Option = Texture, Input Texture = the previous RT.
   - Face Animator: Custom Input Texture on, Texture = RT 1.
   - Face Generator: Face Crop Texture's Input Texture = RT 2.
   - Style Generator: Input Texture = RT 3.
8. Press **Reset** on the Preview.

Garment renders first and Style Generator last, so the style also lands on the garment.

## Animated Selfie Attachments & More

**Selfie Attachments + Head Generator** with **Style Generator** on top, plus a mouth-open **Zoom**. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/selfie-attachments-and-more)

1. Import all three. The two 3D imports share one camera: rename it `Camera 3D 1` and **Duplicate** it as `Camera 3D 2`.
2. `Camera 3D 2` gets a new Render Layer (both places) and Render Order 1. Keep the Head Generator on `Camera 3D 2` and the Selfie Attachment on `Camera 3D 1`; delete the duplicates.
3. Both 3D cameras draw into the **original Render Target**. Sharing one target saves performance.
4. Make **Render Target 2**, the Capture and Live Target, with Clear Color Option = Texture and Input Texture = the original target.
5. The Style Generator's ortho camera: Render Order 2, Render Target = RT 2. Style Generator Input Texture = the original target.
6. **Zoom:** install the Zoom Component, put it under the Orthographic Camera on its layer with Render Order 10, and set **Start Events = Mouth Opened**.

The style pass restyles the 3D props too. Scale the Head Generator to fit.

## Face effects on a generated image

To run Face Generator on an AI Portraits result instead of the camera ([doc](https://docs.lensstudio.com/build-with-ai/genai-suite/ai-portraits-and-more)):

1. Add a **Post Effects Camera** (Orthographic, Default layer, highest Render Order) and put the trained Face Generator effect under it.
2. Add a **Texture Tracking Scope** (Asset Browser + > Tracking). Face tracking doesn't follow a generated image without it.
3. Turn on **Post Effects** in the AI Portraits component to reveal the **AI Output** texture, and put AI Output into the Tracking Scope's Texture field.
4. Face Crop Texture: Input Texture = AI Output, Tracking Scope = the Texture Tracking Scope.
5. In AI Portraits' **Cameras with Post Effects** list, add the Post Effects Camera. Press Reset.

Color Correction and **Body Parallax** (Input Texture = a Screen Texture) go under the same camera. AI Clips uses the same Post Effects mechanism. To swap AI Portraits' transition, turn on **Change Transition** and link a Transitions Library prefab's parent object.

## Putting a garment over a styled frame

The **Garment Transfer** custom component (not a GenAI generator) moves a garment from a reference photo onto the user live. [Doc](https://docs.lensstudio.com/develop/capabilities/ar/try-on/garment-transfer)

- It outputs a **full-screen image**, which hides anything rendered before it. Either render other effects after it, or set its **Target Image** to a Render Target that holds the earlier effects; then the garment sits on top of the styled frame.
- Inputs: Auto Run (every frame or on tap), Run Mode (adapt to device or optimize speed), Target Image, Garment Image, Garment Mask (white = garment).
- Limits: one person; upper-body, fitted garments; the reference shows a person facing the camera with hands at their sides.
- It is heavy, so keep the effects beside it cheap.

## Known issues

- Face Animator's **Show Camera Roll** logic doesn't handle complex camera and effect setups. Turn it off in chains.
- A Style Generator effect at the end of a chain draws over the **Snapchat watermark**. The watermark is a legal requirement; Snap says a fix is in progress.
- Press **Reset** on the Preview after rewiring a chain.

## Performance

- **A Style Generator import is an ML Component.** Snap's SnapML guide recommends one ML Component per Lens (`../snapml-and-generative-ai.md`), so check frame rate on a phone when a chain stacks trained effects.
- **Face Animator needs a strong device.** Low-end phones show a gray fallback screen with an "unsupported" message.
- **Share Render Targets** between 3D cameras where you can, as the Selfie Attachments chain does.
- **3D Asset quality** (Low / Medium / High / Max at import) trades polygons and texture size against Lens size.
