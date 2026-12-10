# openclaw-agents

Ever wanted to run your own software company — now you can, using OpenClaw and EasyModules.NET agents.

This repository mirrors the public identity files (`AGENTS.md`, `SOUL.md`, `IDENTITY.md`, `USER.md`) of each agent in the fleet, kept in sync from their OpenClaw workspaces under `agents/<name>/`.

## The agents

- 🧭 **Orion — Chief of Staff**: coordinates tasks, delegates to specialists, and reports outcomes with cited evidence.
- 🧠 **Linus — Coder**: implements features and fixes, and opens pull requests.
- 🔍 **Artemis — Reviewer**: independently checks artifacts against requirements and reports actionable findings.
- 🚀 **Cupid — PR Merger**: merges PRs autonomously once the gates pass (approvals met, no conflicts, not draft).
- 🦉 **Athena — Researcher**: gathers evidence and returns a cited brief.
- 🎨 **Coco — UX Web Designer**: shapes layouts and visual design for the web front end.
- 📚 **Muse — Writer**: turns source material into clear, audience-aware prose.

## Layout

```
agents/<agent>/   AGENTS.md · SOUL.md · IDENTITY.md · USER.md
```

Private working files (memory, dreams, reviews, reports, specs) are deliberately excluded via `.gitignore`.
