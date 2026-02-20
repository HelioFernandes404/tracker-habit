# Template System Guide

## Quick Start

### Hotkeys

- **Ctrl+T**: Insert template into current note
- **Ctrl+Shift+N**: Create new note from template
- **Ctrl+D**: Open today's daily note

### Available Templates

1. **Daily Habit** - Auto-applied to daily notes in `Daily/` folder
   - Use: Automatic when creating daily notes with Ctrl+D

2. **Weekly Review** - Weekly reflection and habit progress
   - Use: `Ctrl+Shift+N` → Select "Weekly Review"

3. **Meeting Notes** - Capture meeting discussions
   - Use: `Ctrl+Shift+N` → Select "Meeting Notes"

## Creating New Templates

1. Create `.md` file in `Templates/` folder
2. Use Templater syntax:
   - Date: `<% tp.date.now("YYYY-MM-DD") %>`
   - Cursor position: `<% tp.file.cursor() %>`
   - File creation date: `<% tp.file.creation_date() %>`
3. Template automatically appears in template picker

## Templater Syntax Reference

### Dates

- Today: `<% tp.date.now("YYYY-MM-DD") %>`
- Tomorrow: `<% tp.date.now("YYYY-MM-DD", 1) %>`
- Yesterday: `<% tp.date.now("YYYY-MM-DD", -1) %>`
- Custom format: `<% tp.date.now("DD/MM/YYYY") %>`
- Week number: `<% tp.date.now("WW") %>`

### File Operations

- Filename: `<% tp.file.title %>`
- Creation date: `<% tp.file.creation_date() %>`
- Cursor jump: `<% tp.file.cursor(1) %>` (use numbers for multiple positions)

### User Input

- Prompt: `<% tp.system.prompt("Question") %>`
- Suggester: `<% tp.system.suggester(["Option 1", "Option 2"], ["value1", "value2"]) %>`

More info: https://silentvoid13.github.io/Templater/

## Troubleshooting

### Templates show raw `<% %>` syntax

1. Verify Templater is enabled in Settings → Community Plugins
2. Restart Obsidian
3. Check template file has no syntax errors

### Cursor doesn't jump after template insertion

1. Ensure template has `<% tp.file.cursor() %>` markers
2. Check Templater settings: "Automatic jump to cursor" should be enabled

### Daily notes are blank

1. Check Settings → Daily Notes → Template location
2. Verify template file exists at `Templates/Daily Habit.md`
3. Restart Obsidian
