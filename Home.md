> **Unofficial project.** This wiki documents a community-built client that is **not affiliated with, endorsed by, or supported by Mistral AI**. The author has no connection to Mistral — the project simply builds on top of Mistral Vibe and the Mistral Vibe CLI. "Mistral" and "Mistral Vibe" are trademarks of Mistral AI.

![Halny Vibe Deck](https://raw.githubusercontent.com/Dragonk/halny-vibe-deck/main/resources/logo.svg)

Welcome to the **Halny Vibe Deck** wiki — the documentation for a desktop & web client of the [Mistral Vibe](https://vibe.mistral.ai) AI coding agent.

![Chat with the agent](https://raw.githubusercontent.com/Dragonk/halny-vibe-deck/main/docs/screenshots/chat.png)

Halny wraps the `vibe-acp` CLI in a full workspace: resumable agent sessions, file tree with preview and editing, a git panel, statistics, remote SSH projects, and a built-in HTTPS server for browser/mobile access.

## What can it do?

- **Chat with the agent** — streaming responses, thinking, tool calls, colored diffs, plans (todo checklists), prompt queue, image attachments and `@file` mentions
- **Resume anything** — every session is persisted and can be replayed, with its own model/mode/thinking settings
- **Preview & edit files** — CodeMirror 6 editor with syntax highlighting, PDF/spreadsheet/docx/markdown/mermaid/image viewers, colored diffs
- **Git integration** — status, log, diff, stage/unstage, commit and push from the dock panel
- **Remote SSH projects** — run agent sessions on remote machines, browse and edit remote files over SSH
- **Serve mode** — built-in HTTPS server with login & password; use the UI from any browser or install it as a PWA on your phone
- **Statistics** — tokens, cache hit ratio and cost per model/session, all computed locally
- **6 languages** — English, Polish, French, Spanish, German, Italian

| File preview & editing | New project | Mobile / PWA |
| --- | --- | --- |
| ![Preview](https://raw.githubusercontent.com/Dragonk/halny-vibe-deck/main/docs/screenshots/file-preview.png) | ![New project](https://raw.githubusercontent.com/Dragonk/halny-vibe-deck/main/docs/screenshots/new-project.png) | ![Mobile](https://raw.githubusercontent.com/Dragonk/halny-vibe-deck/main/docs/screenshots/mobile.png) |

## Guides

- **[Installation](Installation)** — Windows, Linux (AppImage / install script), running from source, CLI flags
- **[Headless Server](Headless-Server)** — run Halny as an always-on server: headless mode, login & password, systemd autostart, updating
- **[File Preview & Editing](File-Preview-and-Editing)** — every supported format and the built-in editor
- **[Sessions & History](Sessions-and-History)** — resume, replay, search, hide/restore
- **[Remote SSH Projects](Remote-SSH-Projects)** — agent sessions and files on remote hosts
- **[Web & Mobile](Web-and-Mobile)** — serve mode, browser client, PWA, security notes
- **[Settings & Configuration](Settings-and-Configuration)** — models, agents, MCP, skills, scopes, raw TOML
- **[Development](Development)** — building, testing, releasing

## Requirements

- Windows 10/11 or Linux (x64)
- The app auto-installs the `mistral-vibe` CLI (Python + `uv`) on first run — no manual setup needed

## Support

Bugs and feature requests: [issue tracker](https://github.com/Dragonk/halny-vibe-deck/issues).
