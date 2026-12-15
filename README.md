# Kling 4.5 Guide SKILL

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Model: Kling 4.5 Preview](https://img.shields.io/badge/Model-Kling%204.5%20Preview-blue)
![Works with: Claude](https://img.shields.io/badge/Works%20with-Claude-orange)

A free, English prompt-writing skill for the **Kling 4.5 Preview** AI video model.
Drop it into Claude as a skill, or read it as a one-page cheat sheet.

> Independent community project. Not made by, endorsed by, or affiliated with Kling AI, Kuaishou or MyClaw.
> Adapted with credit from a guide by **Olivia Hart / MyClaw** (see [Credits](#credits)).

## Contents

- [What it covers](#what-it-covers)
- [Repository layout](#repository-layout)
- [Install](#install)
- [How to use](#how-to-use)
- [Quick example](#quick-example)
- [Model facts](#model-facts)
- [Credits](#credits)
- [Contributing](#contributing)
- [License](#license)

## What it covers

| Topic | What you get |
|---|---|
| Single-shot prompts | Write events in screen order, starting with subject and setting |
| Camera control | Tie every move to an action and give it a stop point |
| Multi-shot clips | Story brief vs timed shot list, with timing math that adds up |
| Image-to-video | Start frame, end frame, what moves and what must stay the same |
| Dialogue | Named speakers, quoted lines, pauses, lip-sync checks |
| Workflow | 480p draft, one change per revision, then 1080p render |
| Troubleshooting | A table of common draft problems and what to change |

## Repository layout

```
Kling-4.5-Guide-SKILL/
├── SKILL.md                                  The skill (frontmatter + instructions)
├── examples/
│   ├── single-shot.md                        One continuous product shot
│   ├── timed-shot-list.md                    Story brief vs timed shot list for a 15 s ad
│   └── image-to-video-and-dialogue.md        Animating a still with two speakers
├── LICENSE                                   MIT
└── README.md
```

## Install

### Claude Code

Clone the repo into your personal skills folder:

```bash
git clone https://github.com/Melionidas31/Kling-4.5-Guide-SKILL.git ~/.claude/skills/kling-4-5-prompting
```

Or into one project only:

```bash
git clone https://github.com/Melionidas31/Kling-4.5-Guide-SKILL.git .claude/skills/kling-4-5-prompting
```

### Claude apps (claude.ai, desktop, mobile)

1. On this page, click **Code > Download ZIP**.
2. In Claude, open **Settings**, find **Skills** (under Capabilities) and upload the ZIP.
3. Start a new chat and ask for a Kling 4.5 prompt.

Skill uploads depend on your Claude plan and settings.

### Any other AI chat

Open [SKILL.md](SKILL.md), copy the whole file, paste it into the chat as context, then describe the clip you want.

## How to use

Ask in plain words. For example:

- "Write a 15 second 9:16 Kling 4.5 prompt for a coffee shop ad, as a timed shot list."
- "Turn this storyboard into a Kling 4.5 prompt: ..."
- "My Kling draft keeps changing the logo colour between shots. Fix the prompt."
- "Animate this photo with Kling 4.5. The man waves and says hello."

The skill will:

1. Ask once for anything essential (duration, aspect ratio, text or image input, dialogue) or state the defaults it picked.
2. Give the prompt in a copy-ready code block.
3. Show the timing check for multi-shot prompts (for example `0-4, 4-10, 10-15 = 15 s`).
4. Add a short checklist for reviewing the 480p draft.

## Quick example

```
Duration: 8 s. Aspect ratio: 9:16.
Shot 1 (0 to 3 s): close-up of a hand placing a glass bottle of cold brew on a marble counter. Sound: a soft clink.
Shot 2 (3 to 8 s): the camera pulls back as condensation runs down the bottle, stopping on a medium shot with the label centred. Sound: quiet cafe ambience.
Keep consistent: amber glass, white label with a black coffee bean logo.
```

More in [examples/](examples/).

## Model facts

From Kling AI's announcement on 14 December 2026:

- Kling 4.5 Preview is open to Kling subscribers; API access was limited to selected enterprise customers and developers at launch.
- Up to 45 seconds per generation.
- Draft Mode renders a cheaper 480p preview; the final render is 1080p.
- Audio can include music, sound effects and lip-synced dialogue.

This is a preview, so limits and features may change. Check your provider's current docs.

## Credits

This skill is adapted from:

- **"Kling 4.5 单镜头与多镜头视频提示词指南"** (Kling 4.5 Single-Shot and Multi-Shot Video Prompt Guide)
  by **Olivia Hart** and the **MyClaw** editorial team, 15 December 2026.
  https://myclaw.ai/zh-CN/blog/kling-4-5-prompt-guide
- Kling AI, *Kling 4.5 Preview is now live*, 14 December 2026.
  https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access

All text, templates and examples in this repo were written fresh in English. Nothing was copied or translated word for word from the original article, which remains the property of its owners. If you are the original author and want the credit changed or this repo taken down, please open an issue.

## Contributing

Found a prompt pattern that works better, or a limit that changed? Open an issue or a pull request. Please do not add text copied from paid or copyrighted guides.

## License

[MIT](LICENSE) for the content of this repository only.
