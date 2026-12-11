# SnapML & Generative-AI Authoring in Lens Studio

Lens Studio ships two distinct machine-learning capability families, and keeping them mentally separate is the single most important thing when working in this area. **SnapML** is *bring-your-own-model* custom ML: you train a model somewhere else (PyTorch, TensorFlow, Roboflow), import it as `.onnx` or `.tflite`, and run it on-device through an **ML Component**. It arrived in **Lens Studio 3.0**. The **GenAI Suite** is a set of Snap-hosted, cloud-backed *authoring* tools inside Lens Studio that turn text/image prompts into ready-to-ship assets or ML effects; it graduated from Beta with **Lens Studio 5.0**, and under the hood its generators are themselves "Powered by proprietary SnapML technology." The mental model to hold: SnapML is the *runtime* for classic hand-built models; GenAI is a *content pipeline* that frequently *emits* SnapML models and assets which then run through that same runtime. Sources: [SnapML Overview](https://docs.lensstudio.com/develop/capabilities/snapml/ml-overview), [GenAI Suite blog](https://ar.snap.com/blog/genai-suite-lens-studio-5.0).

> **Platform / version context.** Mainline current is **Lens Studio 5.25.1** (Nov 30, 2026; patch on 5.25.0). 5.25 adds **AI Edits** and **Dreams Animated** (both produce Lenses only Lens+ subscribers can use) and an **Animated** model type in Face Generator — see `genai/README.md`. 5.24 (Sep 10, 2026) added two GenAI plugins: **AI Video Transform** (community Video2Video lenses that transform user-recorded video with a text prompt or effect) and **AI Photo Duo** (images featuring two selected identities, prompt templates, optional pose references). **Spectacles (2024) development is pinned to Lens Studio 5.15.x**, not mainline — do not assume mainline features exist there. Prefer unversioned `docs.lensstudio.com/...` doc URLs (the Nov 2026 home of the docs) over versioned `/x.y.z/...` paths. Sources: [Release Notes](https://lensstudio.com/download), [lensstudio.com/download](https://lensstudio.com/download).

---

# PART A — SnapML (custom models)

## What is possible

Import your own trained model and use it on-device for: **classification, object detection, style transfer, custom segmentation, ground segmentation, keyword detection, and multi-object detection**; on Spectacles you additionally get **pose estimation**. Snap ships **7 starter templates** — Classification, Object Detection, Style Transfer, Custom Segmentation, Ground Segmentation, Keyword Detection, and Multi Object Detection — plus a **Model Zoo** of pre-built example models downloadable from the in-app **Asset Library** (Object Detection sets: Household Objects, Animal, Sport, Road Attributes; Segmentation: Toilet/Cat/Dog; a Style Transfer example). An **8th template, Multi Class Classification**, was added later specifically to demonstrate quantized models (see [Quantization](#quantization)). Sources: [SnapML Overview](https://docs.lensstudio.com/develop/capabilities/snapml/ml-overview), [Model Zoo](https://docs.lensstudio.com/develop/capabilities/snapml/model-zoo).

**Model formats.** Exactly two import formats: **`.onnx` (ONNX)** and **`.tflite` (TensorFlow Lite)**. Train in PyTorch, TensorFlow, Roboflow, or anything ONNX-compatible — there is no proprietary Snap format. Source: [SnapML Overview](https://docs.lensstudio.com/develop/capabilities/snapml/ml-overview).

**Size budget.** You get **up to 10 MB of SnapML assets**, and — this is the crucial optimization detail — **Custom ML and Remote Storage assets do NOT count toward the Lens's total size limit** (verbatim: "Custom ML and Remote Storage Assets do not count towards the total size limit"). So a 10 MB model sits *on top of* the base Lens budget (Lens total size target **< 8 MB**; RAM **< 150 MB**). Compression is offered at import time. Sources: [ML Component Overview](https://docs.lensstudio.com/develop/capabilities/snapml/ml-component-overview), [Performance & Optimization guide](https://docs.lensstudio.com/publish/performance-and-optimization/performance-optimization-guide).

## Key components, assets & APIs

**The ML Component** is the runtime object. Attach it to a Scene Object via the Objects panel `+` → **ML Component**, or by dragging the model into the Asset Browser. Inspector settings (all UI-verified):

- **Input** — shape (**Width, Height, Channels**; Width/Height editable, Channels not); an *Input Transformer* (Stretch, Horizontal/Vertical alignment, FlipX, FlipY, Rotation, Fill Color); and **Scale** and **Bias** normalization (per-channel if channels ≤ 4). If channels ≤ 4 you may feed a **Texture** in directly.
- **Output** — read-only shape, a transform source (pick an Input), Scale/Bias, and a **"Create Output Texture"** button (channels ≤ 4).
- **Component-level** — **Render Order**, **Model** (the MLAsset), **Auto build**, **Auto run**.

Source: [ML Component Overview](https://docs.lensstudio.com/develop/capabilities/snapml/ml-component-overview).

**Scripting API — `Built-In.MLComponent`.** The API is what lets you push inference *off the critical render path* so the Lens keeps drawing frames. Confirmed methods and signatures:

- `build(placeholders: BasePlaceholder[])` — build once all placeholders are set. Async variant **`buildAsync(placeholders)`** returns a Promise.
- `runImmediate(sync: boolean)` — run once, synchronously or asynchronously.
- `runScheduled(recurring: boolean, startTiming: FrameTiming, endTiming: FrameTiming)` — schedule inference between two frame-timing points.
- `getInput(name)` / `getOutput(name)` — get placeholders; **tensor data is exposed as a `Float32Array` and must be mutated in place.**
- Callbacks: **`onLoadingFinished`**, **`onRunningFinished`**, **`onLoadingFailed(error)`**, **`onRunningFailed(error)`**.
- **`FrameTiming`** enum values: **`Update`, `LateUpdate`, `OnRender`, `None`**.

Sources: [MLComponent API](https://docs.lensstudio.com/api/lens-scripting/MLComponent), [Scripting ML Component](https://docs.lensstudio.com/develop/capabilities/snapml/scripting-ml-component).

**The Compatibility Table** is how you diagnose on-device cost *before* shipping. On import (or via the MLAsset Inspector) Lens Studio shows a table listing every layer/Op and whether it is supported across the available inference backends — **CPU, iOS GPU, Android GPU, and the iOS inference accelerator / Neural Engine**. A **green** button means all layers are supported; **red** means unsupported layers (hover the warning to get the offending layer name). Unsupported Ops force **CPU fallback** or block acceleration entirely, and that is the number-one cause of slow ML Lenses. *(The four backend columns are drawn from the Inspector UI and export docs, not enumerated in the Overview body text — treat the exact column set as UI-verified.)* Sources: [SnapML Overview](https://docs.lensstudio.com/develop/capabilities/snapml/ml-overview), [Export from PyTorch](https://docs.lensstudio.com/develop/capabilities/snapml/export-from-pytorch).

## How to build it

1. **Pick a starting point** — a template, a Model Zoo model, or your own trained network. Train in PyTorch/TensorFlow/Roboflow and export to `.onnx` or `.tflite`.
2. **Export correctly (PyTorch → ONNX).** Fix input shapes at export — **you cannot change them after import**. Use **`opset_version=11`** if any layer uses `align_corners=True` (default opset 9 lacks that parameter). Use **`align_corners=True`** wherever you use bilinear interpolation — *but* the **iOS inference accelerator does not support `align_corners=True`**, so prefer nearest-neighbor or transposed convolution if you need that accelerator. Inspect the graph with **Netron** to catch unsupported ops by name. Source: [Export from PyTorch](https://docs.lensstudio.com/develop/capabilities/snapml/export-from-pytorch).
3. **Import** the model. Read the **Compatibility Table** — resolve red/unsupported layers before proceeding. Accept compression if offered.
4. **Attach an ML Component** and wire up the model. **Lens Studio textures live in `[0,255]`;** if your model was trained on whitened `[-1,1]` or `[0,1]` input, set the correct **Scale/Bias** in the ML Component or your colors/results will be wrong.
5. **Drive inference from script.** Use `getInput`/`getOutput`, mutate the `Float32Array` in place, `build()`/`buildAsync()`, then `runImmediate(false)` or `runScheduled(...)` for async, off-frame execution. Hook `onRunningFinished` to read results and `onLoadingFailed`/`onRunningFailed` to handle errors.

<a name="quantization"></a>
**Quantization.** SnapML supports **quantized models** via a **post-training quantization pipeline in Lens Studio** (Python libraries) and quantized-model support **in the TensorFlow Lite importer**; the **Multi Class Classification template** (with quantized training code on GitHub) demonstrates the flow. Stated benefits are qualitative — **"fast inference speed," "small model size," "increased power efficiency"** (from reduced size plus faster fixed-point computation and less memory bandwidth). There is **no specific size-reduction percentage** in the docs (do not claim "~50% smaller"), and the exact Lens Studio minor version that introduced quantization is **not stated** (5.x, open flag). Sources: [SnapML Quantization Support](https://ar.snap.com/snapml-quantization-support), [Multi Class Classification template](https://docs.lensstudio.com/develop/capabilities/snapml/multi-class-classification).

## Best practices

- **Limit the Lens to one ML Component** for optimal performance (official recommendation, verbatim).
- Target **30 FPS**; keep it **above 15 FPS** on most devices; high-end hardware can reach ~60 FPS.
- Use tiny/small model variants (e.g. **YOLOv7-tiny**) and reduce input resolution (e.g. **224×224**) to trade quality for speed.
- **Quantize**, and keep the model **< 10 MB**.
- Run inference **async / off-frame** (`runImmediate(false)` or `runScheduled`) whenever every-frame realtime is not required.
- Verify the **Compatibility Table is green** before shipping.

Sources: [Performance Optimization guide](https://docs.lensstudio.com/publish/performance-and-optimization/performance-optimization-guide), [SnapML on Spectacles](https://developers.snap.com/spectacles/about-spectacles-features/snapML).

## Common pitfalls

- **Red Compatibility Table → CPU fallback → frame drops.** Unsupported Ops are the main performance killer; resolve them at export/import time.
- **Wrong Scale/Bias → garbled output or wrong colors.** Symptom of a `[0,255]`-vs-`[-1,1]`/`[0,1]` mismatch between Lens Studio textures and how the model was trained.
- **Unsupported Op → import warning.** Use Netron to find it by name before you import.
- **Trying to change input shape after import** — impossible; shapes are fixed at export.
- **Multiple ML Components** — degrades performance; consolidate to one.
- **Publishing lag:** "It might take longer for your SnapML Lenses to be reviewed." SnapML Lenses deploy to **Snapchat, Camera Kit, and Spectacles** (the Overview's "Supported on" badge lists only Snapchat + Camera Kit; Spectacles support is documented on its own page). Sources: [SnapML Overview](https://docs.lensstudio.com/develop/capabilities/snapml/ml-overview), [SnapML on Spectacles](https://developers.snap.com/spectacles/about-spectacles-features/snapML).

## SnapML on Spectacles (2024) — key divergences

Spectacles supports **object detection (YOLOv7), classification, semantic segmentation, style transfer, and pose estimation**. Keep the model **under 10 MB** and prefer low-op-count models. **Limit detection to 3–5 objects simultaneously** (up to ~10 with adequate performance). **NMS (non-max suppression) is excluded from the ONNX graph and re-implemented in Lens Studio using JavaScript.** Spectacles 2024 is **pinned to Lens Studio 5.15.x** — do not assume mainline behavior. Source: [SnapML on Spectacles](https://developers.snap.com/spectacles/about-spectacles-features/snapML).

---

# PART B — GenAI Suite (generative-AI authoring, Lens Studio 5.x)

The GenAI Suite (**Lens Studio 5.0+**) is a set of Snap-hosted generators that turn text and image prompts into Lens-ready assets or trained ML effects. Generation runs in **Snap's cloud** (sign-in required; not offline); the *output* is what runs on device. Root: [GenAI Suite blog](https://ar.snap.com/blog/genai-suite-lens-studio-5.0).

**Per-tool detail lives in `genai/`.** Start at `genai/README.md` (where each tool lives, which one to pick, the shared generate → preview → train → import flow, cross-tool rules and rate limits). Then:

- `genai/chaining.md` — stacking effects through Render Targets, and performance.
- One file per generator: Style Generator, Face Generator, Face Mask, Garment, Selfie Attachments, Head and Body Generators, Face Animator, Character Skin, AI Edits, AI Portraits, AI Photo Duo, AI Clips, AI Video Transform, Dreams Animated, 3D Asset, 3D Capture, Texture, Character Animation, Lens Icon, and Lens Studio AI (Easy Lens chat + AI Enabled Components).

Where the two families meet:

- **Trained GenAI effects run on device.** A Style Generator import is an ML Component holding the trained model; Face Generator, Face Animator and Character Skin Generator are trained too. Part A's "one ML Component per Lens" advice is the reason to check frame rate on a phone when you stack them (`genai/chaining.md` § Performance).
- **Don't conflate the two.** Model Zoo and the 7/8 templates are hand-built classic SnapML models; the GenAI generators are hosted services that *emit* models and assets.

---

## Quick reference — version flags

- **SnapML introduced:** Lens Studio **3.0** (confirmed verbatim).
- **Quantization** (post-training pipeline + TFLite importer support + Multi-Class Classification template): **5.x, exact minor not stated** (open flag). No "~50% smaller" figure exists in the docs.
- **GenAI Suite** (Easy Lens, Face/Texture/3D generators, AI-Enabled Components, Creator Mode) and **native TypeScript**: Lens Studio **5.0**.
- **Spectacles 2024 SnapML:** pinned to Lens Studio **5.15.x**; NMS re-implemented in JS; models < 10 MB; detect 3–5 (up to ~10) objects.
- **AI Video Transform, AI Photo Duo:** Lens Studio **5.24**. **AI Edits, Dreams Animated, Animated Face Gen:** **5.25**.
- **Mainline current:** Lens Studio **5.25.1** (Nov 30, 2026; patch on 5.25.0 of Nov 16).

## Go deeper

- [SnapML Overview](https://docs.lensstudio.com/develop/capabilities/snapml/ml-overview) — capabilities, templates, formats, Compatibility Table, publishing.
- [ML Component Overview](https://docs.lensstudio.com/develop/capabilities/snapml/ml-component-overview) — Inspector settings, Input/Output, size rules.
- [MLComponent API](https://docs.lensstudio.com/api/lens-scripting/MLComponent) & [Scripting ML Component](https://docs.lensstudio.com/develop/capabilities/snapml/scripting-ml-component) — build/run methods, callbacks, FrameTiming.
- [Export from PyTorch](https://docs.lensstudio.com/develop/capabilities/snapml/export-from-pytorch) — opset, align_corners, Scale/Bias, Netron.
- [Performance & Optimization guide](https://docs.lensstudio.com/publish/performance-and-optimization/performance-optimization-guide) — FPS targets, size budget, the "does not count" rule.
- [SnapML on Spectacles](https://developers.snap.com/spectacles/about-spectacles-features/snapML) — Spectacles-specific limits and NMS-in-JS.
- `genai/README.md` — the GenAI Suite tools, with a doc link in each per-tool file.
