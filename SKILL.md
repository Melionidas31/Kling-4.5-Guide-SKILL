---
name: kling-4-5-prompting
description: Write, structure and debug prompts for the Kling 4.5 Preview AI video model, covering single-shot clips, multi-shot timed shot lists, image-to-video, spoken dialogue and the 480p draft to 1080p render workflow. Use when someone asks for a Kling 4.5 prompt, wants to turn a brief or storyboard into a Kling prompt, or wants to fix a Kling generation that came out wrong.
---

# Kling 4.5 prompting

This skill turns a creative brief into prompts that Kling 4.5 Preview can follow, and helps fix generations that miss the brief. It is an independent adaptation of a public prompt guide (see Credits at the end). It is not made by, or affiliated with, Kling AI, Kuaishou or MyClaw.

## Model facts to keep in mind

These are the facts as announced when the preview opened. Check the provider's own page before relying on them, because previews change.

- Kling 4.5 Preview opened to Kling subscribers on 14 December 2026. API access was limited to selected enterprise customers and developers at launch.
- One generation can run up to 45 seconds.
- Draft Mode renders a cheaper 480p preview; the final render is 1080p.
- Generated audio can include music, sound effects and lip-synced dialogue.
- Start frame and end frame support depends on the app or API provider you use.

## Core rules

1. **Write in screen order.** Describe what the viewer sees from the first frame to the last, in that order. Open with the subject and where it is, then the action, then how the shot ends.
2. **Tie every camera move to an action.** Do not write a camera move on its own. Say what the camera does because of what happens, and say where it stops. Example: "the camera tracks beside the cyclist and settles on a side view as she brakes."
3. **Name the sound.** Say what the viewer should hear and when: ambience, a specific sound effect on a specific action, music mood, or silence.
4. **Use light to sell materials.** A short lighting note helps textures read correctly (wet asphalt under neon, brushed steel under soft window light).
5. **One subject, one main beat per shot.** If a shot has two competing actions, split it into two shots.
6. **Keep identity details fixed.** For products and characters, state the details that must not change (logo position, colour, clothing, hair) and repeat them in every shot that shows the subject.

## Choosing a prompt format

Pick the format by how much control the user needs over the cuts.

| Situation | Format |
|---|---|
| One continuous shot, up to a few seconds of action | Single-shot prompt |
| Story matters more than exact framing | Story brief (beginning, middle, end; the model picks the cuts) |
| Exact framing and cut points matter (ads, product demos, music beats) | Timed shot list |
| The user has a reference image | Image-to-video prompt |
| Someone speaks on screen | Add a dialogue block to any of the above |

For an important clip, write both a story brief and a timed shot list from the same brief, draft both, and keep the one that lands better.

## Templates

### Single-shot

```
[Subject and setting]. [Action, in order]. Camera: [move], tied to [action], stopping at [end framing].
Lighting: [short note]. Sound: [ambience], [effect on key action].
Keep consistent: [identity details].
```

### Story brief

```
Duration: [N] s. Aspect ratio: [16:9 | 9:16 | 1:1].
Beginning: [setup in one or two sentences].
Middle: [main action].
End: [final image the viewer should remember].
Style and sound: [look, lighting, audio].
Keep consistent: [identity details].
```

### Timed shot list

```
Duration: [N] s total. Aspect ratio: [ratio].
Shot 1 (0 to a s): [framing]. [Main beat]. Sound: [...].
Shot 2 (a to b s): [framing]. [Main beat]. Sound: [...].
Shot 3 (b to N s): [framing]. [Main beat, final image]. Sound: [...].
Keep consistent: [identity details].
```

Timing rules:
- The ranges must start at 0, touch end to end with no gaps or overlaps, and finish exactly at the clip duration.
- Give each shot enough time for its beat. As a rough guide, a reveal or a product hero shot needs at least 2 to 3 seconds; a line of dialogue needs the time it takes to say it plus a short pause.
- For long clips (around 20 s and up), split the time into setup, action and ending blocks before writing shots.
- Check where the cuts actually fall in the draft before paying for the final render.

### Image-to-video

```
Use the uploaded image as the start frame.
Moves: [what moves and how].
Camera: [move], stopping at [end framing].
Stays the same: [elements that must not change].
End frame (if supported): [description or second image].
Sound: [...].
```

Describe only what changes. Restating everything in the image invites the model to redraw it.

### Dialogue block

```
[Speaker name/description] says: "[line]".
Pause.
[Next action or next speaker] says: "[line]".
```

- Always name who speaks, and keep each line in quotation marks.
- Leave a pause or an action between lines so the audio does not run together.
- If the last word gets cut off, start the line earlier in the clip or shorten it.

## Draft and iteration workflow

1. Draft at 480p with fixed settings: same model, provider, duration, aspect ratio, and seed if the provider exposes one.
2. Review the draft against this checklist:
   - Do the actions happen in the order written?
   - Do the cuts fall where the shot list says?
   - Does the subject keep its identity details in every shot?
   - Is the product or hero subject clearly readable in the final shot?
   - Does the sound land on the actions it belongs to?
   - Is every line of dialogue complete and lip-synced?
3. Change one instruction per revision, so you know which change fixed or broke the result.
4. Render the approved draft at 1080p. Some providers only allow the final render of a draft for a limited time, so check the provider's rule and do not leave an approved draft too long.

## Troubleshooting

| Problem in the draft | What to change |
|---|---|
| Hero subject shows up too briefly | Give it its own shot or a longer time range, and make it the final image |
| Colour, shape or logo drifts between shots | Add or repeat the "Keep consistent" line in every shot that shows it; use a reference image if possible |
| Camera wanders or never settles | Tie the move to an action and state the end framing |
| Actions happen out of order | Rewrite in strict screen order; split a crowded shot into two |
| Cuts land in the wrong place | Switch from a story brief to a timed shot list, then recheck the time ranges add up |
| Dialogue drowns out sound effects | Put the effect in a pause between lines, or lower the music mood ("quiet", "sparse") |
| Last word of a line is clipped | Start the line earlier or cut words |
| Lip-sync is off | Listen to the audio alone first; if the audio is right, simplify the speaker's movement during the line |

## How to respond when using this skill

1. If anything essential is missing, ask once for: clip duration, aspect ratio, text-to-video or image-to-video, and whether there is dialogue. Otherwise choose sensible defaults and state them.
2. Output the prompt in a code block so it can be copied as is.
3. For multi-shot prompts, show the timing check (for example "0-4, 4-10, 10-15 = 15 s").
4. Add a short review checklist for the draft.
5. Do not claim a feature is available on a specific provider unless the user confirms it or you have checked the provider's page.

## Credits

Adapted from "Kling 4.5 单镜头与多镜头视频提示词指南" (Kling 4.5 Single-Shot and Multi-Shot Video Prompt Guide) by Olivia Hart and the MyClaw editorial team, published 15 December 2026:
https://myclaw.ai/zh-CN/blog/kling-4-5-prompt-guide

Model facts are from Kling AI's announcement of Kling 4.5 Preview (14 December 2026). All wording, templates and examples here are written fresh; no text was copied or translated from the original article. All rights in the original article remain with its owners.
