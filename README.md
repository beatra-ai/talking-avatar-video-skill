# Talking Avatar Video Skill

English | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

> 👉 See also [Multilingual Voiceover Skill](https://github.com/beatra-ai/multilingual-voiceover-skill)

Turn one portrait and a short script into a talking avatar video, from inside Claude Code, Cursor, Codex, Windsurf, Cline, or OpenClaw.

> [!IMPORTANT]
> Rendering needs a [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=talking-avatar-video-skill) account and uses credits. The skill itself is free to install.

| Question | Answer |
| --- | --- |
| **What it does** | Turn one portrait and a short script or speech track into a directed talking-avatar video for explainers, announcements, lessons, and product messages. |
| **Models** | MiniMax Speech 2.8 HD, MiniMax Speech 2.8 Turbo, Doubao Seed TTS 3.0, Doubao Seed TTS 2.0, ElevenLabs v4 Turbo, ElevenLabs v4, Wan 3.0 Video, Wan 2.7, MiniMax H3, HappyHorse 1.1, Seedance 2.0 Mini, Seedance 2.0 Fast, Seedance 2.0, Wan 3.0 Video Prime, Seedance 2.5, HappyWan, HappyWan Prime |
| **Requirements** | Python 3.10+ and an agent that loads `SKILL.md` |
| **Cost** | Free to install. New Beatra accounts include 600 starter credits (no card required, non-expiring). One-time purchases with no auto-renewal: Starter $9.90 (17,000 credits, 30 days) or non-expiring top-up packs from $5 (7,500 credits). Paid steps run only when you ask for that render or approve its price card. |
| **Works with** | Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="A fictional presenter portrait (left) and a frame from the talking-avatar clip it became (right), driven by a short synthesized English line. AI-generated with Beatra."></p>

*A fictional presenter portrait (left) and a frame from the talking-avatar clip it became (right), driven by a short synthesized English line. AI-generated with Beatra.*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`talking-avatar-video`](skills/talking-avatar-video) | [SKILL.md](skills/talking-avatar-video/SKILL.md) | 0.4.1 |

This repository is published automatically from [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/talking-avatar-video). Report issues there.

## Install

Connect Beatra's remote MCP server directly (browser sign-in with standard MCP OAuth, or [device authorization](https://docs.beatra.ai/en/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=talking-avatar-video-skill) on SSH/containers):

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

With the [`skills`](https://skills.sh) CLI:

```bash
npx skills add beatra-ai/talking-avatar-video-skill
```

As a Claude Code plugin:

```bash
claude plugin marketplace add beatra-ai/talking-avatar-video-skill
claude plugin install talking-avatar-video@talking-avatar-video-skill
```

As a Codex plugin:

```bash
codex plugin marketplace add beatra-ai/talking-avatar-video-skill
codex plugin add talking-avatar-video@talking-avatar-video-skill
```

As a GitHub Copilot CLI plugin:

```bash
copilot plugin marketplace add beatra-ai/talking-avatar-video-skill
copilot plugin install talking-avatar-video@talking-avatar-video-skill
```

As a Gemini CLI extension:

```bash
gemini extensions install https://github.com/beatra-ai/talking-avatar-video-skill
```

As an Antigravity CLI plugin:

```bash
agy plugin install https://github.com/beatra-ai/talking-avatar-video-skill
```

With the GitHub CLI:

```bash
gh skill install beatra-ai/talking-avatar-video-skill talking-avatar-video
```

Or clone this repository and copy `skills/talking-avatar-video` into `~/.claude/skills/` for Claude Code,
`~/.cursor/skills/` for Cursor, `~/.agents/skills/` for Codex, `~/.codeium/windsurf/skills/` for Windsurf,
`~/.cline/skills/` for Cline, or `~/.openclaw/skills/` for OpenClaw.

Or paste this into your agent:

```text
Install the talking-avatar-video skill from https://github.com/beatra-ai/talking-avatar-video-skill (folder skills/talking-avatar-video), then follow its SKILL.md to connect my Beatra account.
```

Tested in clean-room CI: Antigravity CLI (2026-11-09).

## Examples

<p align="center"><img src="assets/preview.webp" width="800" alt="A 6-second talking-avatar clip made from one fictional portrait and a synthesized line: &quot;Hi! In thirty seconds, I&#x27;ll show you how our new planner app saves your mornings.&quot; AI-generated with Beatra."></p>

[▶ Watch the full video (MP4)](assets/full.mp4)

*Full talking-avatar clip with voice: a fictional product educator says "Hi! In thirty seconds, I'll show you how our new planner app saves your mornings." AI-generated with Beatra.*

Ask your agent:

```text
Use ./presenter.jpg as the presenter and have her say this line to camera in a warm, natural voice: "Hi! In thirty seconds, I'll show you how our new planner app saves your mornings." Keep the shot steady and the expression friendly.
```

Prompt:

```text
A friendly presenter speaks directly to camera with a warm, natural delivery: steady eye line into the lens, restrained friendly expression, subtle natural head movement and occasional blinks, relaxed shoulders. Locked-off stable camera, plain studio background stays unchanged, same face, hair and green sweater throughout.
```

## Inputs and outputs

| | Type | Formats | Specifications |
| --- | --- | --- | --- |
| **Input** | Image — One portrait of the presenter | JPG, PNG | 1 image per request |
| **Input** | Text — A short script to narrate | — | — |
| **Input** | Audio — Speech track you recorded (optional) | MP3, WAV | 2–15 s; up to 15 MB each |
| **Output** | Video — Talking-head presenter clip driven by the speech | MP4 | 1 video per request; up to 120 s |
| **Output** | Audio — Narration made from your script | MP3 | — |

## Technical Specifications & Output Limits

As of 2026-12-09. Live list: https://docs.beatra.ai/en/docs/models

- **Uploads** — up to 100 MB per file; the per-model input limits below also apply
- **Text to speech** — 6 models (MiniMax Speech 2.8 HD, MiniMax Speech 2.8 Turbo, Doubao Seed TTS 3.0, Doubao Seed TTS 2.0, ElevenLabs v4 Turbo, ElevenLabs v4); FLAC, MP3, OPUS, PCM, WAV; 101 languages; sample rates 8, 16, 22.05, 24, 32, 44.1 kHz; up to 10000 characters per request
  - Languages (ISO 639 codes): zh, yue, en, es, fr, ru, de, pt, ar, it, ja, ko, id, vi, tr, nl, uk, th, pl, ro, el, cs, fi, hi, bg, da, he, ms, fa, sk, sv, hr, fil, hu, no, sl, ca, nn, ta, af, am, as, ast, az, be, bn, bs, ceb, ckb, cy, et, fuv, gl, gu, ha, hy, ig, is, jv, ka, kam, kea, kk, km, kn, ky, lb, lg, ln, lo, lt, luo, lv, mi, mk, ml, mn, mr, mt, my, ne, nso, ny, oc, ory, pa, ps, sd, sn, sq, sr, sw, te, tg, umb, ur, uz, wo, xh, yo, zu
- **Reference to video** — 11 models (Wan 3.0 Video, Wan 2.7, MiniMax H3, HappyHorse 1.1, Seedance 2.0 Mini, Seedance 2.0 Fast, Seedance 2.0, Wan 3.0 Video Prime, Seedance 2.5, HappyWan, HappyWan Prime); 480p to 4K; 2–45 s; aspect ratios 16:9, 1:1, 3:4, 4:3, 9:16, 21:9, 4:5, 5:4, 9:21; MOV, MP4
  - 4K: Seedance 2.0, up to 15 s
  - 45 s: HappyWan, HappyWan Prime, up to 1080p
  - Native audio: Wan 2.7, MiniMax H3

## Why use Beatra instead of calling model APIs directly

- **One account for every model this skill uses** — Text to speech 6; Reference to video 11 (MiniMax Speech 2.8 HD, MiniMax Speech 2.8 Turbo, Doubao Seed TTS 3.0, Doubao Seed TTS 2.0, ElevenLabs v4 Turbo, ElevenLabs v4, Wan 3.0 Video, Wan 2.7, MiniMax H3, HappyHorse 1.1, Seedance 2.0 Mini, Seedance 2.0 Fast, Seedance 2.0, Wan 3.0 Video Prime, Seedance 2.5, HappyWan, HappyWan Prime) (as of 2026-12-09), behind one Beatra sign-in; no keys from individual model providers to manage.
- **You decide what gets paid for** — Paid renders run only when you ask for that exact render or approve its card, which shows the live credit estimate.
- **Direction before rendering** — the skill plans, directs, and reviews the work, then renders it on Beatra.
- **Files you can verify** — every file under `skills/` matches the release archive on cdn.beatra.ai byte for byte, checked by SHA-256 before each push; the only addition is `install-source.json`, which says the copy came from GitHub.
- **Updates you control** — no self-updater; update with the tool you installed it with.
- **Runs in your agent** — Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw.

## What you get

- **Prepare the speech** — Use a supplied speech track or turn a short script into reviewable narration before the video stage.
- **Direct a credible shot** — Keep expression, head movement, camera, and background restrained, then review identity and mouth timing honestly.

## Use cases

- **Product explainers** — Present a short feature, offer, or launch message without a new camera shoot.
- **Training and lessons** — Deliver a compact onboarding point, course introduction, or internal update.
- **Announcements and social** — Turn a prepared message into a human-facing announcement or talking-head post.

## FAQ

### What do I need to start?

One portrait and either a speech track you recorded or a short script plus a voice.

### Can I use my own recorded audio?

Yes. An MP3 or WAV recording of 2 to 15 seconds, up to 15 MB, drives the presenter directly.

### How is the presenter clip made?

The face is animated from your portrait, and the speech drives the mouth.

## Updates and security

Since the 2026-10 release, this skill contains no self-updater: it runs only the
files you installed and never replaces them on its own. Update it with the tool
you installed it with — `npx skills update talking-avatar-video` or `gh skill update talking-avatar-video`.
Details: `references/updates-and-security.md` inside the skill.

## License

The skill files in this repository (`SKILL.md`, references, and scripts) and this README are licensed under
[MIT-0](LICENSE): free to use, modify, and redistribute, including commercially, with no attribution required.

Media generation runs on Beatra's cloud service under the [Beatra Terms of Service](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=talking-avatar-video-skill).

## Links

- Skill page — https://beatra.ai/skills/talking-avatar-video?utm_source=github&utm_medium=flagship&utm_campaign=talking-avatar-video-skill
- Website — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=talking-avatar-video-skill
- Docs — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=talking-avatar-video-skill
- Console — https://console.beatra.ai
- For AI agents — https://beatra.ai/llms.txt (index) · https://beatra.ai/llms-full.txt (every skill in one file)
