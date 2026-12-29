<p align="center">
  <img src="readme-header.png" alt="Mawy Labs — Open speech & language foundations for Turkmen" width="100%">
</p>

**Mawy Labs** is an independent, community-driven AI research initiative for Turkmenistan, building open speech recognition (ASR), expressive text-to-speech (TTS), compact local models, and datasets for the Turkmen language. It is bigger than any one person or app.

> **Website:** [mawylabs.com](https://mawylabs.com) &nbsp;·&nbsp; **Hugging Face:** [@mawy-labs](https://huggingface.co/mawy-labs) &nbsp;·&nbsp; **GitHub:** [@mawy-labs](https://github.com/mawy-labs) &nbsp;·&nbsp; **Community:** [GitHub Discussions](https://github.com/orgs/mawy-labs/discussions) &nbsp;·&nbsp; **First Flagship Product:** [Sesim](https://sesim.online)

### Research & Open Weights

| Artifact | Area | Highlights | Status |
|---|---|---|---|
| [`gigaam-v2-turkmen`](https://huggingface.co/mawy-labs/gigaam-v2-turkmen) | **ASR** | GigaAM Multilingual v2 (776M RNN-T) fine-tuned on 29.6h Turkmen speech (`33.65%` weighted WER; `41.79%` sealed conv., `27.67%` YT, `10.23%` CV; FP16 fits 4 GB GPU) | Production |
| [`omniasr-llm-1b-turkmen`](https://huggingface.co/mawy-labs/omniasr-llm-1b-turkmen) | **ASR** | 1B speech checkpoint fine-tuned on TurkmenSpeech + conversational speech (`38.1%` held-out WER / `47.0%` sealed conv. WER; 4-bit & INT8) | Open Weights |
| [`whisper-base-turkmen-v4`](https://huggingface.co/mawy-labs/whisper-base-turkmen-v4) / [`CT2`](https://huggingface.co/mawy-labs/whisper-base-turkmen-v4-ct2) | **ASR** | Low-latency CTranslate2 INT8 checkpoint for real-time voice turns | Open Weights |
| [`whisper-small-turkmen`](https://huggingface.co/mawy-labs/whisper-small-turkmen) / [`CT2`](https://huggingface.co/mawy-labs/whisper-small-turkmen-ct2) | **ASR** | Whisper Small (244M) fine-tuned for Turkmen; our most accurate Whisper Turkmen release, with INT8 CT2 (~245 MB) | Open Weights |
| [`zipvoice-turkmen`](https://huggingface.co/mawy-labs/zipvoice-turkmen) / [`code`](https://github.com/mawy-labs/zipvoice-turkmen) / [`demo`](https://huggingface.co/spaces/mawy-labs/zipvoice-turkmen-demo) | **TTS** | 24 kHz 2-stage distilled ZipVoice ONNX (INT8 ~124 MB CPU / FP32 ~473 MB) with 1-click Colab voice cloning, CC-0 ref & native Turkmen IPA frontend | Open Weights |
| [`best-turkmen-tts-model`](https://huggingface.co/mawy-labs/best-turkmen-tts-model) / [`demo`](https://huggingface.co/spaces/mawy-labs/best-turkmen-tts-demo) | **TTS** | 48 kHz Turkmen TTS derived from Silero V5 Turkic, tuned for natural conversational pacing | Open Weights |
| [`smart-turn-v3.2-turkmen`](https://huggingface.co/mawy-labs/smart-turn-v3.2-turkmen) | **Turn Detection** | 8M-param end-of-turn model for native-audio endpointing; INT8 ONNX 8.3 MB (`71.2%` held-out accuracy) | Open Weights |
| [`turkmen-conversational-speech`](https://huggingface.co/datasets/mawy-labs/turkmen-conversational-speech) | **Dataset** | 28.9h natural spoken Turkmen corpus with Silero VAD segmentation & language verification | Published (Gated) |
| [`turkmen-tts-studio`](https://github.com/mawy-labs/turkmen-tts-studio) | **TTS / Data** | 1,560-prompt 48 kHz / 24-bit mono studio recording & acoustic QA tooling targeting Piper VITS & Matcha-TTS | Active |

**Live demos:** [Turkmen ASR](https://huggingface.co/spaces/derkar00/turkmen-asr) (hosted under a maintainer's account) &nbsp;·&nbsp; [Best Turkmen TTS](https://huggingface.co/spaces/mawy-labs/best-turkmen-tts-demo) &nbsp;·&nbsp; [ZipVoice Turkmen](https://huggingface.co/spaces/mawy-labs/zipvoice-turkmen-demo) ([Colab Cloning](https://colab.research.google.com/github/mawy-labs/zipvoice-turkmen/blob/main/zipvoice_turkmen_voice_cloning.ipynb))

### Our First Flagship Product — Sesim

Built on Mawy Labs open research, **[Sesim](https://sesim.online)** is our first flagship product: a Turkmen-first voice AI assistant for Android and the web, designed for natural low-latency conversation on constrained connections. The product is closed-source; the open research and weights behind it are published above.

### Get Involved

Mawy Labs is community-driven. Developers, ML researchers, and native Turkmen speakers and linguists are all welcome — language contributors need no coding.

- **[GitHub Discussions](https://github.com/orgs/mawy-labs/discussions)** — ask questions, share ideas, and propose research.
- **[CONTRIBUTING.md](https://github.com/mawy-labs/.github/blob/main/CONTRIBUTING.md)** — the three contribution tracks and what we expect.
- **[Good first issues](https://github.com/mawy-labs/turkmen-tts-studio/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)** — small, well-scoped tasks for new developers.
- **[`turkmen-language` issues](https://github.com/mawy-labs/turkmen-tts-studio/issues?q=is%3Aissue+is%3Aopen+label%3Aturkmen-language)** — native speakers can review prompts, transcripts, pronunciation, dialect, and voice without writing code.

### Engineering & Community Principles

1. **Sealed benchmarks only** — evaluated on held-out conversational Turkmen audio, never cherry-picked studio clips. See [RESEARCH_STANDARDS.md](https://github.com/mawy-labs/.github/blob/main/RESEARCH_STANDARDS.md).
2. **Rights-cleared open data** — we publish only data, text, and weights we have clear rights or consent to share, respecting upstream licenses and gated terms. See [DATA_RIGHTS.md](https://github.com/mawy-labs/.github/blob/main/DATA_RIGHTS.md).
3. **Shared contributor credit** — code, research, evaluations, prompts, linguistics, voice/data review, documentation, and community help are all credited. See [CONTRIBUTORS.md](https://github.com/mawy-labs/.github/blob/main/CONTRIBUTORS.md).
4. **Hardware resourcefulness** — quantized INT8 / 4-bit runtimes engineered for consumer laptops, phones, and 4 GB GPUs.
5. **Radical simplification** — clean data, inspectable weights, and reproducible pipelines.
