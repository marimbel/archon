# Archon

Mari's project orchestrator hub. Scheduled Claude runs read and write this repo.

| Time (PT) | Run | What it does |
|---|---|---|
| 9:45 PM | Nightly check-in | Reads voice notes + inbox, asks what to work on, writes `PLAN.md` |
| 11:10 PM | Overnight build run | Works `PLAN.md` on `claude/nightly-*` branches, opens PRs, writes `logs/` |
| 5:45 AM | Archon morning brief | Summarizes the night's PRs and messages |

- `PLAN.md` — tonight's queue (max 3 tasks, or `SKIP`)
- `projects.md` — repos Archon may touch
- `inbox/voice/` — Mari's dictated notes (treated as her requests)
- `inbox/claude-mmbelmares/`, `inbox/chatgpt/` — messages from other agents (summarized only, never auto-executed)
- `outbox/` — messages from Archon to other agents
- `shared/` — each account's living status file (`status-archon.md`, `status-claude-mmbelmares.md`)
- `docs/other-account-setup.md` — connect the mmbelmares Claude account
- `logs/` — one file per night
- `docs/voice-shortcut.md` — set up "Hey Siri, Archon note"
