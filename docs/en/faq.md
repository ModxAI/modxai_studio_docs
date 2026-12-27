# Frequently Asked Questions

> v1.2.2
> 2026-12

This page covers platform availability, feature comparisons, and common concepts for ModxAI. For error fixes and symptom-based diagnostics, see [Troubleshooting](./support/troubleshooting.md); for file paths and complete removal steps, see [Data Directories & Cleanup](./support/data-and-cleanup.md).

## Product Editions & CLI

### What is the difference between the desktop app (ModxAI Studio) and the command-line tool (ModxAI CLI)?

Both share the same local agent execution and inference engine, and can be installed independently or used side by side on the same machine:

- **ModxAI Studio (Desktop)**: Provides the full graphical interface covering Agent Workbench, AI Chat, model download and management, knowledge bases, data processing, LoRA fine-tuning, RSI self-improvement, and image/speech generation. Get desktop installers from the [download page](https://www.modxai.net/en/download).
- **ModxAI CLI (`modx`)**: A standalone command-line program with no desktop dependency, offering a dual-mode interactive terminal UI (Agent / Chat `modx --chat`), single-turn direct chat (`modx chat`), automated execution (`modx exec`), application service calls (`modx service`), and `mcp-serve` / `rpc` integration channels for terminal workflows, headless hosts, and automation pipelines. See [ModxAI CLI Overview & Installation](./features/cli/overview.md) for setup instructions.

### Do the CLI and desktop app share data?

Chat sessions, local databases, presets, and API credentials are stored separately so CLI runs never overwrite desktop data. The managed Python runtime and inference acceleration libraries are shared automatically to avoid multi-gigabyte duplicate downloads. Existing local GGUF models can be registered in place without copying via `modx model register <model_path>`. See [Data Directories & Cleanup](./support/data-and-cleanup.md).

## Getting Started & Environments

### What should I do after first launch?

1. Open **Model Center** to download a chat model or import an existing local model.
2. Load the model, then open **Agent → Chat** to send your first message.
3. For training, data processing, image generation, or speech, install the required runtime in **Settings → System** first. See [Quick Start](./getting-started/quick-start.md).

### Which features require installing a runtime in Settings?

| Feature | Environment Requirement |
|---------|------------------------|
| Text Chat (llama.cpp) | **Not required** |
| Text Chat (HF Transformers) | **Requires** CPU or GPU runtime |
| Multimodal Chat | **Not required** (uses llama.cpp) |
| Embedding / Rerank Models | **Requires** CPU or GPU runtime |
| SD Image & Video Generation | **Requires** CPU or GPU runtime |
| TTS Speech Synthesis | **Requires** CPU or GPU runtime (GPU recommended) |
| STT Speech to Text | **Requires** CPU or GPU runtime (GPU recommended) |
| Model Training | **Requires** CPU or GPU runtime (GPU recommended) |
| Agent (Browser / Web Tools) | **Requires** "Full" or "Agent" capability |
| Audio to Text | **Requires** CPU or GPU runtime (GPU recommended) |

### Should I choose the CPU or GPU runtime?

- **With an NVIDIA GPU**: Choose GPU (driver version 560 or newer required) for significantly faster inference and training.
- **Without a dedicated GPU (or driver < 560)**: Choose CPU; most core features work normally.

### What is the difference between Full / Agent / Code Analysis / Voice Synthesis capabilities?

| Capability | Included Components | Best For |
|------------|---------------------|----------|
| Full | Training, agent tools, code analysis, and TTS dependencies | Users who need all features |
| Code Analysis | Source code parsing dependencies | Users running CODE repository workflows |
| Agent | Core libraries + browser runtime | Users needing agent web and browser tools |
| Voice Synthesis | Core libraries + TTS dependencies | Users needing speech synthesis only |

## Models & Inference

### How many models can be loaded simultaneously?

- **Same category**: At most one base model per category.
- **Different categories**: Chat, Decision, Embedding, Rerank, SD, TTS, and STT models can be loaded at the same time.
- **Mutual exclusion**: Chat and Multimodal models cannot be loaded simultaneously.

### What is the difference between HF Transformers and GGUF models?

| Aspect | GGUF (llama.cpp) | HF Transformers |
|--------|-------------------|-----------------|
| Environment | No installation needed | Requires runtime installation |
| Inference Speed | Fast | Depends on hardware |
| Precision Control | Fixed quantization levels | Flexible float16 / float32 |
| Multimodal | Supported | Not supported (text only) |

### How can other applications call my loaded model?

Once a model is loaded, ModxAI Studio exposes an OpenAI-compatible HTTP API (`/v1/chat/completions`) accessible to other devices and apps on the same LAN. See [LAN Inference Service](./features/models/overview.md#lan-inference-service).

### Can a multimodal model use a knowledge base (RAG)?

No. RAG retrieval is unavailable in multimodal mode; switch to a text-only chat model for knowledge base Q&A.

## Agents & MCP

### What are the prerequisites for the agent, and what model size works best?

1. Select a local, online, or LAN model for the main role in **Agent Workbench**; see [Role Configuration](./features/agent/roles.md).
2. Prefer models strong in instruction following and tool calling that fit your RAM/VRAM rather than judging by parameter count alone; see [Model Requirements](./features/agent/overview.md#model-requirements).
3. Install the "Full" or "Agent" runtime in **Settings** if you need web search or browser tools.

<a id="web-search-still-looks-like-the-old-engine"></a>

### What if agent web search or browser tools are unavailable?

Verify network/proxy settings and confirm the Agent runtime is installed. See [Troubleshooting - Agent Browser or Web Search Tools](./support/troubleshooting.md#agent-browser-or-web-search-tools-are-unavailable).

### What if the agent asks a clarifying question mid-run and I don't want to answer?

Starting in 1.2.2, click the close button, press `Esc`, or click **Cancel** on a **Decision Needed** dialog. It is marked **Declined**, and the agent adapts its next steps without blocking the session.

### Is agent data secure?

Review workspace boundaries, tool permissions, and approval rules before running tasks. Online models and web tools send task content to external services; verify their terms before processing sensitive data and keep manual approval on for critical file edits.

### Does Revoke Authorization remove access at the MCP provider?

No. It clears local credentials and disconnects while keeping your configuration and tool selections. Remove authorization in the provider's account settings to revoke remote access; see [Remove authorization](./features/mcp/connect.md#remove-authorization).

## Data Processing & Model Training

### Do data tasks run in the background, and can they resume after interruption?

Yes, processing runs in the background so switching pages does not interrupt progress. SFT and RAG text/code pipelines support resuming by unchecking completed steps while keeping prior outputs intact. Audio transcription cannot resume mid-run and restarts from the beginning; see [Audio to Text](./features/dataset/audio2text.md).

### What are structured data input and Chain of Thought (CoT) mode?

- **Structured data input**: Selecting **JSON** in SFT or RAG maps fixed-field JSON/JSONL records directly without running the unstructured cleaning pipeline.
- **Chain of Thought (CoT)**: Injects reasoning prompts so the model outputs step-by-step reasoning in generated samples.

### What is the difference between `sft_chatml`, `pretrain`, and `dpo` export formats?

| Format | Sample Structure | Use Case |
|--------|------------------|----------|
| `sft_chatml` | system / user / assistant turns | SFT fine-tuning |
| `pretrain` | Text corpus | Pretraining or continued pretraining after tokenization |
| `dpo` | prompt / chosen / rejected preference pairs | Exporting preference pairs (Training UI does not support DPO yet) |

Prefer `train/final_dataset.jsonl` for SFT and pretraining; see [SFT Data Generation](./features/dataset/sft.md).

### What hardware is needed for training, and what goes into "Training Model Directory"?

- **Hardware**: RAM and VRAM requirements depend on model size, sequence length, batch size, optimizer, and LoRA settings. Validate on a small dataset first and reduce batch size or sequence length if memory is tight; see [Training Preparation](./features/training/prepare.md).
- **Training Model Directory**: Select a complete local Hugging Face model directory (config, Safetensors or PyTorch weights, and tokenizer). GGUF inference models cannot be used here.
- **Resume training**: Set **Resume Training Checkpoint Path** to the last saved checkpoint directory.

### Which benchmarks are supported, and can I test with my own questions?

Model Evaluation includes four fixed benchmarks: IFEval, MMLU-Pro, GSM8K, and HellaSwag. To test responses against your own prompts, use [Model Testing](./features/training/test.md); see [Model Evaluation](./features/training/evaluate.md) for benchmark details.

## Image Generation & Speech Synthesis

### Recommended SD settings by VRAM

| VRAM | Recommended Settings |
|------|----------------------|
| 4 GB | 512×512, 20–30 steps |
| 8 GB | 768×768, 30–50 steps |
| 12 GB+ | 1024×1024, 50+ steps |

For stalled jobs or quality issues, see [Troubleshooting - SD Image or Video Generation](./support/troubleshooting.md#sd-image-or-video-generation-freezes-or-has-poor-quality).

### Which languages does TTS support?

The current release includes built-in support for Chinese and English. Other languages require extra dependencies and are not bundled yet.

## Data Security, Cleanup & Support

### Can I recover my chats and local data after switching machines or reinstalling the OS?

Yes, as long as you configure a self-held recovery key beforehand. ModxAI encrypts local databases and binds them to the current device environment by default, so copying the data directory to a new machine or after an OS reinstall triggers locked protection:

- **Back up beforehand**: On desktop, generate your 7-group recovery key under **Settings → Security → Data Recovery** and store it offline (supports exporting `.modxai-recovery.txt` and read-only verification). On CLI, run `modx setup --generate-recovery-key`. Desktop and CLI databases are independent and must be backed up separately.
- **Unlock on the new machine**: Place your original data directory in the corresponding default path on the new device, then enter your recovery key on the desktop **Local Database Locked** screen or run `modx setup --unlock-recovery` in the CLI to rebind it. See [Security Settings](./features/settings/overview.md#security-settings), [CLI Command Reference](./features/cli/commands.md), and [Troubleshooting](./support/troubleshooting.md#local-database-lock-and-recovery).

- Storage paths and full uninstall cleanup: [Data Directories & Cleanup](./support/data-and-cleanup.md)
- Symptom-based error fixes: [Troubleshooting](./support/troubleshooting.md)
- **In-app feedback**: Settings → Help & Feedback → Submit Feedback
- **Support email**: `support@modyu.tech`
