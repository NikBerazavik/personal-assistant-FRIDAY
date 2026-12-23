# F.R.I.D.A.Y. ideas

## Purpose
Personal Telegram → Claude → Notion task bot.

## Features
- **MacBook watcher** (dropped 2026-12-23): daily check of CompAsia for a MacBook Pro
  that is 16 inch or M4+. Not needed for now; may be rebuilt later.

## Ideas bank
- Rebuild the MacBook watcher (2026-12-23). The old code is in git at commit
  `af3b30e` (`lib/watcher.js`). It needs a new way to reach CompAsia: the Vercel
  server got HTTP 403, while a Mac in Thailand could read the page.

## Decisions
- 2026-12-23: remove all MacBook watcher code. The state page stays, because the
  brief, reminders and chat memory use it.

## Open items
