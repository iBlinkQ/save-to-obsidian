[English](README.md) | [中文](README.zh-CN.md)

# Save to Obsidian

An Agent Skill that turns valuable conclusions from ad-hoc AI conversations into structured Obsidian notes—creating a new note for a new topic, or appending a dated update to an existing note—and optionally logging a brief summary to today's daily note.

## What It Does

- **Save with one prompt**: Say `"save to obsidian"`, `"log this to daily"`, or `"保存到 Obsidian"` whenever a casual chat produces something worth keeping.
- **Create or append automatically**: Searches your vault first. If the discussion extends an existing note, it appends a dated entry instead of duplicating content (and keeps the original `type` intact).
- **Consistent note metadata**: Always writes `created`, `updated`, and `summary` frontmatter on new notes, and lets you choose `type` (`卡片笔记`, `AI对话总结`, custom, or omit `type`).
- **Optional daily note summary**: Appends a short entry with a wikilink under `## AI 对话摘要` (customizable) in today's daily note—or set `"write_daily": false` to save notes only without relying on the Daily notes core plugin.
- **Language adaptive**: Titles, headings, and labels follow the language of your current conversation.
- **No hardcoded paths or vaults**: User preferences live locally in `~/.save-to-obsidian/config.json` (Windows: `%USERPROFILE%\.save-to-obsidian\config.json`).

## Prerequisites

- [Obsidian](https://obsidian.md/) running locally with **Obsidian CLI** enabled (`obsidian` available in `PATH`; see [official CLI docs](https://help.obsidian.md/cli)).
- The **Daily notes** core plugin enabled (only required when `write_daily` is `true`, the default).

## Installation

**Claude Code** (user-level):

```bash
git clone https://github.com/iBlinkQ/save-to-obsidian.git ~/.claude/skills/save-to-obsidian
```

**Codex** (user-level direct skill path):

```bash
git clone https://github.com/iBlinkQ/save-to-obsidian.git ~/.agents/skills/save-to-obsidian
```

**WorkBuddy**:

1. Download the [repository ZIP](https://github.com/iBlinkQ/save-to-obsidian/archive/refs/heads/main.zip).
2. Open **Skills** in the sidebar → **Add Skill** → **Upload Skill**, and select the ZIP file.

**Other skill-compatible agents**: Clone or copy this repository into the agent's skill directory so `SKILL.md` sits directly under `save-to-obsidian/`.

## First-Time Setup & Configuration

On first use—or whenever you say `"修改 Save to Obsidian 配置"`—the skill interactively guides you through selecting your vault, save folder (vault root or a subfolder), `note_type`, daily note linkage (`write_daily`), and summary heading (`summary_heading`), then writes the config only after you confirm.

Config file location:
- macOS / Linux: `~/.save-to-obsidian/config.json`
- Windows: `%USERPROFILE%\.save-to-obsidian\config.json`

| Field | Description | Default |
| --- | --- | --- |
| `vault` | Target Obsidian vault name | Required |
| `notes_folder` | Folder for new notes, relative to vault root (`""` = root) | `""` |
| `summary_heading` | Level-2 heading in daily note for summaries | `"AI 对话摘要"` |
| `note_type` | `type` frontmatter value on new notes (`""` = omit `type`) | `"AI对话总结"` |
| `write_daily` | Whether to log a summary entry to today's daily note | `true` |

Existing config files remain backward-compatible—missing optional fields (`note_type`, `write_daily`, `summary_heading`) fall back to their defaults without rewriting your config.

## Usage Examples

- `"Summarize this conversation and save to Obsidian"`
- `"总结对话，并保存到 Obsidian"`
- `"log this to daily"`
- `"修改 Save to Obsidian 配置"` (change vault, folder, `type`, daily note toggle, or summary heading)

## License

[MIT](LICENSE)
