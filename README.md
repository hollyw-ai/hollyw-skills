# hollyw skills

Agent skills for [hollyw ai](https://hollyw.app): generate AI videos and images, swap a character into a video, upscale, and cut long videos into shorts, all through the hollyw API.

Works with any agent that reads `SKILL.md` skills: Claude Code, Pi, Hermes Agent, OpenClaw, DeepSeek Harness, Codex and others.

| Skill | What it does |
|---|---|
| [hollyw-video](skills/hollyw-video/SKILL.md) | Generate AI videos from a text prompt or reference images with the hollyw API (Seedance, MAGI-2, Wan, MiniMax) |
| [hollyw-image](skills/hollyw-image/SKILL.md) | Generate or edit images with the hollyw API (Nano Banana, Seedream, GPT Image, Midjourney) |
| [hollyw-shorts](skills/hollyw-shorts/SKILL.md) | Cut a long video or a YouTube link into vertical short clips with captions using hollyw OpenShorts |
| [hollyw-swap](skills/hollyw-swap/SKILL.md) | Swap a whole character into an existing video with the hollyw API (the person in the clip becomes the one in your photo) |
| [hollyw-upscale](skills/hollyw-upscale/SKILL.md) | Upscale videos to 1080p or 4K and images to higher resolution with the hollyw API |

## Install

```bash
npx skills add hollyw-ai/hollyw-skills      # skills.sh (Claude Code, Codex, Cursor...)
pi install npm:hollyw-skills                # Pi
```

Or copy a folder from `skills/` into your agent's skills directory.

You need an API key from https://hollyw.app/developers: `export HOLLYW_KEY=hk_...`

## Links

- Website: https://hollyw.app
- API docs: https://hollyw.app/developers
- Contact: contact@hollyw.app

These skills are instructions only; hollyw ai is a hosted service.
