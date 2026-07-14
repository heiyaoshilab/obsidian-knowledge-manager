# Obsidian Knowledge Manager for Codex

[中文](#中文) · [English](#english)

## 中文

一个面向 Codex 的开源 Skill，用来把一次性对话、文章、视频、项目决策和提示词，沉淀为可检索、可复用的 Obsidian/Markdown 知识。

它不会把整个知识库塞进上下文，而是先读索引、再搜索、最后只打开当前任务需要的笔记。它也不会默认上传、同步或公开你的知识库内容。

### 能做什么

- 把对话、网页、视频或文档整理成知识笔记
- 从已有笔记中找回结论、决策和提示词
- 更新同主题笔记，减少重复内容
- 维护 Inbox、Wiki、Decision、Archive 与 MOC/Index
- 在发布或共享前检查绝对路径、隐私信息和密钥

### 安装

把 `skills/obsidian-knowledge-manager` 复制到 Codex 的个人 Skill 目录：

```powershell
Copy-Item -Recurse .\skills\obsidian-knowledge-manager "$HOME\.codex\skills\obsidian-knowledge-manager"
```

重新打开 Codex 任务后即可使用。建议设置知识库路径：

```powershell
$env:OBSIDIAN_VAULT_PATH = "D:\Notes\MyVault"
```

也可以在任务里直接告诉 Codex vault 的路径。

### 使用示例

```text
使用 $obsidian-knowledge-manager，把这次对话沉淀到我的 Obsidian 知识库。
```

```text
使用 $obsidian-knowledge-manager，找出我以前关于“内容复用”的决定，并告诉我来自哪些笔记。
```

```text
使用 $obsidian-knowledge-manager，整理 00_Inbox 里与 AI 工作流有关的笔记；先列出合并方案，不要直接批量改名。
```

### 隐私边界

仓库只包含 Skill 工作流与通用模板，不包含任何个人知识库内容。使用者应把 vault 保持在本机或自己信任的同步服务中，并在提交公开仓库前检查密钥、个人信息和本机绝对路径。

## English

An open-source Codex Skill for capturing, retrieving, connecting, and maintaining reusable knowledge in Obsidian or any plain-Markdown vault.

The skill follows an index-first, search-first workflow so Codex opens only the notes needed for the current task. It does not upload, sync, or publish vault content by default.

### Install

Copy `skills/obsidian-knowledge-manager` into your personal Codex skills directory:

```powershell
Copy-Item -Recurse .\skills\obsidian-knowledge-manager "$HOME\.codex\skills\obsidian-knowledge-manager"
```

Set `OBSIDIAN_VAULT_PATH` or provide the vault path in your prompt.

### Example

```text
Use $obsidian-knowledge-manager to capture the reusable decisions from this conversation in my Obsidian vault.
```

## Project status

This project is at `v0.1.0`. Issues and focused pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
