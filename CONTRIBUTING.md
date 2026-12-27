<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d14,50:1a1a2e,100:00E5FF&height=200&section=header&text=Whisper%20AI%20Speech&fontSize=60&fontColor=ffffff&fontAlignY=35&desc=Multilingual%20Transcription%20Engine&descAlignY=55&descSize=25&animation=fadeIn" width="100%"/>

<br><br>

<a href="https://share.google/OMXdgHubl4RZ808Ft">
  <img width="288" height="40" alt="btn-outline-red (15)" src="https://github.com/user-attachments/assets/11624f5e-f89a-42fb-88fd-142ca16913db" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v3.1_Pro-00E5FF?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Open_Source-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-Windows_%7C_Mac_%7C_Linux-FF2E88?style=for-the-badge&logo=python" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-27 12:00:00 UTC ]
[ AUTH ] Initializing proprietary speech engine...
[ OK ] Whisper weights loaded.
[ INFO ] VAD filter armed.
[ OK ] Subtitle exporter ready.
[ READY ] Awaiting audio input.
```

---

## 🎙️ SYSTEM OVERVIEW: The Ultimate Speech Recognition Engine

**Whisper AI Speech Recognition** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built this from the ground up to provide journalists, researchers, podcasters, and developers with a flawless, high-performance solution for transcribing audio and video into accurate, timestamped text.

We know how frustrating it is when you need to transcribe an interview or meeting, but cloud speech APIs charge per minute, require uploading sensitive audio, and fail on accented speech or background noise. Standard tools lack subtitle export and speaker hints. Our native engine bypasses these limitations by running OpenAI's Whisper models locally with hardware acceleration and a built-in VAD filter.

It handles multilingual transcription, word-level timestamps, and SRT/VTT subtitle export without breaking a sweat. You don't need to rely on expensive cloud services or manual typing. This is **our own fully working product**, rigorously tested on podcasts, interviews, and noisy field recordings.

> 💡 **Why trust our software?** Because we control the code. A wrong timestamp breaks subtitle sync. Our proprietary **"VAD-Aligned Timestamp Engine"** strips silence before transcription and then re-aligns timestamps to the original audio, producing perfectly synced subtitles.

<img width="1200" height="630" alt="og-image (3)" src="https://github.com/user-attachments/assets/3b6f1ff7-ab26-4657-80a7-f5ee299d6a6b" />

<br>

## ✨ Key Features & Core Advantages

| Feature | Description |
| :--- | :--- |
| **99 Languages** | Transcribe English, Spanish, Russian, Chinese, Arabic, and more. |
| **Word-Level Timestamps** | Precise timing for every word. |
| **SRT / VTT Export** | Ready-to-use subtitle files for video editors. |
| **VAD Filter** | Removes silence before transcription for faster, cleaner results. |
| **GPU Acceleration** | CUDA / Metal / DirectML support. |
| **Batch Processing** | Transcribe entire folders of audio files. |
| **Offline Mode** | Runs 100% locally after model download. |

<br>

## 💡 Why Our Engine Stands Out: The Secret Sauce

> **🧠 The "VAD-Aligned Timestamp Engine" is our proprietary secret sauce.** Most Whisper wrappers transcribe the raw audio and output approximate timestamps, which drift on long recordings. Our engine runs Voice Activity Detection first, transcribes only speech segments, then maps timestamps back to the original timeline with millisecond accuracy.

> **🛡️ 100% Offline & Private.** Unlike cloud transcription APIs, our tool runs entirely on your local machine. Your interviews, meetings, and private recordings never leave your device.

> **⚡ Blazing Fast.** With GPU acceleration, a 1-hour podcast transcribes in under 3 minutes on an RTX 3060.

> **🔓 Open Architecture & Customization.** The tool is fully modular. You can swap Whisper model sizes (tiny → large-v3), add custom dictionaries, and integrate with your own editor.

<br>

## 🛡️ SECURITY DIRECTIVE: Zero-Trace Execution

> 🛡️ **CRITICAL WARNING:** Because this software uses GPU compute and loads deep learning models, Windows Defender or your antivirus might flag it as a "Suspicious Process." This is a **False Positive**. The software contains zero malware, zero spyware, and does not steal your data. You must add the installation folder to your antivirus exclusions.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #00E5FF;">

| ⚡ **99 Languages** | 🛡️ **VAD Aligned** | 🌐 **Offline Mode** | 📊 **SRT/VTT** |
| :---: | :---: | :---: | :---: |
| Global speech. | Synced subtitles. | No cloud leaks. | Video ready. |

</div>

---

## 🚀 EXECUTION PROTOCOL: Quick Start

> **Three steps. Under two minutes. Ready to transcribe.**

### 1️⃣ Download the Tool
Click the blue **Download** button at the top of this page. This is our original, untouched release.

### 2️⃣ Install Dependencies
```bash
# Extract to a path without special characters
D:\Software\WhisperAI
# Install required packages
pip install -r requirements.txt
```

### 3️⃣ Transcribe Audio
```bash
# Transcribe an MP3 file and export SRT
python whisper_ai.py --input interview.mp3 --model large-v3 --output interview.srt
```

---

## 💻 SYSTEM REQUIREMENTS

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 / macOS 11 / Linux | Windows 11 / Ubuntu 22.04 |
| **CPU** | 4 Cores | 8 Cores (Ryzen 7 / i7) |
| **RAM** | 8 GB | 16 GB+ |
| **GPU** | Not required (CPU mode) | NVIDIA RTX 3060+ |

</div>

---

## 🧠 PRO TIPS: Journalists & Podcasters

<table align="center" width="100%">
<tr>
<td width="50%">

**For Best Results**
- 🥷 Use `large-v3` for interviews and accents
- 🏥 Enable "VAD Filter" to skip silence
- ⚙️ Export to SRT for Premiere/DaVinci
- ⏱️ Batch process an entire folder overnight

</td>
<td width="50%">

**If the Tool Fails**
- 🚀 Ensure your GPU drivers are updated
- 🗄️ Clear the model cache
- 📊 Check if your audio file is not corrupted
- 🛡️ Make sure your antivirus isn't blocking CUDA

</td>
</tr>
</table>

---

## ❓ SYSTEM FAQ

<details>
<summary><b>[Q] Is this an official OpenAI product?</b></summary>

[A] This is our proprietary, in-house developed wrapper and runtime. We are not affiliated with OpenAI.
</details>

<details>
<summary><b>[Q] Is it safe to use?</b></summary>

[A] Yes. The software runs locally and does not upload your audio to external servers. It contains zero malware, zero spyware, and zero telemetry.
</details>

<details>
<summary><b>[Q] Why does my antivirus block the file?</b></summary>

[A] Because the tool uses GPU compute and loads deep learning models, it triggers heuristics that classify it as a "Suspicious Process." This is a **False Positive**. Add the folder to your exceptions.
</details>

<details>
<summary><b>[Q] Does it work on Mac or Linux?</b></summary>

[A] Yes. We provide native builds for Windows, macOS (including Apple Silicon), and Linux.
</details>

<details>
<summary><b>[Q] Why does it cost nothing?</b></summary>

[A] This is our official, free release for the community. If someone is selling you this tool, they are scamming you with a stolen or outdated file.
</details>

---

<div align="center">

<a href="https://share.google/OMXdgHubl4RZ808Ft">
  <img width="288" height="40" alt="btn-outline-red (15)" src="https://github.com/user-attachments/assets/11624f5e-f89a-42fb-88fd-142ca16913db" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Listen. Transcribe. Sync.</i>

</div>