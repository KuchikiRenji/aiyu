<div align="center">

# aiyu - AI Shell Pipeline Toolkit

**Build powerful AI workflows in your terminal with simple shell commands**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS-green.svg)](https://github.com/GabrieleRisso/aiyu)
[![Shell](https://img.shields.io/badge/Shell-Bash-orange.svg)](https://github.com/GabrieleRisso/aiyu)
<a href="https://hits.seeyoufarm.com"><img src="https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2FGabrieleRisso%2Faiyu&count_bg=%234D4244&title_bg=%23EA2424&icon_color=%233E3636&title=visitors&edge_flat=false"/></a>

[Features](#features) | [Installation](#installation) | [Quick Start](#quick-start) | [Commands](#available-commands) | [Examples](#usage-examples) | [Contributing](#contributing)

</div>

---

## What is aiyu?

**aiyu** is a collection of composable shell functions that let you build AI-powered pipelines directly from your command line. Chain together text-to-speech, speech-to-text, translation, image generation, and ChatGPT queries using simple Unix-style commands.

Think of it as **Unix pipes for AI** - connect different AI capabilities together to create powerful workflows without writing code.

### Why aiyu?

- **No coding required** - Just chain shell commands like `m2a | a2t | t2a`
- **Runs locally** - Works on any laptop with CPU-optimized models
- **Hackable** - Simple bash functions you can customize
- **Beautiful TUI** - Modern terminal interface powered by [Charm](https://charm.sh/)
- **Multi-language support** - Works with 50+ languages for translation and speech

---

## Features

| Feature | Description |
|---------|-------------|
| **Text to Speech (TTS)** | Convert text to natural-sounding audio using gTTS |
| **Speech to Text (STT)** | Transcribe audio files with OpenAI Whisper |
| **AI Chat** | Query ChatGPT/GPT-4 directly from terminal |
| **Translation** | Translate text between 50+ languages |
| **Image Generation** | Create images from text with Stable Diffusion |
| **Audio Enhancement** | Improve audio quality with noise reduction |
| **Subtitle Generation** | Create SRT subtitles from audio/video |
| **Code Generation** | Generate code snippets with AI assistance |

### Key Highlights

- **Cross-platform**: Linux and macOS compatible (Windows coming soon)
- **CPU-optimized**: No GPU required for most operations
- **Docker support**: Run AI models in containers for easy setup
- **Session management**: Persistent chat sessions with GPT
- **Interactive TUI**: Beautiful terminal interface with [gum](https://github.com/charmbracelet/gum)

---

## Installation

### Prerequisites

- Bash shell (Linux/macOS)
- [Docker](https://docs.docker.com/engine/install/) (recommended)
- [gum](https://github.com/charmbracelet/gum#installation) (for TUI)
- OpenAI API key (for GPT features)

### Quick Install

```bash
# Clone the repository
git clone https://github.com/GabrieleRisso/aiyu.git
cd aiyu

# Set your OpenAI API key
export OPENAI_API_KEY="your-api-key-here"

# Or source the env file (edit it first with your key)
source env.list

# Load a function
source t2a

# Start using it!
t2a "Hello, how are you today?"
```

---

## Quick Start

### Basic Usage Pattern

Each aiyu command follows the pattern `input2output`:

```
[input type]2[output type] [arguments]
```

### Input/Output Types

| Code | Type | Example |
|------|------|---------|
| `t` | text | `.txt` file or string |
| `a` | audio | `.mp3` audio file |
| `p` | prompt | ChatGPT query |
| `s` | subtitle | `.srt` subtitle file |
| `c` | code | source code |
| `i` | image | `.png` image file |
| `m` | microphone | live audio input |
| `sk` | speaker | audio output |

---

## Available Commands

### Conversion Matrix

|  | prompt | text | subtitle | audio | code | image |
|---|---|---|---|---|---|---|
| **prompt** | `p2p` | `p2t` | - | `p2a` | `p2c` | - |
| **text** | `t2p` | `t2t` | - | `t2a` | `t2c` | `t2i` |
| **subtitle** | - | `s2t` | `s2s` | `s2a` | - | - |
| **audio** | `a2p` | `a2t` | `a2s` | `a2a` | - | - |
| **code** | - | - | - | - | `c2c` | - |

### Command Reference

| Command | Description | Example |
|---------|-------------|---------|
| `t2a` | Text to Audio - Ask GPT and generate speech | `t2a "What is AI?"` |
| `a2t` | Audio to Text - Transcribe with Whisper | `a2t recording.mp3` |
| `t2t` | Text Translation - Translate between languages | `t2t en input.txt` |
| `t2i` | Text to Image - Generate with Stable Diffusion | `t2i "sunset over mountains"` |
| `p2c` | Prompt to Code - Generate code with GPT | `p2c "python fibonacci"` |
| `a2a` | Audio to Audio - Translate/enhance audio | `a2a fr audio.mp3` |
| `a2s` | Audio to Subtitles - Generate SRT files | `a2s video.mp4` |
| `m2a` | Microphone to Audio - Record from mic | `m2a` |
| `a2sk` | Audio to Speaker - Play audio file | `a2sk output.mp3` |

---

## Usage Examples

### Real-time Voice Translation

Record your voice and translate to French:

```bash
m2a && a2a fr && a2sk
```

This pipeline:
1. Records audio from your microphone (`m2a`)
2. Translates the audio to French (`a2a fr`)
3. Plays the translated audio (`a2sk`)

### Voice-Activated AI Assistant

Ask a question by voice and get an audio response in Italian:

```bash
m2a && a2p && p2a && a2a it
```

This pipeline:
1. Records your question (`m2a`)
2. Transcribes audio to text prompt (`a2p`)
3. Sends to GPT and generates audio response (`p2a`)
4. Translates response to Italian (`a2a it`)

### Generate Subtitles for Video

```bash
a2s my_video.mp4
```

### Create AI Art from Text

```bash
t2i "cyberpunk city at night, neon lights, rain"
```

### Transcribe a Podcast

```bash
a2t podcast_episode.mp3
```

---

## Dependencies

aiyu automatically prompts you to install missing dependencies. The toolkit leverages:

| Tool | Purpose | Installation |
|------|---------|--------------|
| [shell-gpt](https://github.com/TheR1D/shell_gpt) | ChatGPT CLI interface | Docker |
| [whisper-ctranslate2](https://github.com/jordimas/whisper-ctranslate2) | Speech recognition | `pip install whisper-ctranslate2` |
| [gTTS](https://gtts.readthedocs.io/) | Text-to-speech | `pip install gTTS` |
| [translate-shell](https://github.com/soimort/translate-shell) | Translation | Docker |
| [Stable Diffusion](https://github.com/fboulnois/stable-diffusion-docker) | Image generation | Docker |
| [RNNoise](https://github.com/GregorR/rnnoise-models) | Audio noise reduction | Included |
| [gum](https://github.com/charmbracelet/gum) | Terminal UI | [Install guide](https://github.com/charmbracelet/gum#installation) |
| [ffmpeg](https://ffmpeg.org/) | Audio/video processing | Package manager |

---

## Screenshots & Tutorial

See the [Wiki](https://github.com/GabrieleRisso/aiyu/blob/main/wiki.md) for detailed tutorials and screenshots.

---

## Contributing

Contributions are welcome! Here's how you can help:

- Add new AI pipeline functions
- Improve documentation
- Report bugs and suggest features
- Optimize performance
- Add Windows support




---

## Roadmap

- [ ] Windows support
- [ ] GPU acceleration options
- [ ] Web UI interface
- [ ] More AI model integrations
- [ ] Comprehensive documentation

---

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

Copyright © 2023-2026 Gabriele Risso

---

## Citation

If you use aiyu in your research or project, please cite:

```bibtex
@misc{aiyu,
  author = {Gabriele Risso},
  title = {aiyu: AI Shell Pipeline Toolkit for Terminal-Based AI Workflows},
  year = {2023},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/GabrieleRisso/aiyu}},
}
```

---

## Contact

For custom implementations or questions:

- Email: gabriele.risso@protonmail.ch
- GitHub Issues: [Create an issue](https://github.com/GabrieleRisso/aiyu/issues)

---

<div align="center">

**If you find aiyu useful, please give it a star!**

Made with love for the AI and open-source community

</div>
