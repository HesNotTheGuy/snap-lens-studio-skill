# Face Animator

A trained model that animates the user's mouth, face and head to mimic footage you upload: a music video, a movie scene, someone singing or pulling faces. It transfers motion; it doesn't style anything. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/face-animator)

- **Surfaces:** Snapchat only.
- **Where:** Lens Studio AI > GenAI Home Page; scroll for the card.

## Inputs, limits, times

- Video: **.mp4 or .mov, under 20 MB. Only the first 20 seconds are used.**
- **Upload Video**, then **Process Video**. If no face is found you get an error image; try another clip.
- Preview: up to about 3 minutes, **max 5 previews at once**.
- Training: up to about **7 hours**, **max 2 trainings at once**.
- On import, a pop-up lets you keep or drop the clip's original audio.

## Component settings

- **Show Camera Roll** (on by default): users can pick a photo from their gallery to animate.
- **Custom Input Texture:** your own texture with a face to animate.
- **Start Event:** Lens start by default; any event works.

## Source video

- One person, face visible and in frame the whole time, large in frame.
- No extreme head turns or camera motion.
- Recording your own: about two arm-lengths away, whole head in frame, hair tied back, brows, eyes and mouth uncovered.
- Keep the shoulders still; Snap suggests pinning your elbows to a chair back or a wall.
- Even light on the face (no hard shadows or glare), plain background.

## Known issues

- **Gray "unsupported" screen** → low-end Android and iOS phones can't run it → no fix; it needs a strong device.
- **Show Camera Roll misbehaves in chains** → its built-in logic doesn't handle complex camera and effect setups → turn Show Camera Roll off there (`chaining.md`).
- **Publishing blocked** → Face Animator isn't allowed in AI Clips, AI Edits, AI Photo Duo, AI Video Transform or Dreams Animated projects → remove it.
