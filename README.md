# Last War Command

Recaps, goal progress and the game plan for my Last War account, built from screen recordings.

- `data/YYYY-MM-DD.json`: one snapshot per recording session
- `data/site.json`: goal, game plan and recaps
- `build_site.py`: builds `docs/index.html` (served by GitHub Pages)
- `build_sheet.py`: builds the Excel workbook used for analysis

```bash
python3 build_site.py
```

## Weekly review from the phone

1. In Photos, save the recordings to Files › iCloud Drive › Documents › Last War › Video Upload › `<Mon D> Video`.
2. In the Claude app, start a Code session on the Mac in this folder and say "weekly review".

The session follows `.claude/skills/weekly-review/SKILL.md`. The Mac must be awake with the Claude app open.
