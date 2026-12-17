# 简介

## ModxAI Studio 是什么？

ModxAI Studio 将模型管理、聊天、智能体、内容生成、数据处理和 LoRA 训练放在一个桌面应用中。你可以运行本地模型，也可以在支持的功能中配置在线模型服务。

使用本地模型时，推理在本机进行。在线模型、网页工具和外部频道可能向对应服务发送任务内容，应先检查配置、数据范围和服务商费用。任务效果取决于模型能力、工具、任务复杂度与可用资源。

## 核心功能

- **[智能体](../features/agent/overview.md)**：配置角色、工具和工作区，让模型执行多步任务，并查看进度、待办和文件变更。
- **[AI 对话](../features/chat/overview.md)**：与模型交流，按模型能力使用图片或知识库资料，并收藏需要保留的对话。
- **[RSI](../features/rsi/overview.md)**：围绕评测任务迭代提示词或 Skill，检查逐轮结果，再选择保存的版本。
- **[模型中心](../features/models/overview.md)**：下载、导入和加载聊天、多模态、向量、重排、图像、语音等模型。不同类别需要的格式和环境不同。
- **[图像与视频生成](../features/sdchat/overview.md)**：使用相应模型进行文生图、图生图或视频生成。
- **[语音合成](../features/tts/overview.md)**：用所选语音模型生成音频。支持的语言、音色和参考音频能力由模型决定。
- **[数据处理](../features/dataset/overview.md)**：处理文本、代码等资料，生成训练数据或知识库；也可[转录音频](../features/dataset/audio2text.md)。
- **[模型训练](../features/training/prepare.md)**：准备数据和模型，运行 LoRA 训练、查看训练过程、测试或评估结果，并按需要导出。
- **[决策模型](../features/decision/overview.md)**：训练并运行专门做是非、单选与打分判断的轻量本地模型，与聊天大模型高低搭配。
- **[记忆管理](../features/memory/overview.md)**：整理智能体记忆与收藏，并导出为后续训练或知识库资料。
- **[定时任务](../features/scheduler/overview.md)**：按计划执行任务、把上游结果交给下游，或查看运行记录。
- **[外部访问](../features/gateway/overview.md)**：连接支持的消息频道，或让外部程序通过网关调用智能体。
- **[ModxAI CLI](../features/cli/overview.md)**：面向 Mac（M 系列芯片）的独立命令行工具，支持终端对话、脚本自动化与外部智能体调用。

## 环境与设备准备

ModxAI 1.2.2 正式提供 **Windows 桌面版**（ModxAI Studio，Windows 10/11 64 位）和 **macOS 命令行版**（ModxAI CLI，`modx`，支持 M 系列芯片）。macOS 桌面版、Linux ARM64 版本与 Windows 命令行版即将推出。具体安装方式以[下载页面](https://www.modxai.net/zh/download)为准。不要把某个模型能加载，理解为所有功能都能在同一配置下运行。

- 本地推理需要为模型文件、上下文和运行过程预留足够内存或显存。
- 图像、视频和训练任务通常比短文本推理需要更多资源，先用小任务验证配置。
- 模型、数据集、训练检查点和生成结果都需要磁盘空间。下载或训练前检查目标磁盘。
- 在 **设置 → 系统** 中准备所需环境。安装后仍需在对应功能中选择并加载模型。
- 可在 **模型中心** 右上角查看 CPU、内存和显存使用情况。

具体模型和功能的要求见[环境安装](../features/settings/environment.md)与[模型加载](../features/models/overview.md)。

在侧栏展开**模型中心**、**自我改进**或**更多**的子菜单，点击项目旁的图钉可固定入口。固定项目显示在**更多**下方，可拖动调整顺序；要取消固定，回到对应子菜单再次点击图钉。

## 从哪里开始

- 第一次使用 Windows 桌面版：[快速开始](./quick-start.md)。
- 使用 macOS 命令行版：[ModxAI CLI 概览](../features/cli/overview.md)。
- 希望模型替你执行任务：[智能体概览](../features/agent/overview.md)。
- 已有任务，希望逐轮改进结果：[RSI 概览](../features/rsi/overview.md)。
- 需要解决安装或运行问题：[故障排查](../support/troubleshooting.md) · [数据目录与卸载清理](../support/data-and-cleanup.md) · [常见问题](../faq.md)。

适用版本：ModxAI 1.2.2（Windows 桌面版 / macOS 命令行版）。

文档更新：2026 年 12 月 15 日。
