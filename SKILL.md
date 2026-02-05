---
name: bear-notes
version: 1.0.0
description: Search, read, and create notes in Bear with full context. Integrates Bear Notes app with Claude Code for seamless note management.
author: program247365 (converted to standard format)
license: MIT
---

# Bear Notes Integration

This skill provides deep integration with Bear Notes, a popular macOS/iOS note-taking application. It enables Claude Code to search, read, create, and manage your Bear notes directly from the command line.

## Overview

Bear Notes uses a SQLite database for storage and provides an x-callback-url API for modifications. This skill leverages both to provide full-featured note management:

- **Read access**: Direct SQLite queries for fast, comprehensive search
- **Write access**: Bear's URL scheme API for creating and modifying notes
- **Date operators**: Support for Bear's powerful date query syntax

## Prerequisites

- **macOS** (Bear is macOS/iOS only)
- **Bear app** installed
- **Python 3** (usually pre-installed on macOS)

## Quick Start

```bash
# Search notes
python3 ~/.claude/skills/bear-notes/scripts/bear.py search "machine learning"

# Search with tags
python3 ~/.claude/skills/bear-notes/scripts/bear.py search "project" --tag work

# Search notes from last 7 days
python3 ~/.claude/skills/bear-notes/scripts/bear.py search "@last7days"

# Read a specific note
python3 ~/.claude/skills/bear-notes/scripts/bear.py read 12345

# Create a new note
python3 ~/.claude/skills/bear-notes/scripts/bear.py create --title "Meeting Notes" --text "Discussion points..." --tags "work,meetings"

# List all tags
python3 ~/.claude/skills/bear-notes/scripts/bear.py tags
```

## Available Tools

### 1. search_notes

Search Bear notes by text, tags, and/or date filters.

**Parameters:**
- `query` (optional): Search query text. Supports Bear date operators:
  - `@date(2024-01-01)` - exact date
  - `@date(>2024-01-01)` - after date
  - `@date(<2024-01-01)` - before date
  - `@cdate(...)` - same but for creation date
  - `@today`, `@yesterday` - relative dates
  - `@last7days` - modified in last 7 days
  - `@created7days` - created in last 7 days
- `tag` (optional): Filter by specific tag
- `modified_after` (optional): Filter notes modified after date (YYYY-MM-DD)
- `modified_before` (optional): Filter notes modified before date (YYYY-MM-DD)
- `created_after` (optional): Filter notes created after date (YYYY-MM-DD)
- `created_before` (optional): Filter notes created before date (YYYY-MM-DD)

**Returns:** JSON array of notes with id, title, text preview, tags, dates, pinned status

**Example usage:**
```bash
python3 scripts/bear.py search "Python" --tag programming --format json
python3 scripts/bear.py search "@last7days machine learning"
python3 scripts/bear.py search "@cdate(>2025-01-01)" --format text
```

### 2. read_note

Read the full content of a specific Bear note.

**Parameters:**
- `note_id` (required): The ID of the note to read
- `format` (optional): Output format (text, json, markdown)

**Returns:** Full note content

**Example usage:**
```bash
python3 scripts/bear.py read 12345
python3 scripts/bear.py read 12345 --format markdown
```

### 3. create_note

Create a new note in Bear.

**Parameters:**
- `title` (optional): Note title
- `text` (required): Note content
- `tags` (optional): Comma-separated tags
- `pin` (optional): Pin the note
- `open` (optional): Open the note after creation

**Returns:** Success message

**Example usage:**
```bash
python3 scripts/bear.py create --title "Daily Log" --text "Today's accomplishments..." --tags "journal,2025"
python3 scripts/bear.py create --text "Quick note" --pin --open
```

### 4. add_to_note

Add text to an existing Bear note.

**Parameters:**
- `note_id` (optional): Note ID
- `title` (optional): Note title (alternative to ID)
- `text` (required): Text to add
- `mode` (optional): How to add text (append, prepend, replace)

**Example usage:**
```bash
python3 scripts/bear.py add --id 12345 "Additional thoughts..." --mode append
python3 scripts/bear.py add --title "Meeting Notes" "Action items..." --mode prepend
```

### 5. list_tags

List all tags in Bear.

**Returns:** List of all tags

**Example usage:**
```bash
python3 scripts/bear.py tags
```

### 6. open_note

Open a note in the Bear application.

**Parameters:**
- `note_id` (optional): Note ID
- `title` (optional): Note title (alternative to ID)
- `edit` (optional): Open in edit mode

**Example usage:**
```bash
python3 scripts/bear.py open --id 12345
python3 scripts/bear.py open --title "Project Plan" --edit
```

## Workflow Guidelines

When assisting users with Bear notes:

1. **Search first**: Use `search_notes` to find relevant notes before claiming something doesn't exist
2. **Read details**: If you need full content, use `read_note` with the note ID
3. **Synthesize**: Combine information from multiple notes to answer questions
4. **Cite sources**: Always mention which notes (by title or ID) you're referencing
5. **Offer to save**: Proactively suggest saving important information to Bear
6. **Suggest tags**: Use `list_tags` to suggest relevant tags for new notes
7. **Link notes**: Use Bear's wiki-link syntax `[[note title]]` when creating related notes

## Bear Date Operators

Bear supports powerful date query syntax:

**Modification date operators:**
- `@date(2024-01-01)` - Notes modified on exact date
- `@date(>2024-01-01)` - Notes modified after date
- `@date(<2024-01-01)` - Notes modified before date
- `@today` - Notes modified today
- `@yesterday` - Notes modified yesterday
- `@last7days` - Notes modified in last 7 days (any number of days)

**Creation date operators:**
- `@cdate(2024-01-01)` - Notes created on exact date
- `@cdate(>2024-01-01)` - Notes created after date
- `@cdate(<2024-01-01)` - Notes created before date
- `@ctoday` - Notes created today
- `@created7days` - Notes created in last 7 days

**Combine operators:**
```bash
# Notes modified today about meetings
python3 scripts/bear.py search "@today meetings"

# Python notes created in January 2025
python3 scripts/bear.py search "Python @cdate(>2025-01-01) @cdate(<2025-02-01)"

# Recent work notes
python3 scripts/bear.py search "@last7days" --tag work
```

## Bear Wiki Links

Bear supports internal note linking using wiki-style syntax:

- `[[note title]]` - Links to a note by its title
- `[[note title|alias]]` - Displays "alias" but links to "note title"
- `[[note title/heading]]` - Links to a specific heading within a note
- `[[note title/heading|alias]]` - Alias for a heading link
- `[[/heading]]` - Links to a heading in the current note

When creating notes with links to other notes, use the exact note title for the link to work correctly.

## Technical Details

### Database Access

Bear stores notes in a SQLite database located at:
- `~/Library/Group Containers/9K33E3U3T4.net.shinyfrog.bear/Application Data/database.sqlite` (Bear 2.x)
- `~/Library/Containers/net.shinyfrog.bear/Data/Library/Application Support/net.shinyfrog.bear/database.sqlite` (Bear 1.x)

The script automatically detects the correct location and Bear version.

### Timestamps

Bear uses a reference date of 2001-01-01 for timestamps (Apple's Core Data epoch). The script handles conversion automatically.

### Tags

Tags can be hierarchical using `/` (e.g., `work/projects/2025`). Multi-word tags use double hashtags: `#multi word tag#`.

### URL Scheme

Write operations use Bear's x-callback-url API:
- `bear://x-callback-url/create` - Create notes
- `bear://x-callback-url/add-text` - Modify notes
- `bear://x-callback-url/open-note` - Open notes

## Example Interactions

**User:** "What notes do I have about Python?"
```
→ Search for Python-related notes
→ Read relevant notes if needed
→ Summarize findings with note titles and IDs
```

**User:** "Show me all my work notes from this week"
```
→ Use: python3 scripts/bear.py search "@last7days" --tag work
→ Display results with summaries
```

**User:** "Create a note about today's meeting"
```
→ Ask for meeting details
→ Use: python3 scripts/bear.py create --title "Meeting 2025-02-05" --text "..." --tags "meetings,work"
→ Confirm creation
```

**User:** "Find notes I created in January 2025"
```
→ Use: python3 scripts/bear.py search "@cdate(>2025-01-01) @cdate(<2025-02-01)"
→ Display results
```

## Limitations

- **macOS only**: Bear is not available on other platforms
- **Read-only database**: Direct database access is read-only; writes use URL scheme
- **No callback results**: URL scheme commands don't return results directly
- **Requires Bear app**: Bear must be installed and configured

## Troubleshooting

**"Bear database not found"**
- Ensure Bear is installed
- Check that Bear has been opened at least once
- Verify database file location

**URL scheme not working**
- Ensure Bear is not in a restricted state
- Check macOS permissions for URL schemes

**Permission errors**
- Bear's database may be locked if Bear is actively syncing
- Try closing Bear temporarily for database queries

## Your Goal

Help the user leverage their Bear notes as a second brain. Proactively search their notes to provide context-aware assistance based on their personal knowledge base.

