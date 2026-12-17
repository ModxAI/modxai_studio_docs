# Troubleshooting

> v1.2.2
> 2026-12

This guide organizes symptom-based fixes for ModxAI Studio and ModxAI CLI. For general concepts and feature comparisons, see the [FAQ](../faq.md).

## Environment & GPU Driver Issues

### Prompted to "Upgrade Environment" or Recommended CPU After Updating to 1.2.2

- **Upgrade the runtime**: Version 1.2.2 updates Python runtime dependencies. On desktop, open **Settings → System** and click **Upgrade Environment** to update packages and clean up legacy dependencies automatically. On CLI, run `modx setup --upgrade-env`.
- **Outdated NVIDIA driver**: If an NVIDIA driver older than version 560 is detected, ModxAI recommends the CPU runtime automatically to avoid compatibility errors. Update your NVIDIA driver to 560 or newer before installing the GPU training runtime.

### Environment Installation Fails or Times Out

1. **Switch mirror source**: Users in China can select Alibaba Cloud or Tencent Cloud in **Settings → System → Environment Configuration**.
2. **Verify disk space**: Confirm your drive meets the [space requirements](../features/settings/environment.md#storage-location-and-space-requirements) for the selected capability.
3. **Reinstall or add capabilities**: Click **Reinstall** in **Environment Configuration**. If you closed the first-run guide, you can also select Full, Agent, Code Analysis, or Speech here.
4. **Restart when prompted**: No restart is needed once installation succeeds. If the app explicitly prompts you to restart to finish switching environments, quit and reopen it, then refresh the status.

### Agent Browser or Web Search Tools Are Unavailable

1. Check your internet connection and proxy settings.
2. Open **Settings → System → Environment Configuration** and confirm **Full** or **Agent** capability is installed (**Voice Synthesis** alone does not include browser or web tools). Click **Reinstall** if needed.
3. Check the active search source in [Advanced Settings](../features/agent/advanced-settings.md).

## Model Loading & Inference Issues

### Model Downloads Are Slow or Stall

- Switch the download source to ModelScope in China or Hugging Face overseas.
- Keep your network stable; for large models, start with a smaller quantized variant (such as Q4) to verify your setup.

### Imported Model Does Not Appear

1. Click **Refresh** on the model list.
2. Verify the format and import target:
   - **Chat models**: `.gguf`, `.bin`, or a Hugging Face model directory containing `.safetensors`.
   - **Multimodal models**: `.gguf` or `.bin`.
   - **Embedding / Rerank models**: a model directory containing `.safetensors` (import the directory, not a single file).

### Model Fails to Load

| Likely Cause | Resolution |
|--------------|------------|
| Insufficient RAM or VRAM | Close other memory-heavy apps, or choose a smaller quantization (such as Q2_K or Q3_K_S) |
| Missing runtime environment | Embedding, Rerank, SD, TTS, STT, and HF Transformers models require installing the runtime in **Settings → System** first |
| Corrupted file | Remove the incomplete file and re-download |
| Format or LoRA mismatch | Verify the model format is supported; chat LoRA adapters must be `.gguf` and match the base model architecture |

### Chat Does Not Respond or Returns Empty

1. Confirm the model status shows **Loaded**.
2. Check CPU, RAM, and VRAM usage at the top right of **Model Center** for resource exhaustion.
3. Lower sampling temperature, rephrase the prompt, or start a new conversation; verify the model file is intact if the issue persists.

### Multimodal Attachment Button Missing or RAG Unavailable

- **Missing image attachment button**: Load a **multimodal model** (standard text chat models do not accept image input). Supported image formats are JPG and PNG only (GIF, BMP, and WebP are not supported).
- **RAG unavailable**: Create a knowledge base under **Data Processing** first, then select it in inference parameters. Loading both embedding and reranking models is recommended. RAG is unavailable in multimodal mode; switch back to a text-only chat model.

## Image, Video & TTS Issues

### SD Image or Video Generation Freezes or Has Poor Quality

- **Generate button does nothing**: Verify an SD model is loaded, the prompt is not empty, and no other generation job is running.
- **Video generation fails or stalls**: Lower frame count (recommended 20–40 frames), reduce resolution (recommended 512×512), and check available VRAM.
- **Quality or img2img drift**: Increase sampling steps (30–50), tune CFG scale (7–12), and add negative prompts. For img2img that diverges too far from the source, lower **Denoising Strength** to 0.3–0.6.

### TTS Is Unavailable, Slow to Install, or Fails at Inference

1. Confirm the speech capability is installed in **Settings**, refresh the status, and verify a TTS model is loaded.
2. Under **Full** mode, the spaCy model required by TTS downloads asynchronously and can take seconds to minutes. If it fails, switch to **Voice Synthesis** mode for a synchronous reinstall.
3. The `misaki` package installs from PyPI; keep the network stable and retry if it times out.
4. Some AMD CPUs may encounter compatibility issues during TTS inference; an NVIDIA GPU environment is recommended.

## MCP External Tools

### MCP Service Is Connected, but the Agent Cannot Use It

Connecting only establishes the transport channel. Enable tools in the main or delegated role configuration and select the specific MCP tools (delegated roles are bounded by the main role's tool list), and ensure your account has permission on the target resource. See [Select role tools](../features/mcp/agent-tools.md#select-role-tools).

### MCP Connection Fails

Click the service card to inspect the error details. For local programs, check the executable path and working directory on the backend host. For remote services, check the MCP URL, network access, and authentication. See [Management and Troubleshooting](../features/mcp/manage.md).

## ModxAI CLI Issues

### `modx exec` Exits with Code `2`

Non-interactive invocations exit with code `2` if the license has not been accepted yet. Run once in Terminal:

```sh
modx setup --accept-license
```

### Corrupted Installation or Command Won't Start

Repair the installation while keeping local sessions and settings:

```sh
modx update --recover-install --preserve-data
```

To inspect engine startup or inference errors, check the engine log file:

```sh
~/Library/Application Support/ModxAI-CLI/logs/engine.log
```

## Contact Support

If the steps above do not resolve your issue, contact us with the exact error message and reproduction steps:

- **In-app feedback**: Settings → Help & Feedback → Submit Feedback
- **Support email**: `support@modyu.tech`
