---
name: vibe-transcription
description: >
  Help users set up and use Vibe for offline audio/video transcription with
  Whisper. Covers installation, model selection, batch processing, subtitle
  export (SRT/VTT/PDF/DOCX), speaker diarization, and GPU optimization across
  macOS, Windows, and Linux.
---

# Vibe Transcription Assistant

Provenance: [thewh1teagle/vibe](https://github.com/thewh1teagle/vibe) (6.6k stars)
Source URL: https://github.com/thewh1teagle/vibe

## What Vibe Does

Vibe is a cross-platform desktop application that transcribes audio and video
files entirely offline using OpenAI Whisper. It supports nearly every spoken
language, outputs to SRT, VTT, TXT, HTML, PDF, JSON, and DOCX, and can
leverage GPU acceleration on macOS (CoreML), Windows/Linux (Vulkan), and
Nvidia/AMD/Intel hardware.

Key capabilities:
- Batch transcribe multiple files at once
- Speaker diarization to label who said what
- Translate any language to English during transcription
- Stable timestamps mode for subtitle/movie-grade timing (VAD-backed)
- Transcribe from microphone or system audio in real time
- Summarize transcripts via Claude API or Ollama
- Download audio from YouTube, Vimeo, Facebook, Twitter before transcribing
- HTTP API mode (`--server`) for programmatic access
- CLI mode for automation pipelines

## Required Inputs

The user should provide:
1. **Audio or video file(s)** to transcribe, or a URL to download from
2. **Target language** (if not auto-detected) and desired output format
3. **Any special requirements**: speaker diarization, stable timestamps for
   subtitles, translation to English, custom Whisper model, GPU preferences

## Workflow

### 1. Installation Guidance

Help the user install Vibe for their platform:
- **macOS / Windows / Linux**: download from https://thewh1teagle.github.io/vibe/
- Verify GPU support: CoreML on macOS, Vulkan on Windows/Linux, Nvidia/AMD/Intel
- For CLI usage: `vibe --help` after installation

### 2. Model Selection

Guide the user to pick the right Whisper model:
- **Tiny/Base**: fast, lower accuracy, good for drafts or short clips
- **Small/Medium**: balanced speed and accuracy for most use cases
- **Large-v3**: highest accuracy, slower, needs more VRAM
- Custom models can be imported via `vibe://download/?url=<model url>`

### 3. Transcription Setup

Based on the user's files and goals:
- Single file or batch mode
- Choose output format: SRT for subtitles, VTT for web, DOCX for documents,
  PDF for sharing, TXT for plain text, JSON for programmatic use
- Enable speaker diarization if multiple speakers
- Enable stable timestamps mode for subtitle/movie-grade timing
- Enable translation to English if source is non-English
- Set caption length for video/reels optimization

### 4. Troubleshooting

Common issues:
- GPU not detected: check Vulkan/CoreML drivers, fall back to CPU
- Model download failures: verify network, try smaller model first
- Poor accuracy: try larger model, check audio quality, specify language manually
- Timestamp drift in subtitles: enable stable timestamps mode (VAD-backed)

### 5. Post-Transcription

After transcription:
- Review output in real-time preview
- Export to chosen format(s)
- Use built-in summarization (Claude API or Ollama) for quick summaries
- Print directly to any printer if needed

## Output Contract

Provide the user with:
- Clear step-by-step guidance for their specific transcription task
- Recommended model and settings based on their hardware and requirements
- Troubleshooting steps for any issues encountered
- Format conversion advice when needed

## References

- Repository: https://github.com/thewh1teagle/vibe
- Documentation: https://thewh1teagle.github.io/vibe/
- Building from source: https://github.com/thewh1teagle/vibe/blob/main/docs/building.md
- Features: SRT, VTT, TXT, HTML, PDF, JSON, DOCX export; speaker diarization;
  GPU acceleration; batch processing; real-time preview; CLI and HTTP API
