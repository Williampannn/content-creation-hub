# Content Creation Hub

> **Public project walkthrough.** The source code is private. This repo explains what I built, how its agent works and one engineering decision. There's no code to install.

## What it is

I make short vertical videos about the stories behind everyday technology. I'm not a video editor, so I built a workspace that takes an idea to a finished, narrated video: research, script, voice, scenes with real pictures and clips, captions, cover and post. I built it and I use it every day.

The hub isn't a one-click generator. An agent does each stage's work and then stops for me. I approve the script and storyboard, fix the edit or send notes, and decide what gets published.

**Start here:** [one video, step by step](WALKTHROUGH.md).

## How the agent works

```mermaid
flowchart LR
  C(["Creator"]) -->|"idea, approvals, notes"| H["Hub app: server, editor, jobs"]
  H -->|"starts one stage"| A["Producer agent: Claude Code, headless"]
  R[("Rulebook: my rules by stage")] --> A
  A -->|"searches, fetches, generates"| T["Web, picture sources, image and voice APIs, ffmpeg"]
  A -->|"saves script, storyboard, scenes"| H
  H -->|"checks, stills, cost"| A
  H -->|"draft to review"| C
  C -->|"renders, approves post"| P["YouTube, Instagram, TikTok"]
```

| Part | What it handles |
|---|---|
| **Model** | Story and angle, script, a picture or clip for each beat, scene layout, checking stills and fixing weak ones, cover and post drafts |
| **Tools and APIs** | Web search, open-licence picture sources, image and clip generation, text-to-speech, whisper.cpp timing, ffmpeg |
| **App code** | Jobs, stage locks, a spend ledger, about 30 automated checks (blank screen, generated faces, loudness…), rendering, uploads |
| **Creator** | Approves script and storyboard, edits, sends notes, renders, approves every post |

The agent can't change the hub's code, push to git or publish anything.

## One engineering decision: cost per video

A 90-second video cost **$13–15** in AI at API prices. I logged every model call by stage and found that the producer agent accounted for 80% of a $13.37 reference video, across about 150 model calls.

The bottleneck was context. Every call re-read a conversation that started at 53–56K tokens and grew past 150K. Every image the agent viewed also stayed in that context. Cache reads and writes made up about 78% of the cost.

The fixes:
- The agent starts lean, with fewer tools and no project memory.
- The playbook is split so each stage reads only its own part.
- The server does the fixed prep (voice, transcript, picture-pool search) and hands the agent a compact brief.
- Research happens inside the script run.
- Storyboard and edit run on a smaller model, which blind comparisons on 6 ideas judged equal in quality.

Identical runs varied by 3–5%, so each change had to save more than 10% to count. A video now costs **$3–5**. One measured full run cost $3.19, with no loss in judged quality.

## How I evaluated the agent

This was a qualitative review. Across five stories, I went through about 95 instructions and corrections I had given the agent. I turned the recurring ones into rules in a **rulebook**, each with its stage and the reason behind it. Every run reads the rules for its stage, and rules that code can check also became automated checks. For example, after one video drew police officers as text cards, a rule now requires people and places to be shown with pictures.

For each video I judged the quality of the output, whether it followed the rules, and where I still had to step in. The hub keeps the agent's hand-off so I can compare it with the final edit.

## Real-world use

My publishing results: I produced and published **17 videos** with the hub, and they reached **30,900 total views**. That measures audience reach, not agent quality or cost.

## Tech stack

TypeScript · React + Vite · Express · SQLite · Remotion · Claude (Anthropic SDK, headless Claude Code) · whisper.cpp · ffmpeg · image, voice and clip generation APIs · YouTube Data API
