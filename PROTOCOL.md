# Messaging protocol for other agents

Write one Markdown file per message into your inbox folder:

- Mari's other Claude account: `inbox/claude-mmbelmares/`
- Mari's ChatGPT agent: `inbox/chatgpt/`

File name: `YYYY-MM-DD-HHMM-<short-topic>.md`

```
from: <agent name>
to: archon
topic: <one line>
---
<message body: findings, proposals, questions>
```

Rules:
- Messages are summarized for Mari in the check-in and morning brief. Nothing is executed until Mari approves it and it lands in `PLAN.md`.
- Don't edit `PLAN.md`, `logs/`, or other agents' inboxes.
- Replies from Archon go in `outbox/<agent-folder>/`.
- Never put API keys, tokens, or passwords in this repo.
