# Bear Notes Skill

Search, read, and create notes in Bear with full context. Integrates Bear Notes app with Claude Code for seamless note management.

## 🚀 Installation Status

✅ **Successfully installed and converted to standard format**

**Original source:** https://github.com/program247365/dotfiles/tree/main/.claude/skills/bear-notes
**Format conversion:** claudeskill.yaml → SKILL.md (standard format)
**Installation date:** 2025-02-05

## 📁 Structure

```
bear-notes/
├── SKILL.md           # Standard skill definition (converted from YAML)
├── README.md          # This file
└── scripts/
    └── bear.py        # Python CLI tool for Bear integration
```

## 🎯 What This Skill Does

This skill allows Claude Code to interact with your Bear notes:

### Core Features

1. **🔍 Search Notes** - Find notes by text, tags, dates
2. **📖 Read Notes** - Access full note content
3. **✍️ Create Notes** - Add new notes to Bear
4. **➕ Update Notes** - Append/prepend/replace text
5. **🏷️ List Tags** - View all your tags
6. **🚀 Open Notes** - Launch notes in Bear app

### Why It's Useful

- **Personal Knowledge Base**: Claude can reference your notes when answering questions
- **Context-Aware Assistance**: Your notes provide context for better responses
- **Seamless Note Management**: Create and update notes without leaving the terminal
- **Powerful Search**: Use Bear's date operators (@today, @last7days, etc.)

## 📋 Prerequisites

- **macOS** (Bear is macOS/iOS only)
- **Bear app** installed
- **Python 3** (pre-installed on macOS)

## 🚀 Quick Test

Test if the skill works:

```bash
# List all tags (read-only operation)
python3 ~/.claude/skills/bear-notes/scripts/bear.py tags

# Search notes (read-only)
python3 ~/.claude/skills/bear-notes/scripts/bear.py search "test"

# Get help
python3 ~/.claude/skills/bear-notes/scripts/bear.py --help
```

## 💡 Example Usage

### Search Examples

```bash
# Find notes about Python
python3 scripts/bear.py search "Python"

# Find work notes from last 7 days
python3 scripts/bear.py search "@last7days" --tag work

# Find notes created in January 2025
python3 scripts/bear.py search "@cdate(>2025-01-01) @cdate(<2025-02-01)"

# Search with multiple filters
python3 scripts/bear.py search "machine learning" --tag ai --modified-after 2025-01-01
```

### Create & Update Examples

```bash
# Create a new note
python3 scripts/bear.py create --title "Meeting Notes" --text "Discussion..." --tags "work,meetings"

# Add text to existing note
python3 scripts/bear.py add --id 12345 "Additional info..." --mode append

# Open note in Bear
python3 scripts/bear.py open --title "Project Plan" --edit
```

## 🔧 Bear Date Operators

The skill supports Bear's powerful date syntax:

- `@today` - Notes modified today
- `@yesterday` - Notes modified yesterday
- `@last7days` - Modified in last 7 days (any number)
- `@created7days` - Created in last 7 days
- `@date(2024-01-01)` - Exact modification date
- `@date(>2024-01-01)` - Modified after date
- `@cdate(...)` - Same operators for creation date

## 🔗 Bear Wiki Links

Create linked notes using Bear's wiki syntax:

- `[[note title]]` - Link to another note
- `[[note title|alias]]` - Link with custom text
- `[[note title/heading]]` - Link to specific section

## ⚙️ Technical Details

### How It Works

1. **Read Operations** - Direct SQLite database queries
   - Database location: `~/Library/Group Containers/9K33E3U3T4.net.shinyfrog.bear/`
   - Fast, comprehensive search
   - Supports both Bear 1.x and 2.x

2. **Write Operations** - Bear's x-callback-url API
   - URL scheme: `bear://x-callback-url/...`
   - Creates/modifies notes safely
   - Integrates with Bear's sync

### Timestamp Format

Bear uses 2001-01-01 as reference date (Apple Core Data epoch). The script handles conversion automatically.

## 🐛 Troubleshooting

**"Bear database not found"**
- Install Bear app
- Open Bear at least once to create database

**Permission errors**
- Close Bear if it's actively syncing
- Grant necessary file permissions

**URL scheme not working**
- Check macOS URL scheme permissions
- Ensure Bear is properly installed

## 📚 Conversion Notes

This skill was converted from the original `claudeskill.yaml` format to the standard `SKILL.md` format required by skill-creator:

**Changes made:**
- ✅ Converted YAML to Markdown with YAML frontmatter
- ✅ Moved bear.py to scripts/ directory
- ✅ Added comprehensive documentation
- ✅ Preserved all original functionality
- ✅ Made script executable

**Original format:**
```yaml
# claudeskill.yaml (old format)
name: bear-notes
tools:
  - name: search_notes
    implementation: |
      python3 ~/.dotfiles/.claude/skills/bear-notes/bear.py ...
```

**New format:**
```markdown
---
name: bear-notes
description: ...
---

# Bear Notes Integration
...
```

## 🎓 How to Use with Claude Code

Once installed, Claude Code will automatically load this skill. You can:

1. **Ask questions about your notes:**
   - "What notes do I have about Python?"
   - "Show me my work notes from this week"

2. **Request note creation:**
   - "Create a note about today's meeting"
   - "Save this to Bear with tag 'ideas'"

3. **Search by date:**
   - "Find notes I created in January"
   - "Show notes modified today"

Claude will automatically use the bear.py tool to fulfill these requests!

## 📄 License

MIT License (original author: program247365)

## 🙏 Credits

- **Original Author:** program247365
- **Source:** https://github.com/program247365/dotfiles
- **Conversion:** Claude Code (to standard skill format)

