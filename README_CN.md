> **内测版**：`v0.1.0-beta.1` 是第一个版本，见[更新说明与已知问题](CHANGELOG.md)。

> [!IMPORTANT]
> 帧记在你的电脑上运行，但部分数据会发出去：**画面截图、字幕和标题**发给你配置的画面模型接口；开启在线语音识别时，**音频**发给阿里云；**“解析并分析”会把视频链接提交给第三方网站 `snapwc.com`**。请只处理你有权下载和分析的内容。

<div align="center">

<img src="images/icon.png" alt="帧记图标" width="96">

# FrameNote 帧记

### 把视频变成带截图和时间轴的笔记

**浏览器捕获 · 字幕与语音识别 · 区分发言人 · 画面描述 · 导出 Word**

从浏览器抓取视频，得到按时间排列的画面、谁说了什么、AI 总结和一份 Word 文档。

[![平台](https://img.shields.io/badge/platform-Windows-0078D6?style=for-the-badge)](#安装)
[![Chrome](https://img.shields.io/badge/extension-Chrome%20MV3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](#安装)
[![许可证](https://img.shields.io/badge/license-freeware-green?style=for-the-badge)](LICENSE)

[**⬇ 下载**](https://github.com/Vesper6/framenote/releases)
&nbsp;&nbsp;·&nbsp;&nbsp;
[**📖 使用方法**](#使用方法)
&nbsp;&nbsp;·&nbsp;&nbsp;
[**🇺🇸 English**](README.md)
&nbsp;&nbsp;·&nbsp;&nbsp;
[**🐛 反馈问题**](https://github.com/Vesper6/framenote/issues)

</div>

<p align="center">
  <img src="images/overview.png" alt="帧记任务页：费用信息与联合分析总结" width="100%">
</p>

<p align="center"><i>配图使用合成的演示视频。</i></p>

## 功能亮点

- **两种捕获方式**：支持的视频网站上，扩展读取标题和字幕，经解析网站下载视频；其他页面直接录制标签页画面和声音。
- **字幕优先**：网站字幕 → 视频内嵌字幕 → 语音识别。
- **区分发言人**：阿里云 `qwen-audio-3.1-asr-flash` 在线识别，需要阿里云 Key。
- **智能抽帧**：跟随字幕发音时间和画面切换（也可固定间隔），默认每个视频最多 60 帧，可调到 300。
- **画面描述**：由多模态模型逐帧描述（默认 `MiniCPM-V-4.7-35B-A3B`）。
- **联合分析**：在任务里添加本地视频，一起总结。
- **结果可编辑**：标题、总结、字幕、发言人名称、画面描述。
- **导出 Word**：截图、描述和发言按时间线排版。
- **边看边问**：在播放器下提问，模型会看当前画面、最近几张画面和到此为止的字幕。
- **看直播（RTSP）**：看摄像头或直播流，有声音时每隔几秒抽一张（默认 2 秒，可调），边看边识别语音，停止后生成总结。不录制原视频。
- **手动截帧**：播放器暂停处可截一张加入时间轴，不想要的画面可以删除。
- **进度与费用可见**：下载和画面描述有进度条，显示预计剩余时间；分析中、上传或重新分析前给出费用预估，并显示实际用量。

<p align="center">
  <img src="images/timeline.png" alt="画面时间线：画面描述与带时间戳的字幕" width="90%">
</p>

## 安装

**要求**：Windows 10/11（64 位）、Chrome 116+、一个多模态模型的 API Key。下载包已自带 [FFmpeg](https://ffmpeg.org/)。

1. 从 [Releases](https://github.com/Vesper6/framenote/releases) 下载压缩包并解压。
2. 双击 `framenote.exe`，浏览器会打开 <http://127.0.0.1:8080>。黑色窗口是程序本体，关掉即退出。
3. Chrome 打开 `chrome://extensions`，开启**开发者模式**，点**加载已解压的扩展程序**，选择 `extension` 目录。
4. 点网页右上角**设置**填写：

[Key 怎么申请](#获取-api-key)。

| 设置项 | 用途 | 说明 |
|---|---|---|
| 多模态模型 API Key | 画面描述与总结 | 兼容 OpenAI 接口，默认 `https://api.modelbest.cn/v1` |
| 阿里云百炼 API Key | 无字幕视频的文字识别（可选） | 北京地域；业务空间 ID 一般留空 |

程序没有代码签名，首次运行时 Windows 可能弹出 SmartScreen 提示。

## 获取 API Key

模型 Key 必填，语音识别 Key 可选。用你自己的账号申请，用量和费用记在你自己名下。

### 1. 多模态模型 Key（画面描述、总结、问答必需）

默认使用面壁智能的 MiniCPM-V（[官方接口说明](https://github.com/OpenBMB/MiniCPM-V/blob/main/docs/api.md)）。

1. 打开 [platform.modelbest.cn](https://platform.modelbest.cn/)，点“登录”（没有账号先注册）。
2. 进入 **API Key**，创建一个并复制。
3. 在帧记右上角点**设置**，粘贴到“多模态模型”的 **API Key**，保存。接口地址保持 `https://api.modelbest.cn/v1`，模型保持 `MiniCPM-V-4.7-35B-A3B`。

写本文时该模型限时免费，并按分钟限速；以平台页面的现行说明为准。也可以换成其他兼容 OpenAI 接口、**支持图片输入**的模型：改接口地址和模型名，填对方的 Key。

### 2. 阿里云百炼 Key（可选，语音识别并区分发言人）

只有没有字幕的视频和直播才用得到（[官方说明](https://help.aliyun.com/zh/model-studio/get-api-key)）。

1. 登录阿里云，控制台提示时开通“大模型服务平台百炼”。
2. 打开[华北2（北京）的 API Key 页面](https://bailian.console.aliyun.com/cn-beijing/model/settings/api-key)。其他地域的 Key 用不了。
3. 点**创建 API Key**，业务空间保持默认。完整的 Key 只显示这一次，请立即复制。
4. 在帧记**设置**里粘贴到“语音识别”的 **API Key**，业务空间 ID 留空，保存。

按量计费（2026 年 11 月价格：每百万 Token 输入约 ¥0.8、输出约 ¥2.7；实测两分钟视频约 ¥0.003），以阿里云现行价格为准。

**Key 要保密**：不要出现在截图或反馈里。帧记把它明文保存在你的电脑上。

## 使用方法

| 场景 | 操作 |
|---|---|
| B站、抖音等视频页面 | 点扩展 → **解析并分析** |
| 其他页面，或解析失败 | 点扩展 → **录制画面** → 播放 → **停止录制** |
| 手头有本地视频 | 拖入任务，联合分析 |

在任务页上：

- **编辑**：修改标题、总结、字幕、发言人和画面描述。
- **语音识别发言人**：重新识别并区分发言人。
- **重新分析**、**导出 Word**、**删除任务**。

解析网站有时要求验证，请在它的页面上自己完成。

## 数据与安全

- 任务和设置保存在 `%LOCALAPPDATA%\framenote`（可用 `VSB_DATA_DIR` 修改）。**API Key 以明文保存在其中。**
- 没有访问令牌。服务只监听 `127.0.0.1` 并校验 `Host` 与 `Origin`，其他网页无法调用；其他浏览器扩展只能提交视频和读取任务，本机上的其他程序则不受限制。
- 全部配置项见下载包里的 `.env.example`，包括费用预估单价。

## 已知限制

- 完整流程只用一个 B 站公开视频和一个抖音公开视频测过，其他网站未验证。
- 超过约 4 分半的视频分段识别，不同段的发言人编号互不对应；已用 7 分钟视频测过。
- 登录状态下读取网站字幕未验证。
- 没有配置阿里云 Key 时，无字幕的视频只有画面描述，没有文字。
- 录制的是整个标签页，会包含网页控件和弹窗。
- 解析依赖第三方网站，对方改版后可能失效。
- 费用为估算，未扣除免费额度。
- 只在 Windows 上运行过，macOS 和 Linux 未测试。

## 架构

```mermaid
flowchart LR
    Ext[Chrome 扩展] -->|解析直链或录制内容| API[本机服务 127.0.0.1]
    Upload[本地视频上传] --> API
    Ext -.->|视频链接| Parser[解析网站]
    API --> Text[字幕 / 语音识别]
    API --> Frames[FFmpeg 抽帧]
    Text --> Model[多模态模型]
    Frames --> Model
    Model --> Task[可编辑的时间线与总结]
    Task --> Word[导出 Word]
```

## 许可证

免费使用，保留所有权利：不得修改、反向工程或再分发。全文见 [LICENSE](LICENSE)。程序使用的开源组件见下载包里的 `THIRD_PARTY_NOTICES.txt`。附带的 FFmpeg 是独立程序，按 GNU GPL v3 授权（见 `ffmpeg-license` 目录）。
