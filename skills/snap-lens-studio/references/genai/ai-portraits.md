# AI Portraits

A Lens that generates a **new still image of the user** from three prompt fields: **Person, Action, Scene**. Snapchat calls these "AI Snaps". It works on a captured photo, not live. The import is a ready Lens with logic, a hint and a default transition; a tap on Preview triggers generation. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/ai-portraits)

- **Surfaces:** Snapchat only.
- **Where:** Lens Studio AI > GenAI Home Page; scroll for the card. Creation Panel, Gallery and Search.

## Inputs, limits, times

- **Person:** looks, clothes, hair, accessories, hats. **Action:** standing, sitting, dancing, running. **Scene:** mood, background, aesthetic. Snap says filling all three gives the best structure.
- **560 characters total** across the three fields; a counter shows usage, and text past the limit is cut off.
- **Seed** and Surprise me buttons.
- Preview: up to about 1 minute. Training: up to about 3 hours, **max 1 model per 4 hours.**
- Optional 1-5 star rating of previews, as feedback.

Flow: fill the fields and seed > **Generate previews** > arrows through the sample people (the original photo is bottom-right) > **Copy Settings** for variants > **Train the Model** > **Import**.

## Writing the prompt

- **Full sentences, not comma lists.** Snap says a literary style gives more refined output; separate ideas with periods or semicolons. Example shape: an action-camera, motion-blur selfie of a person surfing big waves, then a second sentence about the wetsuit.
- **No weighting.** The first phrase carries the most weight, so word order is the emphasis tool: leading with "shot of a person in a forest" and leading with an "art style composition" of a big forest give different results.
- **Gender-neutral words** ("person", "they"; not man, woman, boy, girl, his, her, king, queen), so the Lens works for everyone. Snap ties this to the Lens's success.
- **Text in the image:** put it in quotes (`graffiti text "Hello" on the wall`). Upper and lower case both work.

## Customization

Transition swap, post effects, Face Generator on the generated image, Color Correction and Body Parallax: `chaining.md`, "Face effects on a generated image".

## Known issues

- **Limited realism around hands, hair and objects** → no occlusion handling.
- **A cartoon style doesn't come through** → cartoon styles aren't supported.
- **Face tracking locks onto an animal** → an animal concept in the prompt.
