[English](README.md) | [中文](README.zh-CN.md)

# Save to Obsidian

一个轻量的 Agent Skill，用来把与智能体临时讨论时产生的有价值结论保存到 Obsidian：新话题自动新建笔记，围绕已有笔记的讨论则补充到原笔记，并默认在当天日记中留下一条简短摘要和笔记链接（也可设为仅保存笔记）。

## 功能特点

- **一句话触发**：平时正常聊，聊出值得保留的结论时说“保存到 Obsidian”“总结对话，并保存到 Obsidian”“记录到今天的日记”即可。
- **自动判断新建或补充**：先搜索仓库中是否已有相关笔记。新话题新建一篇；延伸已有笔记时按日期补充到原笔记（保留原笔记的 `type`）。
- **统一笔记属性**：新建笔记自动写入 `created`、`updated`、`summary`，并支持在首次配置时选择 `type`（`卡片笔记` / `AI对话总结` / 自定义 / 不写 `type`）。
- **日记联动可选**：默认在当天日记的 `## AI 对话摘要`（可自定义标题）下追加一条摘要与双向链接；如果不用“日记”核心插件，可将 `write_daily` 设为 `false`，只保存笔记。
- **语言自适应**：标题、小节名和摘要标签默认跟随当前对话语言。
- **完全通用、无私人配置**：不包含任何写死的仓库名或本地路径，个人配置保存在本地 `~/.save-to-obsidian/config.json`（Windows 为 `%USERPROFILE%\.save-to-obsidian\config.json`）。

## 使用前提

- 本机已安装并运行 [Obsidian](https://obsidian.md/)，且已启用 **Obsidian CLI**（可在终端执行 `obsidian`，详见[官方 CLI 说明](https://help.obsidian.md/cli)）。
- 启用“日记”核心插件（仅在默认的 `write_daily: true` 模式下需要）。

## 安装

**Claude Code**（用户级安装）：

```bash
git clone https://github.com/iBlinkQ/save-to-obsidian.git ~/.claude/skills/save-to-obsidian
```

**Codex**（用户级 direct skill 路径）：

```bash
git clone https://github.com/iBlinkQ/save-to-obsidian.git ~/.agents/skills/save-to-obsidian
```

**WorkBuddy**：

1. 下载 [仓库 ZIP](https://github.com/iBlinkQ/save-to-obsidian/archive/refs/heads/main.zip)。
2. 在侧边栏打开“技能”→“添加技能”→“上传技能”，选择下载的 ZIP 文件即可。

**其他兼容 Skill 的智能体**：将仓库 clone 或复制到智能体读取技能的目录，保证 `SKILL.md` 直接位于 `save-to-obsidian/` 目录下，不要多套一层文件夹。

## 首次配置与修改

首次调用时，或随时说“修改 Save to Obsidian 配置”，技能会引导你确认仓库、保存位置（根目录或指定文件夹）、`note_type`、是否写入日记及摘要标题，确认后才写入本地配置文件。

配置文件路径：
- macOS / Linux：`~/.save-to-obsidian/config.json`
- Windows：`%USERPROFILE%\.save-to-obsidian\config.json`

| 字段 | 含义 | 默认值 |
| --- | --- | --- |
| `vault` | 保存到哪个 Obsidian 仓库 | 无，必须配置 |
| `notes_folder` | 新建笔记文件夹（相对仓库根目录，`""` 表示根目录） | `""` |
| `summary_heading` | 日记中写入摘要的二级标题 | `"AI 对话摘要"` |
| `note_type` | 新建笔记的 `type` 属性（`""` 表示不写 `type`） | `"AI对话总结"` |
| `write_daily` | 是否在当天日记中写入摘要条目 | `true` |

兼容旧配置：已有配置文件缺少 `note_type`、`write_daily` 或 `summary_heading` 时，会自动按默认值执行，不会打断保存或改写旧配置。

## 常用触发说法

- “保存到 Obsidian”
- “总结对话，并保存到 Obsidian”
- “记录在案” / “记录到今天的日记”
- “log this to daily”
- “修改 Save to Obsidian 配置”（重新选择仓库、保存位置、`type`、日记联动或摘要标题）

## 许可协议

[MIT](LICENSE)
