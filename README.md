<div align="center">

# 🎵 Awesome Music Generation

**Open-source tools to generate, separate and transcribe music.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![tools](https://img.shields.io/badge/tools-29-blue) ![license](https://img.shields.io/badge/data-CC0--1.0-lightgrey) ![updated](https://img.shields.io/badge/updated-2026--12--07-green) [![awesome-hub-gh](https://img.shields.io/badge/family-awesome--hub--gh-purple)](https://github.com/romanticamaj/awesome-hub-gh)

[繁體中文](README.zh-TW.md)

</div>

A **task-indexed, machine-readable** map of open-source tools. Every entry is verified against its source, carries license and agent-readiness facts, and is refreshed weekly from the GitHub API. Data: [`data/tools.json`](data/tools.json).

> Part of **[awesome-hub-gh](https://github.com/romanticamaj/awesome-hub-gh)** — the family of awesome lists curated by Gary Hsieh ([@romanticamaj](https://github.com/romanticamaj)), one shared schema and review process: 🎬 [Video & Animation](https://github.com/romanticamaj/awesome-video-toolkit) · 🌀 [UI Motion & Design Skills](https://github.com/romanticamaj/awesome-ui-motion-skills) · 🖼️ [Image Generation](https://github.com/romanticamaj/awesome-image-gen-toolkit) · 🎙️ [Voice / TTS / Audio control](https://github.com/romanticamaj/awesome-voice-toolkit) · 🤖 [AI Agents & Agent Infra](https://github.com/romanticamaj/awesome-agent-toolkit) · 🎛️ [Audio Dev & DAW](https://github.com/romanticamaj/awesome-audio-dev-toolkit)

## Contents

- [I want to…](#want)
- [Tools by task](#by-task)
  - [Music](#task-music)
  - [Meta](#task-meta)
- [By pipeline stage](#by-stage)
- [Watch & deprecated](#watch)
- [Legend](#legend)
- [For AI agents](#agents)
- [Contributing](#contributing)

<a id="want"></a>
## I want to…

- **Music** — [Text / prompt to music](#task-music-text-to-music) (3) · [Full songs with vocals (lyrics → song)](#task-music-song) (10) · [Singing voice synthesis](#task-music-singing) (1) · [Real-time / interactive generation](#task-music-realtime) (2) · [Symbolic / MIDI generation](#task-music-symbolic) (1) · [Audio → MIDI transcription](#task-music-transcription) (2) · [Training / research toolkits](#task-music-toolkit) (4) · [Mixing / mastering](#task-music-mastering) (1) · [Programmatic DAW / offline render](#task-music-render) (1) · [MIDI file & realtime I/O](#task-music-midi-io) (3)
- **Meta** — [Other curated lists](#task-meta-collection) (1)

<a id="by-task"></a>
## Tools by task

<a id="task-music"></a>
### Music

<a id="task-music-text-to-music"></a>
#### Text / prompt to music

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [AudioCraft (MusicGen / AudioGen)](https://github.com/facebookresearch/audiocraft) 🏠 | model | 24.0k | 🟢 | 📚 | Meta's library for audio generation research: MusicGen (text→music), AudioGen (text→sound) |
| [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5) 🏠 | model | 15.3k | 🟢 | 📚 | Open music generation foundation model — latest ACE-Step release |
| [stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools) 🏠 | library | 3.9k | 🟢 | 📚 | Training and inference code for Stability's conditional audio diffusion models |

<a id="task-music-song"></a>
#### Full songs with vocals (lyrics → song)

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5) 🏠 | model | 15.3k | 🟢 | 📚 | Open music generation foundation model — latest ACE-Step release |
| [YuE](https://github.com/multimodal-art-projection/YuE) 🏠 | model | 13.8k | 🟢 | 🤖⌨️ | Open full-song generation (lyrics → song with vocals and accompaniment) |
| [heartlib](https://github.com/HeartMuLa/heartlib) | model | 3.8k | 🟢 | 📚 | HeartMuLa Official Repo: The Most Powerful Open-Source Music Generation Model of 2026 |
| [ACE Music V1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | model | 3.7k | 🟢 | ⌨️📚 | Open-weight text-to-song model generating up to 10-minute 48 kHz stereo tracks in 30 languages (including Chinese); streams faster than real time on an 8 GB laptop GPU. |
| [YuE2-Studio](https://github.com/timoncool/YuE2-Studio) | app | 2.6k | 🟢 | — | Local AI song generator with an editable score — YuE2 on your GPU: full songs with vocals, sheet music, covers, exact replay. Native Windows app, no Python, installer with auto-update. |
| [DiffRhythm](https://github.com/ASLP-lab/DiffRhythm) 🏠 👀 | model | 2.4k | 🟢 | ⌨️ | Fast end-to-end full-length song generation with latent diffusion |
| [audio-studio-mcp](https://github.com/kanaworksai-hue/audio-studio-mcp) | MCP | 754 | 🟢 | 🔌 | Local AI sound studio MCP server for Claude Code and any MCP client: generate vocal songs, BGM, and sound effects from natural language. |
| [claude-ai-music-skills](https://github.com/bitwize-music-studio/claude-ai-music-skills) | skill | 723 | ⚪ | 🤖 | Human + AI music production workflow for Suno - skills, templates, and tools |
| [SongGeneration-Studio](https://github.com/BazedFrog/SongGeneration-Studio) | app | 615 | ⚪ | — | Clean, polished interface for Tencent’s SongGeneration. Create songs from text prompts or reference audio, with batch processing and smart model selection. Minimum Requirement: 10GB of VRAM |
| [suno-toolkits](https://github.com/romanticamaj/suno-toolkits) 🏠 | plugin | 3 | 🟢 | — | Claude Code plugin to automate Suno AI — batch-submit prompts and download lossless WAV + full metadata, via Claude in Chrome |

<a id="task-music-singing"></a>
#### Singing voice synthesis

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [SoulX-Singer](https://github.com/Soul-AILab/SoulX-Singer) | model | 1.1k | 🟢 | 📚 | Official inference code for SoulX-Singer: Towards High-Quality Zero-Shot Singing Voice Synthesis |

<a id="task-music-realtime"></a>
#### Real-time / interactive generation

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Magenta RealTime](https://github.com/magenta/magenta-realtime) 🏠 | model | 1.9k | 🟢 | 📚 | Open-weights live music model for real-time, steerable generation |
| [Magenta RealTime 3](https://huggingface.co/google/magenta-realtime-3) | model | 🤗 | 🟢 | 📚 | Google DeepMind 2.3B open-weight real-time accompaniment model: listens to live playing or singing and generates synchronized bass and drums in 40 ms frames. |

<a id="task-music-symbolic"></a>
#### Symbolic / MIDI generation

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [music-skill](https://github.com/owoevan-dev/music-skill) | skill | 471 | 🟢 | 🤖 | Agent Skill that composes original instrumental music as editable notes instead of generating raw audio, checking the score and rendering with free sampled instruments. |

<a id="task-music-transcription"></a>
#### Audio → MIDI transcription

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Basic Pitch](https://github.com/spotify/basic-pitch) 🏠 👀 | model | 6.1k | 🟢 | ⌨️📚 | Lightweight audio-to-MIDI converter with pitch-bend detection (Spotify) |
| [Dettato](https://github.com/kobimusic/dettato) | model | 460 | 🟢 | ⌨️📚 | Compact 20M-parameter multi-instrument audio-to-MIDI transcription model. |

<a id="task-music-toolkit"></a>
#### Training / research toolkits

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [AudioCraft (MusicGen / AudioGen)](https://github.com/facebookresearch/audiocraft) 🏠 | model | 24.0k | 🟢 | 📚 | Meta's library for audio generation research: MusicGen (text→music), AudioGen (text→sound) |
| [stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools) 🏠 | library | 3.9k | 🟢 | 📚 | Training and inference code for Stability's conditional audio diffusion models |
| [unified-audio](https://github.com/alibaba/unified-audio) | framework | 553 | 🟢 | 📚 | An Open-Source Project to Unify Audio Processing and Generation |
| [Audio-Omni](https://github.com/ZeyueT/Audio-Omni) | model | 416 | ⚪ | 📚 | [SIGGRAPH 2026] Repository of Audio-Omni |

<a id="task-music-mastering"></a>
#### Mixing / mastering

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [matchering](https://github.com/sergree/matchering) | library | 2.7k | 🟡 | 📚 | 🎚️ Open Source Audio Matching and Mastering |

<a id="task-music-render"></a>
#### Programmatic DAW / offline render

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [DawDreamer](https://github.com/DBraun/DawDreamer) | library | 1.4k | 🟡 | 📚 | Digital Audio Workstation with Python; VST instruments/effects, parameter automation, FAUST, JAX, Warp Markers, and JUCE processors |

<a id="task-music-midi-io"></a>
#### MIDI file & realtime I/O

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [mido](https://github.com/mido/mido) | library | 1.7k | 🟢 | 📚 | MIDI Objects for Python |
| [python-midi](https://github.com/vishnubob/python-midi) | library | 1.6k | 🟢 | 📚 | Python MIDI library |
| [pretty-midi](https://github.com/craffel/pretty-midi) | library | 1.1k | 🟢 | 📚 | Utility functions for handling MIDI data in a nice/intuitive way. |

<a id="task-meta"></a>
### Meta

<a id="task-meta-collection"></a>
#### Other curated lists

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [awesome-python-scientific-audio](https://github.com/faroit/awesome-python-scientific-audio) | list | 1.7k | ⚪ | — |  Curated list of python software and packages related to scientific research in audio |

<a id="by-stage"></a>
## By pipeline stage

| Stage | Tools |
|---|---|
| Generate | [AudioCraft (MusicGen / AudioGen)](https://github.com/facebookresearch/audiocraft) · [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5) · [YuE](https://github.com/multimodal-art-projection/YuE) · [stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools) · [DiffRhythm](https://github.com/ASLP-lab/DiffRhythm) · [Magenta RealTime](https://github.com/magenta/magenta-realtime) |
| Separate stems | [Spleeter](https://github.com/deezer/spleeter) · [Ultimate Vocal Remover (UVR)](https://github.com/Anjok07/ultimatevocalremovergui) |
| Transcribe | [Basic Pitch](https://github.com/spotify/basic-pitch) |

<a id="watch"></a>
## Watch & deprecated

| Tool | Status | Why |
|---|---|---|
| [ACE-Step (v1)](https://github.com/ace-step/ACE-Step) | ⛔ deprecated | superseded by ace-step-1-5 → ace-step-1-5 |
| [Bark](https://github.com/suno-ai/bark) | ⛔ deprecated | no push for 833 days |
| [Basic Pitch](https://github.com/spotify/basic-pitch) | 👀 watch | no push for 382 days |
| [DiffRhythm](https://github.com/ASLP-lab/DiffRhythm) | 👀 watch | no push for 368 days |

<a id="legend"></a>
## Legend

- **Agent:** 🤖 ships agent skill(s) · 🔌 MCP server · ⌨️ CLI · 📚 library / API · 🧩 plugin manifest (Claude / Codex / Cursor)
- **License:** 🟢 permissive / public domain · 🟡 copyleft (GPL/AGPL/MPL) · 🟠 custom: source-available, model licence or mixed — read terms · ⚪ not stated · ¹ commercial use conditional
- **Status:** 👀 watch · 💤 no push in 12+ months · 🗄️ archived · ⛔ deprecated (kept for reference)
- **Curator verdict:** 🏛 official (by the tool's authors) · 🎯 differentiated · ⚖️ borderline
- 🏠 made by the list maintainer (Gary Hsieh) · ⭐ GitHub stars, refreshed weekly · 🤗 Hugging Face-hosted

<a id="agents"></a>
## For AI agents

The whole list is one JSON file — point your agent at it instead of scraping this page.

```bash
curl -sL https://raw.githubusercontent.com/romanticamaj/awesome-music-gen-toolkit/main/data/tools.json | jq '.tools[] | select(.tasks[] == "music.text-to-music") | {name, url, install, agent_score}'
```

Schema: [`schema/v3/tools.schema.json`](https://github.com/romanticamaj/awesome-hub-gh/blob/main/schema/v3/tools.schema.json) · Every entry has `tasks`, `interfaces`, `license.class`, `agent` and `usage` fields.

<a id="contributing"></a>
## Contributing

New tool? Open a [**New tool** issue](https://github.com/romanticamaj/awesome-hub-gh/issues/new?template=new-tool.yml) in the hub repo (pick list `music`). A bot queues it and a human approves every addition and removal in the weekly review — see [GOVERNANCE.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/GOVERNANCE.md) and [CONTRIBUTING.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/CONTRIBUTING.md).

## License

List data and text: [CC0-1.0](LICENSE). Each listed project has its own license — check before use.

<sub>Generated by `scripts/generate.py` from `data/` on 2026-12-07. Do not edit by hand.</sub>
