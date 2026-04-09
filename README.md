# agent-internals

Notes, diagrams, and reverse-engineering artifacts about how modern AI agents actually work under the hood.

## Current topics

- agent memory
- agent communication
- context assembly
- retrieval and compaction
- orchestration patterns

## First artifact

This repository compares the long-term memory architectures of three AI coding tools:

- Codex
- Claude Code
- OpenClaw

Although all three systems use the word "memory", their implementations are meaningfully different.

At a high level:

- **Codex** uses a **pipeline-style memory architecture**:
  session history stays separate from durable memory, and a background two-phase pipeline extracts and consolidates memories into files like `MEMORY.md`, `memory_summary.md`, and `rollout_summaries/*.md`.

- **Claude Code** uses a **blended memory architecture**:
  startup memory, transcript persistence, automatic extraction, later consolidation, and query-time recall all work together.

- **OpenClaw** uses a **file-based memory architecture**:
  memory is explicitly represented as workspace files such as `MEMORY.md` and daily memory notes, with retrieval happening through tools like `memory_search` and `memory_get`.

The goal of this repo is to document these agent internals in a concrete, code-backed way.

## 中文说明

这个仓库收集了一些关于现代 AI Agent 底层实现方式的图和笔记。

第一个主题是三个 AI Coding 工具的长期记忆机制对比：

- Codex
- Claude Code
- OpenClaw

虽然这三套系统都使用了 "memory" 这个词，但它们的实现方式其实差别很大。

整体上可以这样理解：

- **Codex** 更像一种 **流水线式记忆架构**
  会话历史和持久记忆是分开的，后台通过一个两阶段 pipeline，把值得保留的信息提取并整合成 `MEMORY.md`、`memory_summary.md`、`rollout_summaries/*.md` 等文件。

- **Claude Code** 更像一种 **混合式记忆架构**
  启动时的记忆加载、transcript 持久化、自动提取、后续整合，以及 query-time recall 是协同工作的。

- **OpenClaw** 更像一种 **文件式记忆架构**
  memory 更直接地体现在工作区文件里，比如 `MEMORY.md` 和按天记录的 memory 文件；后续则通过 `memory_search` 和 `memory_get` 这样的工具显式调用。

这个仓库的目标，是用尽量具体、尽量贴近源码的方式，把这些 agent internals 记录下来。
