<p align="center">
  <img src="readme-header.png" alt="Mawy Labs — Open speech & language foundations for Turkmen" width="100%">
</p>

**Mawy Labs** is an independent AI research lab building open speech recognition (ASR), expressive text-to-speech (TTS), and compact local models for the Turkmen language.

> **Website:** [mawylabs.com](https://mawylabs.com) &nbsp;·&nbsp; **Hugging Face:** [@mawy-labs](https://huggingface.co/mawy-labs) &nbsp;·&nbsp; **Flagship Product:** [Sesim](https://sesim.online)

### Research & Open Weights

| Artifact | Area | Highlights | Status |
|---|---|---|---|
| `omniasr-llm-1b-turkmen` | **ASR** | 1B speech checkpoint fine-tuned on TurkmenSpeech + conversational speech (`38.1%` held-out WER / `47.0%` sealed conv. WER; 4-bit & INT8) | Open Weights |
| `whisper-base-turkmen-v4` | **ASR** | Low-latency CTranslate2 INT8 production checkpoint (`whisper-base-turkmen-v4-ct2`) for real-time voice turns | Production |
| `turkmen-conversational-speech` | **Dataset** | 28.9h natural spoken Turkmen corpus with Silero VAD segmentation & language verification | Published (Gated) |
| `turkmen-tts-studio` | **TTS** | 1,560-prompt 48 kHz / 24-bit mono studio recording & acoustic QA pipeline targeting Piper VITS & Matcha-TTS | Active |

### Flagship Product — Sesim

Built directly on Mawy Labs speech research, **[Sesim](https://sesim.online)** is a Turkmen-first voice AI assistant for Android and the web designed for natural low-latency conversation on constrained links.

### Engineering Principles

1. **Sealed benchmarks only** — evaluated on held-out conversational Turkmen audio, never cherry-picked studio demos.
2. **Hardware resourcefulness** — quantized INT8 / 4-bit runtimes engineered for consumer laptops, phones, and 4 GB GPUs.
3. **Radical simplification** — clean data, inspectable weights, and reproducible pipelines.
