# 快速开始

> v1.2.2
> 2026-12

按下面的步骤在 Windows 桌面版（ModxAI Studio，Windows 10/11 64 位）完成第一次本地对话。

如果你使用的是 **Mac（M 系列芯片）**，可以直接安装命令行版 **ModxAI CLI**（`modx`）。打开终端运行以下命令，安装完成后将 `~/.local/bin` 加入 `PATH` 即可开始对话，完整步骤见 [ModxAI CLI 概览](../features/cli/overview.md)：

```sh
curl -fsSL https://releases.modxai.net/cli/install.sh | sh
```

---

## 第一步：启动应用

1. 从[下载页](https://www.modxai.net/zh/download)获取安装包，完成安装后启动应用。
2. 在欢迎页选择「开始使用」。首次环境安装可跳过。只用 llama.cpp 文本对话时，可以先不装环境。
3. 若安装目录需要管理员权限（例如 `C:\Program Files`），以管理员身份启动。否则应用无法启动。

首次启动会联网拉取初始化数据，仅此一次。失败时检查网络，然后重新启动。

主页面可在已打开的页面之间前后返回。

---

## 第二步：获取模型

首次使用需要导入或下载一个聊天模型。

### 方式一：在线下载（推荐）

1. 打开主菜单的**模型中心**子菜单
2. 选择**模型下载**
3. 选择下载源（中国内地用户推荐选择 **ModelScope**）
4. 在聊天模型分类中选择一个模型（如 Qwen3.5-9B-GGUF）
5. 选择量化版本（推荐 Q4_K_M，平衡效果与资源占用）
6. 点击 **「开始下载」**，等待下载完成

> 💡 模型文件较大，下载时间取决于网络速度。

### 方式二：本地导入

如已有本地模型文件（.gguf 格式）：

1. 打开**模型中心**，点击**导入**
2. 选择模型文件
3. 确认导入信息并完成

---

## 第三步：加载模型

1. 在模型库的 **「聊天模型」** 标签页中
2. 勾选刚下载/导入的模型
3. 点击顶部的 **「加载」** 按钮
4. 等待模型加载完成（状态变为"已加载"）

---

## 第四步：开始对话

1. 打开**智能体**子菜单，选择**聊天**
2. 点击 **「新建会话」** 或 **直接输入问题**
3. 在输入框中输入您的问题
4. 点击发送按钮，或使用**设置 → 通用 → 编辑器**中选择的发送快捷键。`Shift + Enter` 换行

🎉 恭喜！您已成功完成首次 AI 对话！

---

## 进阶功能

完成基础对话后，您可以探索更多功能：

| 功能 | 说明 | 文档 |
|------|------|------|
| **智能体** | 让 AI 自主执行任务：网页搜索、文件操作、终端命令 | [智能体](../features/agent/overview.md) |
| **任务委派** | 主角色将子任务分给多个子角色在后台并行推进，支持中途纠偏与单独取消 | [任务委派](../features/agent/delegation.md) |
| **ModxAI CLI** | 在 Mac 终端中直接对话，或交由自动化脚本与外部智能体调用 | [ModxAI CLI](../features/cli/overview.md) |
| **决策模型** | 用轻量小模型快速完成分类、筛选与打分判断，和大模型高低搭配 | [决策模型](../features/decision/overview.md) |
| **工作区** | 预览智能体读写的文件、跨会话笔记、关联历史任务 | [工作区浏览器](../features/agent/workspace.md) |
| **记忆** | 查看、编辑并导出长期记忆 | [记忆管理](../features/memory/overview.md) |
| **定时任务** | 按计划运行智能体、整理记忆、处理数据、训练或改进提示词和 Skill | [定时任务](../features/scheduler/overview.md) |
| **外部访问** | 从 Telegram、Discord、钉钉或飞书访问智能体，或调用本机网关的 HTTP API | [外部访问](../features/gateway/overview.md) |
| **RAG 检索** | 让 AI 基于您的知识库回答问题 | [AI 对话](../features/chat/overview.md) |
| **图像生成** | 使用 SD 模型生成图片 | [SD 聊天](../features/sdchat/overview.md) |
| **数据处理** | 将文档转换为训练数据 | [数据处理](../features/dataset/overview.md) |
| **RSI 自我改进** | 用评测任务改进系统提示词或 Skill，并对比、导出结果 | [RSI](../features/rsi/overview.md) |
| **模型训练** | 微调您的专属模型 | [模型训练](../features/training/overview.md) |
| **局域网 API** | 加载模型后自动提供 OpenAI 兼容接口 | [模型库](../features/models/overview.md#局域网推理服务) |

---

## 常见问题

### 模型下载很慢？

- 尝试切换下载源（Hugging Face ↔ ModelScope）
- 检查网络连接

### 模型加载失败？

- 检查系统内存是否充足
- 尝试选择更小的量化版本（如 Q2_K）

### 对话没有响应？

- 确认模型已成功加载（状态显示"已加载"）
- 打开**模型中心**，检查页面右上角的资源使用率

---

## 下一步

- [模型库](../features/models/overview.md) - 了解完整的模型管理功能
- [AI 对话](../features/chat/overview.md) - 探索 RAG、多模态等高级功能
- [全局设置](../features/settings/overview.md) - 配置依赖环境，解锁更多功能
