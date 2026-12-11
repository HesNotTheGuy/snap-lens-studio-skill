# AI Edits

A Lens that applies **one fixed edit** to a photo the user takes: a new style, place, light, outfit or character. On device the user taps, the Lens freezes the camera frame, then applies the edit. It works on a **captured still**, not live video. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/ai-edits)

- **Surfaces:** Snapchat only. **Lens+ subscribers only** (`README.md`, cross-tool rules).
- **Where:** Lens Studio AI > GenAI Home Page, the AI Edits card (pencil-and-sparkles icon). The first visit shows an intro with example edits and **Try Now**.
- **New Effect:** Prompt (required), Surprise Me, Image Prompt (optional, **one** image; the text is still required).
- **Gallery** holds finished effects with Import buttons; **Search** finds effects by prompt.

## Limits and flow

- Previews take up to about 1 minute; **up to 10 previews per hour.** No training step.
- Write the prompt (or Surprise Me) > **Generate previews** > open the tile > edit and regenerate as needed (each run is a new Gallery effect) > **Import** / **Import to project**.
- The imported component already contains the generation flow, so Preview works right away: tap the Preview, or push to a device.

## Writing the prompt

Snap's tip: describe **one** edit, and name the look, place, light, outfit or character.

Snap's examples are one sentence of about 15-25 words. They open with an edit verb aimed at "the subject" (change the subject's ..., place the subject ..., render the subject as ..., turn the subject into ..., convert to ...) and are packed with concrete materials and colors. The categories match what Surprise Me inserts:
- **Selfie:** keep the photo, change the look (a two-tone shaggy haircut in a named color pair).
- **Scenes:** put the person somewhere (inside a blue glacier ice cave with light through the roof).
- **Style:** a new medium or finish (a white-line technical blueprint on cyan paper).
- **Lighting:** relight (a projector beam throwing film frames across the face).
- **Outfits:** clothes, an accessory or a costume (a tailored tweed check jacket over a cream shirt).
- **Camera:** a film or camera look (faded analog instant photo with grain and a green tint).
- **Characters:** turn the person into something else (an anthropomorphic raven).

## Image prompt

Optional, one image. Use it when a look is easier to show than to describe.

## Testing

- Lens Studio Preview only shows the default person. Use **Preview Lens** on a phone (with a Lens+ account) to test other people.
- No music, Music Lyrics or Face Animator in the project; they can block publishing.

## Known issues

None recorded yet.
