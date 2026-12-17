<div align="center">

# 🎵 Awesome 音樂生成

**生成、分軌、扒譜的開源音樂工具**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![tools](https://img.shields.io/badge/tools-29-blue) ![license](https://img.shields.io/badge/data-CC0--1.0-lightgrey) ![updated](https://img.shields.io/badge/更新-2026--12--07-green) [![awesome-hub-gh](https://img.shields.io/badge/family-awesome--hub--gh-purple)](https://github.com/romanticamaj/awesome-hub-gh)

[English](README.md)

</div>

**依任務索引、機器可讀**的開源工具地圖。每筆資料都對照原始來源驗證過，附授權與 agent 支援資訊，並每週從 GitHub API 自動更新。資料檔：[`data/tools.json`](data/tools.json)。

> 屬於 **[awesome-hub-gh](https://github.com/romanticamaj/awesome-hub-gh)**——Gary Hsieh（[@romanticamaj](https://github.com/romanticamaj)）策展的 awesome 清單系列，共用同一套 schema 與審核流程： 🎬 [影片與動畫](https://github.com/romanticamaj/awesome-video-toolkit) · 🌀 [UI 動態與設計 Skill](https://github.com/romanticamaj/awesome-ui-motion-skills) · 🖼️ [影像生成](https://github.com/romanticamaj/awesome-image-gen-toolkit) · 🎙️ [聲音／TTS／語音控制](https://github.com/romanticamaj/awesome-voice-toolkit) · 🤖 [AI Agent 與基礎設施](https://github.com/romanticamaj/awesome-agent-toolkit) · 🎛️ [音訊開發與 DAW](https://github.com/romanticamaj/awesome-audio-dev-toolkit)

## 目錄

- [我想要…](#want)
- [依任務分類](#by-task)
  - [音樂](#task-music)
  - [其他清單](#task-meta)
- [依製作階段](#by-stage)
- [觀察中與已淘汰](#watch)
- [圖例](#legend)
- [給 AI agent 用](#agents)
- [參與貢獻](#contributing)

<a id="want"></a>
## 我想要…

- **音樂** — [文字生成音樂](#task-music-text-to-music) (3) · [含人聲完整歌曲（歌詞生歌）](#task-music-song) (10) · [歌聲合成](#task-music-singing) (1) · [即時互動生成](#task-music-realtime) (2) · [MIDI／符號音樂生成](#task-music-symbolic) (1) · [音訊轉 MIDI（扒譜）](#task-music-transcription) (2) · [訓練與研究工具包](#task-music-toolkit) (4) · [混音與母帶](#task-music-mastering) (1) · [程式化 DAW／離線算圖](#task-music-render) (1) · [MIDI 檔案與即時 I/O](#task-music-midi-io) (3)
- **其他清單** — [其他精選清單](#task-meta-collection) (1)

<a id="by-task"></a>
## 依任務分類

<a id="task-music"></a>
### 音樂

<a id="task-music-text-to-music"></a>
#### 文字生成音樂

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [AudioCraft (MusicGen / AudioGen)](https://github.com/facebookresearch/audiocraft) 🏠 | 模型 | 24.0k | 🟢 | 📚 | Meta 的音訊生成研究庫：MusicGen（文字生音樂）、AudioGen（文字生音效） |
| [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5) 🏠 | 模型 | 15.3k | 🟢 | 📚 | 開源音樂生成基礎模型（ACE-Step 最新版） |
| [stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools) 🏠 | 函式庫 | 3.9k | 🟢 | 📚 | Stability AI 音訊擴散模型的訓練與推論程式 |

<a id="task-music-song"></a>
#### 含人聲完整歌曲（歌詞生歌）

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5) 🏠 | 模型 | 15.3k | 🟢 | 📚 | 開源音樂生成基礎模型（ACE-Step 最新版） |
| [YuE](https://github.com/multimodal-art-projection/YuE) 🏠 | 模型 | 13.8k | 🟢 | 🤖⌨️ | 開源完整歌曲生成（歌詞→含人聲與伴奏的歌） |
| [heartlib](https://github.com/HeartMuLa/heartlib) | 模型 | 3.8k | 🟢 | 📚 | HeartMuLa 官方 repo：開源音樂生成模型（含人聲歌曲） |
| [ACE Music V1 Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 模型 | 3.7k | 🟢 | ⌨️📚 | 開放權重 text-to-song 模型：可生成最長 10 分鐘 48kHz 立體聲歌曲、支援 30 種語言含中文，8GB 筆電顯卡即可邊生成邊播 |
| [YuE2-Studio](https://github.com/timoncool/YuE2-Studio) | 應用程式 | 2.6k | 🟢 | — | 本機 AI 歌曲生成器，附可編輯樂譜：在自己的 GPU 跑 YuE2，生成含人聲完整歌曲、樂譜與翻唱，Windows 原生 app |
| [DiffRhythm](https://github.com/ASLP-lab/DiffRhythm) 🏠 👀 | 模型 | 2.4k | 🟢 | ⌨️ | 以潛在擴散快速生成完整歌曲 |
| [audio-studio-mcp](https://github.com/kanaworksai-hue/audio-studio-mcp) | MCP | 754 | 🟢 | 🔌 | 給 Claude Code 與任何 MCP client 的本機 AI 聲音工作室：用自然語言生成含人聲歌曲、BGM 與音效 |
| [claude-ai-music-skills](https://github.com/bitwize-music-studio/claude-ai-music-skills) | skill | 723 | ⚪ | 🤖 | 搭配 Suno 的人機協作音樂製作流程：skill、範本與工具（Suno 為付費服務） |
| [SongGeneration-Studio](https://github.com/BazedFrog/SongGeneration-Studio) | 應用程式 | 615 | ⚪ | — | 騰訊 SongGeneration 的整潔操作介面：用文字或參考音訊生成歌曲，支援批次處理 |
| [suno-toolkits](https://github.com/romanticamaj/suno-toolkits) 🏠 | 外掛 | 3 | 🟢 | — | 自動化 Suno 的 Claude Code 外掛：批次送出提示、下載無損 WAV 與完整中繼資料（透過 Claude in Chrome） |

<a id="task-music-singing"></a>
#### 歌聲合成

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [SoulX-Singer](https://github.com/Soul-AILab/SoulX-Singer) | 模型 | 1.1k | 🟢 | 📚 | SoulX-Singer 官方推論碼：高品質零樣本歌聲合成 |

<a id="task-music-realtime"></a>
#### 即時互動生成

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Magenta RealTime](https://github.com/magenta/magenta-realtime) 🏠 | 模型 | 1.9k | 🟢 | 📚 | 可即時操控的開放權重音樂生成模型 |
| [Magenta RealTime 3](https://huggingface.co/google/magenta-realtime-3) | 模型 | 🤗 | 🟢 | 📚 | Google DeepMind 2.3B 開放權重即時伴奏模型：聽你現場彈唱、每 40ms 即時跟著產出 bass 與鼓組 |

<a id="task-music-symbolic"></a>
#### MIDI／符號音樂生成

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [music-skill](https://github.com/owoevan-dev/music-skill) | skill | 471 | 🟢 | 🤖 | 「用寫譜取代直接生音訊」的 Agent Skill：讓 agent 自己寫每個音符，由 skill 檢查譜面並用免費取樣音色演奏混音 |

<a id="task-music-transcription"></a>
#### 音訊轉 MIDI（扒譜）

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [Basic Pitch](https://github.com/spotify/basic-pitch) 🏠 👀 | 模型 | 6.1k | 🟢 | ⌨️📚 | Spotify 的輕量音訊轉 MIDI（含滑音偵測） |
| [Dettato](https://github.com/kobimusic/dettato) | 模型 | 460 | 🟢 | ⌨️📚 | 僅 20M 參數的多樂器 audio-to-MIDI 採譜／轉錄模型 |

<a id="task-music-toolkit"></a>
#### 訓練與研究工具包

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [AudioCraft (MusicGen / AudioGen)](https://github.com/facebookresearch/audiocraft) 🏠 | 模型 | 24.0k | 🟢 | 📚 | Meta 的音訊生成研究庫：MusicGen（文字生音樂）、AudioGen（文字生音效） |
| [stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools) 🏠 | 函式庫 | 3.9k | 🟢 | 📚 | Stability AI 音訊擴散模型的訓練與推論程式 |
| [unified-audio](https://github.com/alibaba/unified-audio) | 框架 | 553 | 🟢 | 📚 | 統一音訊處理與生成的開源專案（阿里巴巴） |
| [Audio-Omni](https://github.com/ZeyueT/Audio-Omni) | 模型 | 416 | ⚪ | 📚 | Audio-Omni（SIGGRAPH 2026）：統一的音訊生成與編輯模型 |

<a id="task-music-mastering"></a>
#### 混音與母帶

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [matchering](https://github.com/sergree/matchering) | 函式庫 | 2.7k | 🟡 | 📚 | 開源的音訊比對與自動母帶（依參考曲調整） |

<a id="task-music-render"></a>
#### 程式化 DAW／離線算圖

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [DawDreamer](https://github.com/DBraun/DawDreamer) | 函式庫 | 1.4k | 🟡 | 📚 | 用 Python 操作的 DAW：載入 VST 樂器與效果、參數自動化、FAUST、JAX，可離線算音 |

<a id="task-music-midi-io"></a>
#### MIDI 檔案與即時 I/O

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [mido](https://github.com/mido/mido) | 函式庫 | 1.7k | 🟢 | 📚 | Python 的 MIDI 物件函式庫 |
| [python-midi](https://github.com/vishnubob/python-midi) | 函式庫 | 1.6k | 🟢 | 📚 | Python MIDI 函式庫 |
| [pretty-midi](https://github.com/craffel/pretty-midi) | 函式庫 | 1.1k | 🟢 | 📚 | 好用的 MIDI 資料處理工具函式（Python） |

<a id="task-meta"></a>
### 其他清單

<a id="task-meta-collection"></a>
#### 其他精選清單

| 工具 | 類型 | ⭐ | 授權 | Agent | 用途 |
|---|---|--:|:-:|:-:|---|
| [awesome-python-scientific-audio](https://github.com/faroit/awesome-python-scientific-audio) | 清單 | 1.7k | ⚪ | — | 音訊科學研究相關的 Python 軟體與套件精選 |

<a id="by-stage"></a>
## 依製作階段

| 階段 | 工具 |
|---|---|
| 生成 | [AudioCraft (MusicGen / AudioGen)](https://github.com/facebookresearch/audiocraft) · [ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5) · [YuE](https://github.com/multimodal-art-projection/YuE) · [stable-audio-tools](https://github.com/Stability-AI/stable-audio-tools) · [DiffRhythm](https://github.com/ASLP-lab/DiffRhythm) · [Magenta RealTime](https://github.com/magenta/magenta-realtime) |
| 分軌 | [Spleeter](https://github.com/deezer/spleeter) · [Ultimate Vocal Remover (UVR)](https://github.com/Anjok07/ultimatevocalremovergui) |
| 扒譜 | [Basic Pitch](https://github.com/spotify/basic-pitch) |

<a id="watch"></a>
## 觀察中與已淘汰

| 工具 | 狀態 | 原因 |
|---|---|---|
| [ACE-Step (v1)](https://github.com/ace-step/ACE-Step) | ⛔ deprecated | superseded by ace-step-1-5 → ace-step-1-5 |
| [Bark](https://github.com/suno-ai/bark) | ⛔ deprecated | no push for 833 days |
| [Basic Pitch](https://github.com/spotify/basic-pitch) | 👀 watch | no push for 382 days |
| [DiffRhythm](https://github.com/ASLP-lab/DiffRhythm) | 👀 watch | no push for 368 days |

<a id="legend"></a>
## 圖例

- **Agent：** 🤖 附 agent skill · 🔌 MCP 伺服器 · ⌨️ 指令列 · 📚 函式庫／API · 🧩 外掛設定檔（Claude／Codex／Cursor）
- **授權：** 🟢 寬鬆授權／公眾領域 · 🟡 Copyleft（GPL／AGPL／MPL） · 🟠 自訂授權：原始碼可見、模型授權或混合，請讀條款 · ⚪ 未標示 · ¹ 商用有條件
- **狀態：** 👀 觀察中 · 💤 超過 12 個月沒更新 · 🗄️ 已封存 · ⛔ 已淘汰（保留參考）
- **策展評語：** 🏛 官方出品 · 🎯 有獨特價值 · ⚖️ 邊緣（與基礎模型能力重疊）
- 🏠 清單維護者 Gary Hsieh 自己做的 · ⭐ GitHub 星數，每週更新 · 🤗 放在 Hugging Face

<a id="agents"></a>
## 給 AI agent 用

整份清單就是一個 JSON 檔，直接給 agent 讀，不用爬這個頁面。

```bash
curl -sL https://raw.githubusercontent.com/romanticamaj/awesome-music-gen-toolkit/main/data/tools.json | jq '.tools[] | select(.tasks[] == "music.text-to-music") | {name, url, install, agent_score}'
```

Schema: [`schema/v3/tools.schema.json`](https://github.com/romanticamaj/awesome-hub-gh/blob/main/schema/v3/tools.schema.json) · 每筆資料的 `tasks`、`interfaces`、`license.class`、`agent`、`usage` 都是固定欄位。

<a id="contributing"></a>
## 參與貢獻

想推薦新工具？到 hub repo 開一個 [**New tool** issue](https://github.com/romanticamaj/awesome-hub-gh/issues/new?template=new-tool.yml)（清單選 `music`）。機器人會排進佇列，每一筆新增與移除都由真人在每週審核時決定，詳見 [GOVERNANCE.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/GOVERNANCE.md) 與 [CONTRIBUTING.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/CONTRIBUTING.md)。

## 授權

清單資料與文字採 [CC0-1.0](LICENSE)。各專案有自己的授權，使用前請自行確認。

<sub>Generated by `scripts/generate.py` from `data/` on 2026-12-07. Do not edit by hand.</sub>
