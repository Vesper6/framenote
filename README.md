> **Beta:** `v0.1.0-beta.1` is the first release. See the [changelog and known issues](CHANGELOG.md).

> [!IMPORTANT]
> FrameNote runs on your machine, but some data leaves it: **frame screenshots, subtitles and titles** go to the vision-model API you configure, **audio** goes to Alibaba Cloud if you enable online speech recognition, and **"Parse and analyze" submits the video link to the third-party site `snapwc.com`**. Only process content you are allowed to download and analyze.

<div align="center">

<img src="images/icon.png" alt="FrameNote logo" width="96">

# FrameNote 帧记

### Turn any video into an illustrated, timestamped note

**Browser capture · Subtitles & speech recognition · Speaker labels · Frame descriptions · Word export**

Grab a video from your browser and get a timeline of frames, who said what, an AI summary, and a Word document.

[![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=for-the-badge)](#install)
[![Chrome](https://img.shields.io/badge/extension-Chrome%20MV3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](#install)
[![License](https://img.shields.io/badge/license-freeware-green?style=for-the-badge)](LICENSE)

[**⬇ Releases**](https://github.com/Vesper6/framenote/releases)
&nbsp;&nbsp;·&nbsp;&nbsp;
[**📖 Usage**](#using-framenote)
&nbsp;&nbsp;·&nbsp;&nbsp;
[**🇨🇳 简体中文**](README_CN.md)
&nbsp;&nbsp;·&nbsp;&nbsp;
[**🐛 Report an Issue**](https://github.com/Vesper6/framenote/issues)

</div>

<p align="center">
  <img src="images/overview.png" alt="FrameNote task page with cost information and the AI summary" width="100%">
</p>

<p align="center"><i>The interface is currently in Chinese. Screenshots use a synthetic demo video.</i></p>

## Highlights

- **Two ways to capture:** on supported video sites the extension reads the title and subtitles and downloads the video through a parser site; on any other page it records the tab with sound.
- **Subtitles first:** website subtitles, then subtitles embedded in the file, then speech recognition.
- **Speaker labels:** online recognition with Alibaba Cloud `qwen-audio-3.1-asr-flash`. Needs an Alibaba Cloud key.
- **Smart frame extraction:** follows subtitle timing and scene changes (or fixed intervals); up to 60 frames per video by default, configurable to 300.
- **Frame descriptions:** each described by a multimodal model (default `MiniCPM-V-4.7-35B-A3B`).
- **Joint analysis:** add local videos to a task and summarize them together.
- **Editable results:** titles, summaries, subtitles, speaker names and frame descriptions.
- **Word export:** screenshots, descriptions and speech laid out along the timeline.
- **Ask while you watch:** type a question under the player; the model sees the current picture, recent frames and the subtitles so far.
- **Live streams (RTSP):** watch a camera or live feed, with a frame every few seconds while there is sound (default 2, adjustable), live transcription, and a summary when you stop. The video itself is not recorded.
- **Manual capture:** pause the player and add that picture to the timeline, or delete one you don't want.
- **Progress and cost:** progress bars for download and frame description, time remaining, an estimated cost during analysis and before you upload or re-run, and actual token usage.

<p align="center">
  <img src="images/timeline.png" alt="Timeline of frames with descriptions and timestamped subtitles" width="90%">
</p>

## Install

**Requirements:** Windows 10/11 (64-bit), Chrome 116+ and an API key for a multimodal model. [FFmpeg](https://ffmpeg.org/) is included in the download.

1. Download the ZIP from [Releases](https://github.com/Vesper6/framenote/releases) and unzip it.
2. Double-click `framenote.exe`. Your browser opens <http://127.0.0.1:8080>. The console window is the program; closing it quits.
3. In Chrome open `chrome://extensions`, enable **Developer mode**, choose **Load unpacked** and select the `extension` folder.
4. Click **设置** (Settings) at the top right and enter your keys:

[How to get the keys](#getting-api-keys).

| Setting | Needed for | Notes |
|---|---|---|
| Multimodal model API key | Frame descriptions and summaries | OpenAI-compatible; default endpoint `https://api.modelbest.cn/v1` |
| Alibaba Cloud Model Studio API key | Transcripts for videos without subtitles (optional) | Beijing region; leave the workspace ID empty in most cases |

The binary is not code-signed, so Windows SmartScreen may warn on first launch.

## Getting API keys

You need a model key; the speech-recognition key is optional. Keys are your own: usage and any charges go to your account.

### 1. Multimodal model key (required for descriptions, summaries and Q&A)

The default model is MiniCPM-V from ModelBest ([official API guide](https://github.com/OpenBMB/MiniCPM-V/blob/main/docs/api.md)).

1. Open [platform.modelbest.cn](https://platform.modelbest.cn/) (Chinese, with an English switch) and sign in or register (登录).
2. Go to **API Key**, create a key and copy it.
3. In FrameNote open **设置** (Settings), paste it into **多模态模型 → API Key** and save. Keep the default endpoint `https://api.modelbest.cn/v1` and model `MiniCPM-V-4.7-35B-A3B`.

At the time of writing this model was free for a limited time and rate limited per minute; check the platform for current terms. Any other OpenAI-compatible endpoint also works if the model accepts images: change the endpoint and model name, and enter that provider's key.

### 2. Alibaba Cloud key (optional, speech recognition with speaker labels)

Only needed for videos or live streams without subtitles ([official guide, Chinese](https://help.aliyun.com/zh/model-studio/get-api-key)).

1. Sign in to Alibaba Cloud and activate Model Studio (百炼) if the console asks you to.
2. Open the [API Key page for China (Beijing)](https://bailian.console.aliyun.com/cn-beijing/model/settings/api-key). Keys from other regions do not work.
3. Click **创建 API Key** (Create API key) and keep the default workspace. The full key is shown only once, so copy it right away.
4. In FrameNote open **设置**, paste it into **语音识别 → API Key**, leave the workspace ID empty and save.

This service is billed by usage (about ¥0.8 per million input tokens and ¥2.7 per million output tokens as of November 2026; a two-minute video cost about ¥0.003 in our tests). Check Alibaba Cloud for current prices.

**Keep keys private.** Do not post them in screenshots or issues. FrameNote stores them in plain text on your computer.

## Using FrameNote

| You have | Do this |
|---|---|
| A video page on Bilibili, Douyin and similar sites | Extension → **解析并分析** (Parse and analyze) |
| Any other page, or parsing failed | Extension → **录制画面** (Record) → play → **停止录制** (Stop) |
| A local video file | Drop it into a task for joint analysis |

Then, on the task page:

- **编辑** edits the title, summary, subtitles, speakers and descriptions.
- **语音识别发言人** re-runs speech recognition to separate speakers.
- **重新分析** analyzes again; **导出 Word** exports the document; **删除任务** deletes the task.

Parsing sites sometimes ask for verification. Complete it yourself on their page.

## Data and security

- Tasks and settings are stored in `%LOCALAPPDATA%\framenote` (override with `VSB_DATA_DIR`). **API keys are stored there in plain text.**
- There is no access token. The service listens on `127.0.0.1` only and checks `Host` and `Origin`, so other web pages cannot call it. Other browser extensions can only submit videos and read tasks; other programs on your computer can do anything.
- The `.env.example` file in the download lists all options, including price overrides for cost estimates.

## Limitations

- Tested end to end with one public Bilibili video and one public Douyin video. Other sites have not been verified.
- Videos longer than about 4.5 minutes are recognized in chunks; speaker numbers do not carry across chunks. Tested with a 7-minute video.
- Reading website subtitles while signed in has not been verified.
- Without an Alibaba Cloud key, videos that have no subtitles get frame descriptions but no transcript.
- Recording captures the whole tab, including page controls and pop-ups.
- Parsing depends on a third-party website and may stop working if it changes.
- Cost figures are estimates and do not deduct free quotas.
- Windows only has been run; macOS and Linux are untested.

## Architecture

```mermaid
flowchart LR
    Ext[Chrome extension] -->|parse link or tab recording| API[Local service 127.0.0.1]
    Upload[Local video upload] --> API
    Ext -.->|video link| Parser[Parser website]
    API --> Text[Subtitles / speech recognition]
    API --> Frames[FFmpeg frame extraction]
    Text --> Model[Multimodal model]
    Frames --> Model
    Model --> Task[Editable timeline and summary]
    Task --> Word[Word export]
```

## License

Free to use. All rights reserved: no modification, reverse engineering or redistribution. See [LICENSE](LICENSE). Open-source components used by the program are listed in `THIRD_PARTY_NOTICES.txt` in the download. The bundled FFmpeg is a separate program under the GNU GPL v3 (`ffmpeg-license` folder).
