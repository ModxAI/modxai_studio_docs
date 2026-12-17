# Frequently Asked Questions

> v1.2.2
> 2026-12

This page summarizes common questions and solutions encountered while using ModxAI.

---

## Platforms & CLI

### Can I use ModxAI on Mac?

Yes. ModxAI 1.2.2 provides **ModxAI CLI** (`modx`), a standalone command-line tool for **Mac (M-series)** that supports interactive terminal chat as well as direct invocation from automation scripts and external agents. Open Terminal and run:

```sh
curl -fsSL https://releases.modxai.net/cli/install.sh | sh
```

Add `~/.local/bin` to your `PATH` when prompted. Run `modx update` to upgrade, or re-run the installer with `-s -- --uninstall` to remove program files while preserving local sessions and settings. The macOS desktop app is coming soon. See [ModxAI CLI Overview](./features/cli/overview.md).

### Are Intel Macs supported? What about Linux and Windows CLIs?

Intel Macs are not supported; the macOS CLI currently supports Apple Silicon (M-series chips) only. Version 1.2.2 ships the Windows desktop app (Windows 10/11 64-bit) and the macOS CLI; the macOS desktop app, Linux ARM64 desktop and CLI builds, and the Windows CLI are in final pre-release testing.

### Do the CLI and desktop app share data?

Chat sessions, local databases, presets, and API credentials are isolated so CLI runs never overwrite desktop state. However, the managed Python runtime and inference acceleration libraries are shared automatically to avoid multi-gigabyte duplicate downloads. Existing GGUF model files on disk can also be shared directly in place via `modx model register <model_path>` without copying files.

---

## Quick Start

### What should I do after first launch?

1. Open **Model Center** and download a chat model from **Download**, or import a local model on the model page.
2. Load the model, then open **Agent → Chat** and send your first message.
3. For training, data processing, and other features, install the required environment in **Settings → System** first. See [Quick Start](./getting-started/quick-start.md) for the full workflow.

### Which features require environment installation in Settings?

| Feature | Environment Requirement |
|---------|------------------------|
| Text Chat (llama.cpp) | **Not required** |
| Text Chat (HF Transformers) | **Requires** CPU or GPU environment |
| Multimodal Chat | **Not required** (uses llama.cpp) |
| Embedding / Rerank Models | **Requires** CPU or GPU environment |
| SD Image Generation | **Requires** CPU or GPU environment |
| TTS Speech Synthesis | **Requires** CPU or GPU environment (GPU recommended) |
| STT Speech to Text | **Requires** CPU or GPU environment (GPU recommended) |
| Model Training | **Requires** CPU or GPU environment (GPU recommended) |
| Agent (Browser/Web Tools) | **Requires** "Full" or "Agent" capability installation |
| Audio to Text | **Requires** CPU or GPU environment (GPU recommended) |

---

## Model Management

### Model downloads are very slow. What can I do?

- **Switch download source**: Use ModelScope for users in China, and Hugging Face for overseas users.
- **Check network**: Ensure a stable internet connection.
- **Batch download**: For large models, download quantized versions in parts first.

### Imported model is not showing up?

- Click the **Refresh button** to update the model list.
- Check the file format:
  - Chat models: `.gguf` or `.bin`, or an HF model directory containing `.safetensors` files.
  - Multimodal models: `.gguf` or `.bin`.
  - Embedding/Rerank models: `.safetensors` (import the directory)

### Model failed to load?

Common causes and solutions:

| Cause | Solution |
|-------|----------|
| Insufficient memory | Close other applications, or choose a smaller quantized version (Q2_K, Q3_K_S). |
| Environment not installed | Embedding/Rerank/SD models require environment installation in **Settings** first. |
| Corrupted file | Re-download the model file. |
| Unsupported format | Ensure the file format meets requirements. |

### LoRA is incompatible?

LoRA must match the base model architecture. Ensure:
- The LoRA was trained for that specific base model.
- The LoRA format is correct (chat models use `.gguf` format LoRA).

### How many models can be loaded at the same time?

- **Same category**: Only one base model can be loaded per category.
- **Different categories**: Chat, Decision, Embedding, Rerank, SD, TTS, and STT models can be loaded simultaneously.
- **Special restriction**: Chat and Multimodal models cannot be loaded at the same time.

### What is the difference between HF Transformers and GGUF models?

| Aspect | GGUF (llama.cpp) | HF Transformers |
|--------|-------------------|-----------------|
| Environment | No installation needed | Environment must be installed |
| Inference Speed | Fast | Depends on hardware |
| Precision Control | Fixed quantization levels | Flexible float16/32 selection |
| Multimodal | Supported | Not supported (text only) |


### How can other applications call my loaded model?

Once a model is loaded, ModxAI Studio automatically provides an OpenAI-compatible HTTP API (`/v1/chat/completions`). Other devices or applications on the same local network can call it directly. See [Model Library - LAN Inference Service](./features/models/overview.md#lan-inference-service).

### Can a multimodal model use a knowledge base (RAG)?

No. RAG retrieval is unavailable in multimodal dialogue mode. For knowledge base Q&A, switch to a text-only chat model.

---

## Agent

### What are the prerequisites for the agent?

1. Open the **Agent Workbench** and select a model for the main role in session settings. You can use a local, online, or LAN model; see [Role Configuration](./features/agent/roles.md).
2. Install the "Full" or "Agent" environment in **Settings** if you need browser or web search tools.
3. Create a session, enter your task, and send it.

### What model size is suitable for the agent?

Prefer a model with good instruction-following and tool-calling capabilities that fits your RAM and VRAM. Check a simple task first rather than choosing by parameter count alone. See [Model Requirements](./features/agent/overview.md#model-requirements).

### What can the agent do?

- Search the internet automatically for information.
- Browse and extract web page content.
- Read and write local files.
- Execute terminal commands.
- Manage task lists and track progress.
- Remember preferences.

<a id="web-search-still-looks-like-the-old-engine"></a>

### What if web search is unavailable?

Check the network and proxy, then confirm that the Agent environment is installed in **Settings → System → Environment Configuration**. Use **Reinstall** if needed. Also check the selected search source in [Advanced Settings](./features/agent/advanced-settings.md).

### What if the agent asks a clarifying question mid-run and I don't want to answer?

Starting in 1.2.2, when a **Decision Needed** question dialog appears, click the close button, press `Esc`, or click **Cancel** to decline the question. The prompt is marked **Declined**, and the agent adjusts its next steps automatically without stalling the conversation.

### Is agent data secure?

Review the workspace, tool permissions, and approval settings before using the agent. Online models and network tools may send task content to the relevant services; check their terms before using sensitive data. Keep manual approval enabled for important file operations and review the results.

---

## AI Chat

### Chat is not responding?

1. Confirm the model is loaded successfully (status shows "Loaded").
2. Open **Model Center** and check CPU, memory, and VRAM usage at the top right.
3. Try starting a new conversation.

### AI reply is empty or shows "Model did not return a valid response"?

Suggestions:
- Rephrase your question for clarity.
- Check if inference parameters are reasonable (temperature should not be too high).
- Confirm the model file is intact.

### Multimodal chat attachment button is not showing?

You must load a **multimodal model** to use image-text chat. Standard chat models do not support image input.

### RAG inference prompt says it's unavailable?

Before using RAG:
1. First create a RAG knowledge base in the **Data Processing** module.
2. Select the knowledge base in inference parameters.
3. It is recommended to load both embedding and reranking models, but be mindful of resource usage.

### Image format limitations?

- **Supported**: JPG, PNG
- **Not supported**: GIF, BMP, WebP, etc.

---

## Data Processing

### Can I switch pages during processing?

Yes. Processing tasks run in the background; switching pages does not affect progress. Check status under "Progress Monitor" when you return.

### AI node processing is very slow. What can I do?

AI nodes require model inference; speed depends on hardware:
- Use a smaller model for processing.
- Ensure GPU is available for acceleration.
- Test with a small amount of data first.

### How do I resume from a checkpoint?

These steps apply to SFT and RAG text and code workflows:

1. Uncheck completed steps.
2. Keep the steps that need re-execution checked.
3. Ensure the output data of preceding steps exists.

Audio transcription cannot resume from its interruption point. Starting again retranscribes from the beginning and may overwrite results with matching names. Check the input and output folders as described in [Audio to Text](./features/dataset/audio2text.md).

### What is structured data input?

In SFT or RAG data processing, selecting "JSON" as the file type enters structured data mode. Ideal for JSON/JSONL data with fixed fields (e.g., news, business records), allowing direct field mapping to standard formats without going through the unstructured cleaning pipeline.

### What is the difference between sft_chatml / pretrain / dpo export formats?

| Format | Sample Content | Use Case |
|--------|--------|----------|
| sft_chatml | system/user/assistant dialogue format | SFT fine-tuning |
| pretrain | Text corpus | Pretraining or continued pretraining after tokenization |
| dpo | prompt/chosen/rejected preference pairs | Exporting preference samples; the current Training page does not support DPO |

For unstructured text and code, choose **Export Format** in the AI synthesis step. For structured JSON, choose **Training Format** on the page. For SFT and pretraining, prefer the exported `train/final_dataset.jsonl` for training; do not treat raw sample files as tokenized training files. See [SFT Data Processing](./features/dataset/sft.md) for output files and their uses.

### What is Chain of Thought (CoT) mode?

When enabled, the system automatically injects reasoning prompts to guide the model to output its thought process. Suitable for data that requires reasoning steps to be preserved.

---

## Model Training

### What configuration is needed for training?

RAM and VRAM requirements depend on the model, sequence length, batch size, optimizer, and use of LoRA, not only the parameter count. Choose an available device and matching environment, then check the workflow with a small dataset. If memory is insufficient, try a smaller batch size or sequence length. See [Training Preparation](./features/training/prepare.md).

### What should I fill in "Training Model Directory"?

Select a complete local **Hugging Face model directory** containing the configuration, weights, and usable tokenizer files. Supported weights may use Safetensors or PyTorch format; the file does not have to be named `model.safetensors`. GGUF inference models cannot be used here.

### Which benchmarks are supported? Can I use my own questions?

The evaluation page offers four fixed benchmarks: IFEval, MMLU-Pro, GSM8K, and HellaSwag. It has no custom sample-file input. Use [Model Testing](./features/training/test.md) to check answers to your own questions. See [Model Evaluation](./features/training/evaluate.md) for benchmark preparation and scoring.

### How to resume training after interruption?

On the training preparation page, set "Resume Training Checkpoint Path" to the last saved checkpoint directory.

---

## SD Image Generation

### The generate button does nothing?

Check:
1. Whether an SD model is loaded.
2. Whether the prompt is empty.
3. Whether there is an ongoing generation task.

### Unsatisfactory generation quality?

Try the following adjustments:
- Increase sampling steps (recommended 30-50).
- Adjust CFG scale (recommended 7-12).
- Use more detailed prompts.
- Add negative prompts to exclude unwanted elements.

### Image-to-image result differs too much from the original?

Lower the **Denoising Strength** parameter, recommended range 0.3-0.6.

### Video generation fails or freezes?

- Reduce the number of frames (recommended 20-40 frames).
- Lower the resolution (recommended 512x512).
- Check available VRAM.

### Resource Usage Recommendations

| VRAM | Recommended Settings |
|------|---------------------|
| 4GB | 512x512, steps 20-30 |
| 8GB | 768x768, steps 30-50 |
| 12GB+ | 1024x1024, steps 50+ |

---

## TTS Speech Synthesis

### TTS function is unavailable?

Check the following:
1. Whether the environment has been installed in Settings.
2. Whether the status was refreshed after installation.
3. Whether TTS capability shows as available.
4. Whether a TTS model is loaded.

### TTS dependency installation is very slow?

- The misaki library installs from PyPI's official source; network speeds in China may be slow.
- Keep the network stable during installation.
- If it times out, retry by reinstalling the environment.

### TTS capability shows as unavailable?

- The spaCy model required by TTS is downloaded asynchronously and may be delayed by tens of seconds to minutes.
- After the main environment is installed, wait a moment and refresh the environment status.
- If still unavailable, try restarting the application or repairing the installation.

### Generated speech sounds unnatural?

- Check the input text for grammatical errors.
- Try different voice presets.
- Adjust the speech speed parameter.
- Ensure the language setting matches the text content.

### Does TTS only support Chinese and English?

Yes. The current version only supports Chinese and English. Other languages like Japanese require additional dependency libraries that are not currently bundled.

### TTS inference fails?

- Some AMD CPUs may have compatibility issues.
- An NVIDIA GPU environment is recommended.
- Check if the model is loaded correctly.

---

## Environment Configuration

### I closed the first-run environment guide. Where do I install it later?

Open **Settings → System → Environment Configuration**. You can choose Full, Agent, or Speech. If an environment is already installed, use **Reinstall**.

### Environment installation failed?

Common solutions:
- **Switch mirror source**: Users in China should select Alibaba Cloud or Tencent Cloud.
- **Check disk space**: Check the [space requirements](./features/settings/environment.md#storage-location-and-space-requirements) for the environment you selected.
- **Check network**: Ensure access to the download source.
- **Retry installation**: Click the "Retry" or "Reinstall" button.

### Why am I prompted to "Upgrade Environment" or recommended CPU after updating to 1.2.2?

Version 1.2.2 updates Python runtime dependencies. Existing users can open **Settings → System** and click **Upgrade Environment** once to update packages and clean up legacy dependencies automatically (on CLI, run `modx setup --upgrade-env`). In addition, if an NVIDIA GPU driver older than version 560 is detected, ModxAI recommends the CPU runtime automatically to avoid compatibility issues; update your NVIDIA driver to 560 or newer before installing the GPU training runtime.

### Which environment should I choose: CPU or GPU?

- **With NVIDIA GPU**: Choose GPU environment for significantly faster inference and training.
- **Without dedicated GPU**: Choose CPU environment; most features will still work.

### What is the difference between All / Agent / Code Analysis / TTS installation capabilities?

| Capability | Contents | Use Case |
|------------|----------|----------|
| Full | Dependencies for training, agent tools, code analysis, and TTS | Users who need all features |
| Code Analysis | Code parsing resources | Users of the CODE workspace |
| Agent | Core libraries + browser environment | Users who only need agent web and web tools |
| Voice Synthesis | Core libraries + TTS dependencies | Users who only need speech synthesis |

### Agent browser tools don't work?

"Full" or "Agent" installation capability is required. When only "Voice Synthesis" is installed, the agent's browser and web tools are unavailable.

### TTS still unavailable after installation?

In "Full" mode, TTS dependencies are downloaded asynchronously. After completion, wait and refresh the environment status. If the async download fails, switch to "Voice Synthesis" mode for an independent reinstall (synchronous download).

### Do I need to restart after environment installation?

No further restart is needed once installation shows as successful. If the app asks you to restart to finish switching environments, quit and reopen it, then refresh the environment status.

---

## MCP External Tools

### Why can the agent not use a connected MCP service?

Connecting only establishes the service connection. Enable tools for the main or delegated role and select the required MCP tools. Delegated roles are also limited by the main role’s selected tools. Your account needs access to the target resource. See [Select role tools](./features/mcp/agent-tools.md#select-role-tools).

### Does Revoke Authorization remove access at the provider?

No. It removes local authorization and disconnects the service while keeping configuration and tool selections. Remove authorization in the provider’s account settings to revoke that access too. See [Remove authorization](./features/mcp/connect.md#remove-authorization).

### What should I check when an MCP connection fails?

Click the service card and read the error in details first. For a local program, check the executable and directory on the backend computer. For a remote service, check the MCP URL, network, and authentication. A successful connection test does not prove business tool calls will succeed. See [Management and Troubleshooting](./features/mcp/manage.md).

---

## Other Questions

### Where is data stored?

- **Model files**: Saved in the directory you specified.
- **Chat history**: Stored in the application's local database.
- **Generated images**: Default to the system temp directory; save location can be specified in parameters.

> Uninstalling the application does not delete the local database or model files.

### How to completely clear data?

Manual deletion is required:
- Model file directory.
- Application data directory (`C:\Users\<username>\AppData\Local\ModxAI`).

### How to provide feedback?

- **In-app feedback**: Settings -> Help & Feedback -> Submit Feedback
- **Email**: support@modyu.tech

---

## Contact Support

If the above did not resolve your issue:

- **Email**: support@modyu.tech
- **Docs**: This help center
- **In-app**: Settings -> Submit Feedback
