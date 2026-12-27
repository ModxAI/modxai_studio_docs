# Introduction

## What is ModxAI?

ModxAI brings model management, chat, agents, content generation, data processing, and model fine-tuning into one local-first workflow, available as the **ModxAI Studio** desktop app and the standalone **ModxAI CLI** (`modx`). You can run local models directly or connect LAN and online model services in supported features.

Local-model inference runs on your machine. Online models, web tools, and external messaging channels may send task content to their respective providers. Check their configuration, data scope, and charges first. Results depend on the model, tools, task complexity, and available hardware resources.

## Core Features

- **[Agent](../features/agent/overview.md)**: Configure roles, tools, and a workspace for multi-step tasks. Review progress, to-dos, and file changes.
- **[AI Chat](../features/chat/overview.md)**: Talk to models, use images or knowledge-base material where supported, and bookmark conversations.
- **[RSI](../features/rsi/overview.md)**: Iterate prompts or Skills against evaluation tasks, inspect each round, and choose a version to save.
- **[Model Center](../features/models/overview.md)**: Download, import, and load chat, decision, multimodal, embedding, reranking, image, and speech models. Formats and environments vary by model category.
- **[Image & Video Generation](../features/sdchat/overview.md)**: Use suitable models for text-to-image, image-to-image, or video generation.
- **[Speech Synthesis](../features/tts/overview.md)**: Generate audio with a selected speech model. Languages, voices, and reference-audio support depend on the model.
- **[Data Processing](../features/dataset/overview.md)**: Process text, code, and other material into training data or knowledge bases, or [transcribe audio](../features/dataset/audio2text.md).
- **[Model Training](../features/training/prepare.md)**: Prepare data and models, run LoRA training, monitor progress, test or evaluate results, and export as needed.
- **[Decision Models](../features/decision/overview.md)**: Train and run lightweight local models dedicated to Yes/No, Single Choice, and Score judgments alongside chat LLMs.
- **[Memory Management](../features/memory/overview.md)**: Organize agent memories and bookmarks, then export them for training or knowledge-base use.
- **[Scheduled Tasks](../features/scheduler/overview.md)**: Schedule tasks, pass results to downstream tasks, and review run history.
- **[External Access](../features/gateway/overview.md)**: Connect supported messaging channels or let external applications call the agent through the gateway.
- **[ModxAI CLI](../features/cli/overview.md)**: Standalone command-line tool supporting interactive terminal chat, script automation, and external agent integration.

## Environment and Hardware Preparation

See the [download page](https://www.modxai.net/en/download) and [ModxAI CLI Overview & Installation](../features/cli/overview.md) for desktop installers and platform-specific CLI setup instructions. Loading one model successfully does not guarantee that every feature will run smoothly on the same hardware configuration.

- Local inference needs enough RAM or VRAM for model files, context, and runtime use.
- Image, video, and training tasks generally need more resources than short text inference. Validate your setup with a small task first.
- Models, datasets, checkpoints, and generated files all need storage. Check the target disk before downloading or training.
- Prepare required environments in **Settings → System**. You still need to select and load the model in the relevant feature.
- Check CPU, memory, and VRAM use at the top right of **Model Center**.

See [Environment Setup](../features/settings/environment.md) and [Loading Models](../features/models/overview.md) for feature-specific requirements.

Open the **Model Center**, **Self Improvement**, or **More** submenu and select a pin beside an entry. Pinned items appear below **More**, where you can drag them into order. Select the pin again in its original submenu to remove the shortcut.

## Where to Start

- First time using the desktop app: [Quick Start](./quick-start.md).
- Using the command-line tool (CLI): [ModxAI CLI Overview & Installation](../features/cli/overview.md).
- Have the model carry out a task: [Agent Overview](../features/agent/overview.md).
- Improve results over repeated task evaluations: [RSI Overview](../features/rsi/overview.md).
- Resolve setup or runtime problems: [Troubleshooting](../support/troubleshooting.md) · [Data Directories & Cleanup](../support/data-and-cleanup.md) · [FAQ](../faq.md).

Applies to: ModxAI 1.2.2.

Guide updated: 2026-12-27.
