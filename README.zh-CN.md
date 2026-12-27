# Awesome AI Creative Production

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-ai-creative-production/actions/workflows/validate.yml/badge.svg)

> 2026 年的 Agent 视频流水线、代码驱动影视工艺、开放生成式视频/音频模型与创作运行时。

内容生产正在变得可执行：Agent 把视频时间线写成代码，用 Remotion 或 FFmpeg 渲染，用开放模型生成镜头，复刻视频格式，设计游戏并创作音乐。本清单梳理从提示到可发布成品的生产栈。

Star 数为 2026-12-27 快照。AI 生成媒体需要人工审核版权与内容：肖像、声音、受版权保护的角色、音乐与素材各有独立约束。需要可复现时优先开放模型与代码渲染流水线。

**快照日期 2026-12-27** · **30 个条目** · **5 个分节** · **30 个 GitHub 仓库**

## 按约束选型

| 你需要什么 | 从这里开始 |
| --- | --- |
| 开源、代码驱动渲染的 AI 视频编辑器 | [HyperFrames](https://github.com/heygen-com/hyperframes) |
| 把一句提示变成完整带配音视频 | [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) |
| 制作竖屏短剧与动态漫 | [Toonflow](https://github.com/HBAI-Ltd/Toonflow-app) |
| 用 React 以编程方式制作视频 | [Remotion](https://github.com/remotion-dev/remotion) |
| 给编码 Agent 的纯代码电影风格工具箱 | [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) |
| 带镜头配方的电影感产品宣传片 | [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) |
| 开放的大规模视频生成模型 | [Wan2.2](https://github.com/Wan-Video/Wan2.2) |
| 本地节点式图像/视频扩散工作流 | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) |
| 本地生成完整歌曲 | [ACE Music V1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) |

## AI Builder 系列

本清单是 AI Builder 十三个合集之一，从本地运行、协议、技能、Harness 与生成式界面，到创作生产、推理、记忆、上下文、评测、合成数据、时间序列与自主科研，覆盖构建 AI 系统的主要层：

| 合集 | 关注点 |
| --- | --- |
| [Agent 记忆](https://github.com/Serennity007/awesome-agent-memory) | 记忆层、时序图谱、基准与论文 |
| [Agent 评测](https://github.com/Serennity007/awesome-agent-evals) | Agent 基准、评测框架与可观测性工具 |
| [本地 AI](https://github.com/Serennity007/awesome-local-ai) | 推理运行时、桌面应用、端侧部署与本地微调 |
| [LLM 推理](https://github.com/Serennity007/awesome-llm-reasoning) | 开源推理模型、RLVR 后训练、推理时计算与基准 |
| [AI 科学家](https://github.com/Serennity007/awesome-ai-scientists) | 自主科研系统、深度研究与科研 Agent |
| [合成数据](https://github.com/Serennity007/awesome-synthetic-data) | 数据生成、治理、开放数据集与表格/医疗模拟 |
| [Agent 协议](https://github.com/Serennity007/awesome-agent-protocols) | MCP、A2A、ACP、AG-UI、AP2 规范、SDK 与框架 |
| [时间序列基础模型](https://github.com/Serennity007/awesome-time-series-foundation-models) | 预训练预测模型、概率基线、工具库与基准 |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | 工程、设计、科研、安全与知识工作的 SKILL.md 技能包 |
| [Agent Harness](https://github.com/Serennity007/awesome-agent-harnesses) | 编码 Agent 运行时、集群、远程控制、护栏与 DeepSeek Harness 生态 |
| [上下文工程](https://github.com/Serennity007/awesome-context-engineering) | token 压缩、持久上下文、代码库图谱、检索与规格驱动工作流 |
| [生成式 UI](https://github.com/Serennity007/awesome-generative-ui) | Agent 前端、生成式 UI 协议、设计工程组件与 AI 设计工作台 |
| [AI 创作生产](https://github.com/Serennity007/awesome-ai-creative-production) | Agent 视频流水线、代码驱动影视工艺、生成式视频/音频模型与创作运行时 |

## 目录

- [Agent 驱动的视频与媒体生产平台](#agent-驱动的视频与媒体生产平台)
- [代码驱动影视工艺与创作技能](#代码驱动影视工艺与创作技能)
- [视频逆向工程与参考库](#视频逆向工程与参考库)
- [开放生成式视频与音频模型](#开放生成式视频与音频模型)
- [生成式媒体工具包与相邻创作应用](#生成式媒体工具包与相邻创作应用)
- [收录原则](#收录原则)

## Agent 驱动的视频与媒体生产平台

把提示、链接、剧本或素材推进到策划、资产、剪辑与最终渲染的端到端系统。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HeyGen 的开源 AI 视频编辑器：用 Claude Code、Codex 或 Studio 应用剪辑和创作，写 HTML 渲染 MP4。 | 114.5k |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 开源视频生产系统：把自然语言提示变成完整视频，覆盖脚本、动画、配音、剪辑与渲染。 | 91.2k |
| [Toonflow](https://github.com/HBAI-Ltd/Toonflow-app) | 开源 AI 短剧与漫剧工作台，含剧本、分镜、角色与场景资产、图/视频生成和无限画布。 | 25.3k |
| [OpenFilm](https://github.com/openfilm/openfilm) | 开源 AI 视频 Agent，把编码 Agent 变成视频 Agent，并提供编辑器修改产物。 | 11.4k |
| [ArcReel](https://github.com/ArcReel/ArcReel) | Agent 驱动的开源视频创作工作台，把小说、剧本、商品素材或灵感变成角色一致、可编辑的视频与剪映草稿。 | 7.8k |
| [Popost](https://github.com/PopostAI/popost) | 用 AI Agent 复刻爆款视频与图文，把 10+ 平台链接转成可编辑项目，提供 200+ 模板。 | 11.8k |
| [Hypit](https://github.com/hypit-ai/hypit) | 端到端复刻爆款视频格式的 Agent 工作流：换脸、台词、B-roll、批量变体与规模化发布。 | 33.6k |
| [Palmier Pro](https://github.com/palmier-io/palmier-pro) | 为 AI 辅助创作流程打造的 macOS 视频编辑器。 | 14.9k |
| [PrintFilm](https://github.com/yi1108/printfilm) | AI 短视频营销与短剧创作平台。 | 7.1k |

## 代码驱动影视工艺与创作技能

把视频变成可编辑代码的库与 Agent 技能：React 时间线、动效配方、FFmpeg 编辑和动画短片。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Remotion](https://github.com/remotion-dev/remotion) | 用 React 以编程方式制作视频的开源框架，支持预览与 MP4 渲染。 | 81.7k |
| [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 面向 Claude Code 的代码电影风格工具箱，提供 99 种现成风格与不依赖视频模型的演示片。 | 33.6k |
| [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | 用 Remotion 制作电影感可编辑产品宣传片的 Agent 视频技能，含 124 张镜头卡、动效预览、节拍同步与声音设计。 | 29.2k |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | 给 AI Agent 的本地 FFmpeg 编辑技能：字幕、竖屏裁切、去停顿、响度调整与输出校验，无需 API key。 | 18.9k |
| [Raea](https://github.com/shinyobjectz/raea) | Render Anything Engine：把指令变成视频、动态图形、3D 与游戏，以 React/TypeScript 在本地 GPU 渲染。 | 6.6k |
| [Stickman Video Director](https://github.com/doorlessai/stickman-video-director) | 把剧本变成火柴人动画短片的 Agent 技能，面向 Shorts 与 TikTok，提供 20+ 风格、配音、字幕和音效。 | 14.4k |
| [Claude Animated Shorts](https://github.com/mromidev/claude-animated-shorts) | 用 Three.js 与 Remotion 制作 3D 场景中 2D 角色动画短片的 Claude 技能。 | 7.8k |

## 视频逆向工程与参考库

理解视频为何有效，以及如何复刻其镜头的工具与合集。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Rea Video](https://github.com/JuneYaooo/rea-video) | 逐个镜头逆向任意视频——实拍、AI 生成或代码生成——输出开放 VIDEO.md 拆解与复刻方法。 | 22.1k |
| [Awesome Opus 5.5 Videos](https://github.com/yihui-dev/awesome-opus5-5-videos) | 用 Claude Opus 5.5 制作的热门视频合集，附提示词与在线重制版本。 | 18.2k |

## 开放生成式视频与音频模型

用于文/图生视频、长视频与音乐生成的开放权重或开放代码模型系列。商用前逐一核对模型许可证。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Wan2.2](https://github.com/Wan-Video/Wan2.2) | Wan 系列的开放大规模视频生成模型。 | 20.9k |
| [Open-Sora](https://github.com/hpcaitech/Open-Sora) | 以可复现的训练与推理代码推动高效视频生成民主化的开源项目。 | 30.0k |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | 腾讯混元的大规模视频生成系统框架与开放模型。 | 13.0k |
| [CogVideo](https://github.com/zai-org/CogVideo) | CogVideoX 与 CogVideo 的文生视频、图生视频生成代码。 | 13.4k |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | LTX-Video 生成式视频模型家族的官方仓库。 | 11.9k |
| [Sana](https://github.com/NVlabs/Sana) | 高效生成模型与训练/推理引擎，覆盖图像、视频、世界模型与机器人。 | 10.1k |
| [Helios](https://github.com/PKU-YuanGroup/Helios) | 北京大学袁粒团队实时长视频生成模型的研究发布。 | 2.3k |
| [ACE Music V1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 本地文生完整歌曲技术栈：2B 语言模型、DiT 与音频解码器，支持 MLX、PyTorch/vLLM 与 C++。 | 8.2k |

## 生成式媒体工具包与相邻创作应用

与视频 Agent 配合使用的更广泛创作运行时，覆盖图像、扩散工作流、动态图形与游戏。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 模块化节点式扩散模型 GUI、API 与后端，支持图像、视频和音频生成工作流。 | 153.2k |
| [Diffusers](https://github.com/huggingface/diffusers) | Hugging Face 的 PyTorch 扩散模型库，覆盖图像、视频与音频生成。 | 35.2k |
| [Graphite](https://github.com/GraphiteEditor/Graphite) | 社区构建的 2D 内容创作应用，用于平面设计、数字艺术与交互式程序化动态图形。 | 28.4k |
| [OhMyGame](https://github.com/WhiteTowerAI/ohmygame) | 用 AI 制作游戏的开源工作室，集成游戏画布、Agent 与自带 API key 的模型接入。 | 6.9k |

## 收录原则

- 把时间线放进版本控制。代码驱动视频可编辑、可 diff、可复现；仅有生成像素做不到。
- 记录每份素材的许可证与来源：模型权重、生成帧、声音、音乐、字体与素材库。
- 克隆真人脸或声音前取得明确同意；“爆款复刻”工作流不是同意豁免。
- 像剪辑师一样审片：脚本、节奏、混音、字幕、品牌一致性与事实陈述。
- 使用实时预览与成片文件检查；Agent 自称成功不等于质量验收。

## 参与贡献

每个 PR 只加一个生产平台、创作技能、模型或工具包。注明它生成视频/音频还是编辑现有媒体、模型能否本地运行，以及许可或使用风险。

提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并运行 `python scripts/build.py --check` 与 `python -m unittest discover -s tests -v`。

## License

MIT — see [LICENSE](LICENSE).
