# Training & Export

> v1.2.2
> 2026-12

Once decision data is ready, train a dedicated decision model via **Decision Fine-Tuning** under **Self-Improvement → Training**, then merge and export it as a ready-to-load GGUF model file.

## Prerequisites

1. **Training Runtime Environment**: Install an environment with training components under [Settings → System](../settings/environment.md) (if you see a prompt after upgrading to 1.2.2 that the runtime version has changed, click **Update** first).
2. **Local Qwen3.5 Base Model Directory**: Download a complete local Hugging Face **Qwen3.5** model directory (weights, config files, and tokenizer). Single `.gguf` inference files and non-Qwen3.5 architectures are not supported here.
3. **Train & Eval Splits**: The `train` and `eval` JSONL files produced in [Preparing Decision Data](./data.md), plus an empty output folder for training checkpoints.

## Step 1: Start Decision Fine-Tuning

1. Open **Self-Improvement → Training → Prepare** and select **New Task**.
2. Set Training Type to **Decision Fine-Tuning**, then choose a parameter template and compute device.
3. Click **Training Parameters** and specify your training file, local Qwen3.5 base model directory, and output directory. Supplying your `eval` validation file is recommended; if left blank, ModxAI automatically holds out 12% of the training set for post-training confidence calibration.
4. Click **Apply** to save parameters, then click **Start**.

The view switches automatically to **Monitor** to display live training and validation loss curves. Because Decision Fine-Tuning targets structured classification and scoring using lightweight LoRA adapters, datasets of up to a few thousand examples typically finish rapidly.

### Default Hyperparameter Reference

The default template works well for most workloads; if GPU memory is tight, lower **Batch Size** first:

| Parameter | Default | Description |
| --- | --- | --- |
| **Use LoRA** | Enabled (locked) | Decision Fine-Tuning always uses parameter-efficient LoRA adapters |
| **4-bit QLoRA** | Off | Available on NVIDIA CUDA setups with 4-bit quantization libraries installed to reduce VRAM further |
| **LoRA r / alpha** | `16` / `16` | Low-rank dimension and scaling factor |
| **Backbone LR / Head LR** | `2e-4` / `3e-4` | Separate learning rates for the base transformer backbone and decision output head |
| **Epochs** | `3` | Full passes over the training split |
| **Batch Size / Grad Accum** | `4` / `2` | Lower batch size to `2` or `1` when memory is constrained |
| **Max Sequence Length** | `2048` | Maximum token length per sample |

## Step 2: Merge and Export to GGUF

After training finishes, merge the fine-tuned weights and export a complete GGUF file before loading (decision models do not support standalone LoRA adapter export).

1. Open **Self-Improvement → Training → Quantize** and select your completed **Decision Fine-Tuning** task. ModxAI pre-selects the latest confidence-calibrated checkpoint automatically.
2. Choose an export precision preset:
   - **Recommended Precision** (`Q8_0`): Preserves judgment accuracy closest to training checkpoints; recommended for most machines.
   - **Lightweight Mode** (`Q4_K_M`): Smaller footprint and lower memory usage for memory-constrained devices.
3. Enable **Auto-register** (recommended): Once exported and integrity-checked, the model registers automatically under **Model Center → Decision Models** without manual import.
4. Confirm the output directory (ensure sufficient temporary disk space for weight merging) and start export. Temporary merge artifacts are cleaned up automatically upon completion.

Next: [Decision Evaluation & Release Gate](./evaluation.md)
