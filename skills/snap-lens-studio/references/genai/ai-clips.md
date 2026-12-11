# AI Clips

A Lens that turns **one user photo into a 5-second AI video** with a fixed, embedded prompt (one creative concept per Lens). It works on a captured photo. [Doc](https://docs.lensstudio.com/build-with-ai/genai-suite/ai-clips)

- **Surfaces:** Snapchat only. **Lens+ subscribers only** (`README.md`, cross-tool rules).
- **Where:** Lens Studio AI > GenAI Home Page; scroll for the card.

## Limits and flow

- Preview: up to about 1 minute. Training: up to about 1 minute, **max 1 model per 4 hours**.
- Prompt (Surprise Me available) and **Seed** > **Generate previews** > arrows through sample people > **Copy Settings** for variants > **Train the model** > **Import**.
- The component includes the logic, a hint and a default transition. A **Post Effects** checkbox adds cameras with post effects, as in AI Portraits (`chaining.md`).

## Writing the prompt

- **Direct it like a short film:** setup, main action, camera behavior, vibe, with a beginning, middle and end. Most inputs start as a still selfie, then something happens (a reveal, a transition, a sudden action), then it ends on a reaction, transformation or pose.
- **Order:** subject > action or change > camera move > tone.
- **Name the camera move:** static, zoom, pan, dolly.
- **Length:** under 15 words is the most surprising but inconsistent; **about 35-55 words** is the best balance; over 80 suits specific, robust concepts.
- "Make me ...", "I ...", "the person ..." and "a person ..." all mean the main subject. First person is the most flexible: "make me dance" works on pets too.
- Inputs vary (close selfies, full body, groups, pets); write prompts that still read on all of them.

Snap's template families:
- **Interaction:** an animal, person or thing enters and interacts with the subject, who reacts (a giraffe licking the subject's cheek).
- **Camera reveal:** a zoom-out or pan reveals a surprising place or scale (the subject is on a tightrope over a canyon).
- **Effects / transformation:** a material (liquid, light, smoke, particles) spreads over the subject's clothes and turns into a final material, with the face still recognizable (liquid chrome pouring over them).
- **Character transformation:** smoke, a flash or mist covers the subject, then clears to show new features or an outfit, with a lighting change.
- **Universal storytelling:** show the subject, then a camera move reveals the main change in a named atmosphere.

## Testing

Lens Studio Preview shows only the default person; test others on a phone. No music, Music Lyrics or Face Animator in the project.

## Known issues

Snap's general fix: simplify the motion, use fewer objects, tighten the setup, change the camera move, or add detail where it's thin. Put the key elements first.

- **Fine detail fades** → the camera is far from the subject.
- **Frame jumps** → big camera moves.
- **The story doesn't finish** → multi-step stories don't fit in 5 seconds.
- **A person appears in a photo that had none** → a human-focused prompt.
- Complex surreal interactions and subtle objects or emotions may be ignored.
