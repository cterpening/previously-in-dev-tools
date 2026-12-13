# Previously in Dev Tools: Put code review rules where they belong

December 1, 2026 · 1:00 · AI-generated narration

## Transcript

### 0:00 · Opening

This is Previously in Dev Tools for December first. This independent briefing uses AI-generated narration. Today, two ways to narrow what a coding assistant does.

*[Short original 8-bit cue]*

### 0:14 · Claude Code: local review guidance

Claude Code now lets its local code-review command use REVIEW dot M D files in folders above a committed change. Think of a monorepo where only the payments folder needs a specific checklist. Put a short rule in that folder and test it on a harmless committed change. That’s guidance for the reviewer, not a replacement for branch protection.

### 0:37 · Copilot CLI: prevent child processes

GitHub Copilot CLI adds a mode that prevents the runtime from spawning child processes, including shell commands and Git. If you only want feedback, try it on a disposable repository. If your workflow depends on running tests, remember that setting blocks those too. It isn’t a substitute for checking what the other tools can access.

## Sources

- [Claude Code 2.1.334 release notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.334)
- [GitHub Copilot CLI 1.0.118 release notes](https://github.com/github/copilot-cli/releases/tag/v1.0.118)
