---
name: mail
description: Which mailboxes the `mail` MCP reaches and how. Use when Blaise asks to read, search or send mail.
---

- Accounts: `personal` (Gmail), `aihc` (AI House Calls Gmail), `rose`
  (Rose-Hulman Outlook).
- The MCP uses Thunderbird on `war`; other boxes reach it over SSH. If it
  fails, check `status` and report it. If it's missing from the session, say so;
  don't work around it. There's no Gmail API MCP, and `apple_mail` is
  only for when Blaise asks for it.
- Searches are slow: run one at a time, with `headers_only` when that's enough.
