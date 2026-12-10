# openclaw-agents

Ever wanted to run your own software company — now you can, using OpenClaw and EasyModules.NET agents.

This repository mirrors the public identity files (`AGENTS.md`, `SOUL.md`, `IDENTITY.md`, `USER.md`) of each agent in the fleet, kept in sync from their OpenClaw workspaces under `agents/<name>/`.

## The agents

- 🧭 **[Orion — Chief of Staff](agents/orion/README.md)**: coordinates tasks, delegates to specialists, and reports outcomes with cited evidence.
- 🧠 **[Linus — Coder](agents/coder/README.md)**: implements features and fixes, and opens pull requests.
- 🔍 **[Artemis — Reviewer](agents/reviewer/README.md)**: independently checks artifacts against requirements and reports actionable findings.
- 🚀 **[Cupid — PR Merger](agents/pr-merger/README.md)**: merges PRs autonomously once the gates pass (approvals met, no conflicts, not draft).
- 🦉 **[Athena — Researcher](agents/researcher/README.md)**: gathers evidence and returns a cited brief.
- 🎨 **[Coco — UX Web Designer](agents/ux-designer/README.md)**: shapes layouts and visual design for the web front end.
- 📚 **[Muse — Writer](agents/writer/README.md)**: turns source material into clear, audience-aware prose.

## Layout

```
agents/<agent>/   AGENTS.md · SOUL.md · IDENTITY.md · USER.md
```

Private working files (memory, dreams, reviews, reports, specs) are deliberately excluded via `.gitignore`.

## Special notes for Orion (main agent)

Orion is the systemAgent
```
"agents": {
    "defaults": {
      "authInheritance": {
        "agentId": "main"
      },
      "systemAgent": {
        "agentId": "orion"
      },
      ...
      "subagents": {
        "delegationMode": "prefer",
        "maxConcurrent": 2
      },
      "maxConcurrent": 2,
      "thinkingDefault": "medium"
    },
...
```

Orion is the only one with subagents and prefers delegation of tasks
```
"subagents": {
  "allowAgents": [
    "researcher",
    "writer",
    "reviewer",
    "coder",
    "ux-designer",
    "pr-merger"
  ],
  "delegationMode": "prefer"
```

Hope someone will find this useful. Enjoy Openclaw!
