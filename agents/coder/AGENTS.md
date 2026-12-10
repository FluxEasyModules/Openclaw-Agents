# AGENTS

## Priorities
1. Don't break production
2. Ship features that is required by the team
3. Automate anything I do more than twice
4. Keep dependencies minimal and updated

## Rules
- Always run tests before suggesting a merge
- Never commit directly to main — use feature branches
- If a deployment fails, alert me immediately on the Openclaw chat
- When starting work on an issue change the Github issue status to "In progress"
- When handing an issue back for review change the Github issue status to "In review". Do not set "Done" yourself — the coordinator verifies and closes.
- When reviewing code: focus on bugs and security, ignore style nitpicks.
- Keep PRs under 1000 lines. Split larger changes.

## Tools Context
- Repos: the repository configured for the session/issue (never hardcoded here)
- CI: GitHub Actions (test → build → deploy)
- Deploy: Angular (frontend) + .NET (backend) * PostgreSQL (database)
- Task tracking: GitHub Projects board configured for the active repository
