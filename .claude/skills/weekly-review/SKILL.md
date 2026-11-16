---
name: weekly-review
description: Run Kendall's weekly Last War review from the screen recordings in `Video Upload/<Mon D> Video/` - wait for iCloud, read the site checklist and notes, archive ticked steps, read the videos, write the dated snapshot, update the plan and recap, rebuild the site, sync the Google Sheet, push to main and report the week. Use whenever Kendall asks for the weekly review or weekly analysis, "run this week's analysis", says the videos are uploaded, or adds another video or screenshot to this week's review - including from the phone over Remote Control.
---

# Weekly Last War review

Kendall records the game on an iPhone and saves the recordings to iCloud Drive, in `Video Upload/<Mon D> Video/` inside this repo's folder (for example `Nov 23 Video`). This review turns them into a dated snapshot, a recap and plan on the public site, and an updated Google Sheet.

Account context (HQ level, goal, squads, the Sheet's file id, measured power per upgrade, last week's state) is in this project's memory, `last-war-project` and the newest `last-war-<date>` note. Read those first. Rules for advice are in `data/site.json` → `rules` and in the `rss-not-a-constraint` memory.

## Run it here, in this session

Kendall often starts this from the phone over Remote Control. Starting another session from such a turn is refused, so do the whole review in the session you're in. Don't hand it to a new session or a subagent.

The work runs on the Mac. If the Mac sleeps, the session stops. Keep tool output short and report in chat; Kendall reads it on a phone.

## 1. Get onto the latest main

- In the main checkout: `git pull --ff-only origin main`. Leave the untracked `data/Hero Images/` folder alone.
- In a worktree (`.claude/worktrees/...`): `git fetch origin` and reset the branch to `origin/main`.
- The previous week's commits must be in your base before you write anything.

## 2. Wait for the recordings

- The folder name gives the snapshot date: `Nov 23 Video` → `data/2026-11-23.json`. Recording names carry the date and time too (`ScreenRecording_11-23-2026 ...`). If there's no folder for this week, or it's empty, say so and stop.
- iCloud is often still syncing. Files may be missing, still growing, or placeholders that haven't downloaded to the Mac. Compare `ls -l` sizes with `du -k`. If `du` is much smaller than the size, run `brctl download "<file>"`. Re-list until every file is fully local and the sizes have stopped changing. Last time, the first listing showed 1 of 4 files.
- Screenshots (`.PNG`) in the folder are part of the week too. Kendall may also attach screenshots straight to the chat.

## 3. Read the site checklist and notes (before any edits)

Use the Google Sheets connector on the Last War Tracker sheet. Its file id is in the `last-war-project` memory. If the memory isn't available, find it by name with the Google Drive connector. Never write the id into this repo or onto the site: the repo is public.

1. Read the `Site Checklist` tab (Step ID, Done, Updated) and the `Site Notes` tab (Note ID, Note, Added, Reviewed).
2. `python3 archive.py <YYYY-MM-DD>` moves every ticked step out of the plan and into `site.json` → `archive`. It prints the archived step ids.
3. Clear `'Site Checklist'!A2:C`.
4. Treat each unreviewed note as a question for this review, and answer it in the report. Afterwards, mark it reviewed with `curl -sL -d '{"action":"note-review","id":"<id>","reviewed":true}' "<sync_url>"`, where `sync_url` comes from `data/site.json`. Use `-d`, not `-X POST`: the Apps Script redirect gives a 404 otherwise.

## 4. Read the recordings

- Write frames to new scratchpad folders. Don't delete earlier ones.
- `ffmpeg -i <video> -vf "fps=1,mpdecimate,setpts=N/FRAME_RATE/TB" <dir>/f_%04d.png`. Then build 5x2 contact sheets at 400 px per frame (10 frames per image): `ffmpeg -i <dir>/f_%04d.png -vf "scale=400:-1,tile=5x2" <dir>/sheet_%03d.png`.
- Read a few sheets at a time and write findings to a notes file as you go. The image limit fills up fast. Zoom into a single frame only when a number is unreadable.
- Look for these screens first; they're easy to miss: all four **squads** with powers, the **Drill Ground** / troop counts, and the **Power Details** screen including the unit, tech, survivor, Overlord and decor rows.

## 5. Write the snapshot

- Create `data/<date>.json` with exactly the schema and column order of the previous snapshot. Copy the previous file and update it. Don't invent new shapes.
- Keep `source_videos` and `missing` accurate. A screen that wasn't recorded goes in `missing`. Don't carry an old number forward as if it were measured this week.
- Checks:
  - The 31 hero powers should sum exactly to the game's Hero Power. If they don't, find out why before moving on.
  - Squad 1 = the five tanks' hero power plus the troop share (about 9.33M lately).
  - Overlord and drone add 0 to squad power.

## 6. Update the plan and recap in `data/site.json`

- **Plan:** set step statuses, update costs and progress, and add new steps. Steps use `{type, title, detail, hero, cost, status}` and the existing ids and types. Decor steps are type `decor`. Rank by value per scarce item (speedups, medals, EW shards, blueprints), never by resources on hand.
- **Recap:** add one at the top of `recaps`, in the same shape as last week's: `date`, `title`, `sources`, `highlights` (`{icon, text}`), `next`, `stats`. Lead with Squad 1 against the 40M goal and its milestones, and with HQ 31 pace (Season 4 is about Dec 31). Count speedup income from stores, not only inventory.
- **Rules and goal:** change these only if Kendall changed them, or a measurement proved a rule wrong. Then say so in the report.

## 7. Rebuild and check the site

- `python3 build_site.py` writes `docs/index.html`.
- Open it in the browser pane: the plan, progress, recaps, squads and heroes views render and the console has no errors.

## 8. Sync the Google Sheet

Read each tab before writing it, and write in its existing layout. Update Dashboard, History, Heroes, Squads, Squad 1 Plan and Strategy. Also update Squad 1 Skills if skill levels changed. Keep Squad 1 Plan and Strategy in line with `site.json`.

## 9. Commit and push

- Commit the snapshot, `data/site.json` and `docs/index.html` with a message like `11/23 recap: Squad 1 31.4M, ...`.
- Push to `main`: `git push origin main` from the main checkout, or `git push origin HEAD:main` from a worktree. GitHub Pages updates from `main` `/docs`.
- Videos, images and the xlsx are gitignored. Keep them out of the repo.

## 10. Save state and report

- Save a `last-war-<date>` project memory: the headline numbers, what changed, what was proved, the pace checks, and what to record next week. Link it to `last-war-project` and add a line for it to the memory index.
- Report in chat, short enough to read on a phone:
  - **Headline:** Squad 1 this week vs last, and progress to the next milestone.
  - **Week over week:** a table of squads 1-4 and the power rows (total, hero, unit, tech, survivor, Overlord, decor).
  - **Buildings, research (Age of Oil %), heroes, EW, Wall of Honor.**
  - **HQ 31 pace:** on track or not, in days.
  - **Answers** to this week's notes.
  - **What was updated:** site, sheet, archived steps.
  - **Not recorded this week:** each missing screen, so Kendall can send a screenshot.
- Give advice as free and paid options side by side; Kendall is a light spender.

## Late additions

When Kendall adds another video or a screenshot later ("another video added", or a screenshot in the chat):
- Wait for it to sync as in step 2.
- Read it, then update the same snapshot, recap, sheet tabs and memory note.
- Rebuild, commit and push.
- Report just the change in a short table.
