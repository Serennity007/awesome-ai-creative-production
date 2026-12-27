# Awesome AI Creative Production

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-ai-creative-production/actions/workflows/validate.yml/badge.svg)

> Agentic video pipelines, code-driven film craft, open generative video/audio models and creative runtimes for 2026.

Creative production is becoming executable. Agents now write video timelines as code, render with Remotion or FFmpeg, generate shots with open models, clone formats, design games and compose music. This list maps the production stack from prompt to publishable artifact.

Star counts are a 2026-12-27 snapshot. AI-generated media needs human editorial and rights review: likeness, voice, copyrighted characters, music and stock footage have separate legal constraints. Prefer open models and code-rendered pipelines when you need reproducibility.

**Snapshot 2026-12-27** · **30 entries** · **5 sections** · **30 GitHub repositories**

## Pick by constraint

| What you need | Start with |
| --- | --- |
| An open-source AI video editor with code-rendered output | [HyperFrames](https://github.com/heygen-com/hyperframes) |
| Turn a prompt into a complete narrated video | [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) |
| Create vertical short dramas and motion comics | [Toonflow](https://github.com/HBAI-Ltd/Toonflow-app) |
| Build video programmatically with React | [Remotion](https://github.com/remotion-dev/remotion) |
| A code-only film-style toolbox for coding agents | [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) |
| Cinematic product promos with shot recipes | [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) |
| Open large-scale video generation models | [Wan2.2](https://github.com/Wan-Video/Wan2.2) |
| A local node-based diffusion UI for image/video | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) |
| Generate complete songs locally | [ACE Music V1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) |

## The AI Builder series

This list is one of thirteen AI Builder collections, covering the layers of building AI systems from local runtimes, skills, harnesses and generative interfaces to creative production, memory, evaluation, time series and autonomous research:

| Collection | Focus |
| --- | --- |
| [Agent Memory](https://github.com/Serennity007/awesome-agent-memory) | Memory layers, temporal graphs, benchmarks and papers |
| [Agent Evals](https://github.com/Serennity007/awesome-agent-evals) | Agent benchmarks, evaluation frameworks and observability |
| [Local AI](https://github.com/Serennity007/awesome-local-ai) | Inference runtimes, desktop apps, on-device deployment and local tuning |
| [LLM Reasoning](https://github.com/Serennity007/awesome-llm-reasoning) | Open reasoning models, RLVR, inference-time compute and benchmarks |
| [AI Scientists](https://github.com/Serennity007/awesome-ai-scientists) | Autonomous research systems, deep research and scientific agents |
| [Synthetic Data](https://github.com/Serennity007/awesome-synthetic-data) | Generation, curation, open datasets and tabular/health simulation |
| [Agent Protocols](https://github.com/Serennity007/awesome-agent-protocols) | MCP, A2A, ACP, AG-UI, AP2 specifications, SDKs and frameworks |
| [Time Series Foundation Models](https://github.com/Serennity007/awesome-time-series-foundation-models) | Pretrained forecasters, probabilistic baselines, libraries and benchmarks |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | SKILL.md packs for engineering, design, research, security and knowledge work |
| [Agent Harnesses](https://github.com/Serennity007/awesome-agent-harnesses) | Coding-agent runtimes, fleets, remote control, guardrails and DeepSeek Harness ecosystem |
| [Context Engineering](https://github.com/Serennity007/awesome-context-engineering) | Token compression, persistent context, codebase graphs, retrieval and spec-driven workflows |
| [Generative UI](https://github.com/Serennity007/awesome-generative-ui) | Agent frontends, generative UI protocols, design-engineering components and AI design workspaces |
| [AI Creative Production](https://github.com/Serennity007/awesome-ai-creative-production) | Agentic video pipelines, code-driven film craft, generative video/audio models and creative runtimes |

## Contents

- [Agentic video and media production platforms](#agentic-video-and-media-production-platforms)
- [Code-driven film craft and creative skills](#code-driven-film-craft-and-creative-skills)
- [Reverse engineering and reference libraries](#reverse-engineering-and-reference-libraries)
- [Open generative video and audio models](#open-generative-video-and-audio-models)
- [Generative media toolkits and adjacent creative apps](#generative-media-toolkits-and-adjacent-creative-apps)
- [Curation notes](#curation-notes)

## Agentic video and media production platforms

End-to-end systems that take a prompt, link, script or footage through planning, assets, editing and final render.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Open-source AI video editor from HeyGen: edit footage or create videos with Claude Code, Codex or the studio app; write HTML and render MP4. | 114.5k |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | Open-source video production system that turns plain-language prompts into complete videos: scripting, animation, voiceover, editing and rendering. | 91.2k |
| [Toonflow](https://github.com/HBAI-Ltd/Toonflow-app) | Open-source AI short-drama and motion-comic studio with script writing, storyboards, character and scene assets, image/video generation and an infinite canvas. | 25.3k |
| [OpenFilm](https://github.com/openfilm/openfilm) | Open-source AI video agent that turns a coding agent into a video agent with editors for changing what it makes. | 11.4k |
| [ArcReel](https://github.com/ArcReel/ArcReel) | Agent-driven open-source video creation workspace turning novels, scripts, product assets or an idea into character-consistent, editable videos and JianYing drafts. | 7.8k |
| [Popost](https://github.com/PopostAI/popost) | Remake viral videos and image posts with AI agents, turning links from 10+ platforms into editable projects with 200+ templates. | 11.8k |
| [Hypit](https://github.com/hypit-ai/hypit) | Agent workflow for cloning a viral video format end to end: face swap, words, B-roll, variants and shipping at volume. | 33.6k |
| [Palmier Pro](https://github.com/palmier-io/palmier-pro) | macOS video editor built for AI-assisted creative workflows. | 14.9k |
| [PrintFilm](https://github.com/yi1108/printfilm) | AI short-video marketing and short-drama creation platform. | 7.1k |

## Code-driven film craft and creative skills

Libraries and agent skills that make video editable as code: React timelines, motion recipes, FFmpeg edits and animated shorts.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Remotion](https://github.com/remotion-dev/remotion) | Open-source framework for making videos programmatically with React, with previews and MP4 rendering. | 81.7k |
| [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | Code-based film style toolbox for Claude Code with 99 ready styles and demo films generated without a video model. | 33.6k |
| [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | Agent video skill for cinematic editable product promos using Remotion, 124 shot cards, motion previews, beat sync and sound design. | 29.2k |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | Local FFmpeg editing skill for AI agents: captions, vertical cuts, pause removal, loudness changes and output verification, with no API key. | 18.9k |
| [Raea](https://github.com/shinyobjectz/raea) | Render Anything Engine that turns instructions into videos, motion graphics, 3D and games as React/TypeScript rendered on your own GPU. | 6.6k |
| [Stickman Video Director](https://github.com/doorlessai/stickman-video-director) | Agent skill turning a script into animated stickman videos for Shorts and TikTok, with 20+ styles, voiceover, captions and sound effects. | 14.4k |
| [Claude Animated Shorts](https://github.com/mromidev/claude-animated-shorts) | Claude skill for animated story shorts with 2D characters in a 3D world using Three.js and Remotion. | 7.8k |

## Reverse engineering and reference libraries

Tools and collections for understanding why a video works and how to reproduce its shots.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Rea Video](https://github.com/JuneYaooo/rea-video) | Reverse-engineer any video shot by shot — filmed, AI-generated or coded — into an open VIDEO.md breakdown explaining how to remake it. | 22.1k |
| [Awesome Opus 5.5 Videos](https://github.com/yihui-dev/awesome-opus5-5-videos) | Growing collection of viral videos made with Claude Opus 5.5 alongside the prompts and live remakes. | 18.2k |

## Open generative video and audio models

Open-weight or open-code model families for text/image-to-video, long video and music generation. Check each model license before commercial use.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Wan2.2](https://github.com/Wan-Video/Wan2.2) | Open and advanced large-scale video generative models from the Wan family. | 20.9k |
| [Open-Sora](https://github.com/hpcaitech/Open-Sora) | Open-source effort to democratize efficient video production with reproducible training and inference code. | 30.0k |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | Tencent Hunyuan's systematic framework and open models for large video generation. | 13.0k |
| [CogVideo](https://github.com/zai-org/CogVideo) | Text-to-video and image-to-video generation code for CogVideoX and CogVideo. | 13.4k |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | Official repository for the LTX-Video generative video model family. | 11.9k |
| [Sana](https://github.com/NVlabs/Sana) | Efficient generative models and training/inference engines covering image, video, world modeling and robotics. | 10.1k |
| [Helios](https://github.com/PKU-YuanGroup/Helios) | Research release for real-time long-video generation from the PKU-Yuan Group. | 2.3k |
| [ACE Music V1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | Local text-to-song stack with a 2B language model, DiT and audio decoder for MLX, PyTorch/vLLM and C++. | 8.2k |

## Generative media toolkits and adjacent creative apps

Broader creative runtimes used alongside video agents for images, diffusion workflows, motion graphics and games.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Modular node-based diffusion GUI, API and backend for image, video and audio generation workflows. | 153.2k |
| [Diffusers](https://github.com/huggingface/diffusers) | Hugging Face PyTorch library for state-of-the-art diffusion models across image, video and audio generation. | 35.2k |
| [Graphite](https://github.com/GraphiteEditor/Graphite) | Community-built 2D content creation app for graphic design, digital art and interactive procedural motion graphics. | 28.4k |
| [OhMyGame](https://github.com/WhiteTowerAI/ohmygame) | Open-source studio for making games with AI, bundling a game canvas, agents and bring-your-own-key model access. | 6.9k |

## Curation notes

- Keep the timeline in source control. Code-driven video is editable, diffable and reproducible; generated pixels alone are not.
- Track every asset's license and provenance: model weights, generated frames, voice, music, fonts and stock footage.
- Get explicit consent before cloning a person's face or voice; 'viral remix' workflows are not a consent exemption.
- Review output like an editor: script, pacing, audio mix, captions, brand consistency and factual claims.
- Use real-time previews and rendered-file checks; an agent claiming success is not a quality check.

## Contributing

One production platform, creative skill, model or toolkit per PR. State whether it generates video/audio or edits existing media, whether models run locally, and licensing or usage risks.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR, then run `python scripts/build.py --check` and `python -m unittest discover -s tests -v`.

## License

MIT — see [LICENSE](LICENSE).
