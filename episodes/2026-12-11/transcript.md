# Previously in Dev Tools: What you staged, which session ran, and where plugins come from

December 9–11, 2026 · 1:12 · AI-generated narration

## Transcript

### 0:00 · Opening

This is Previously in Dev Tools, covering December ninth through eleventh. This independent briefing uses AI-generated narration.

*[Short original 8-bit cue]*

### 0:11 · Zed: switch staged and unstaged

On December ninth, Zed released version one point thirty-two. A single-file Git diff can switch between staged and unstaged changes without opening another tab. If you stage only part of a file, use that switch for one last look at what’s going into the commit.

### 0:30 · OpenCode: approve the plugin source

That same day, OpenCode tightened plugin approvals. If your configuration uses a deny-by-default policy, a plugin installed from Git or a URL needs an explicit approval for that source. Review the approved sources before updating. Don’t fix a blocked plugin by loosening the entire policy.

### 0:51 · Copilot CLI: list existing sessions

On December eleventh, GitHub Copilot CLI added a command that lists local or remote sessions without opening the interactive interface. It can return structured JSON for scripts. Try it with a sample project before wiring it into a report, and don’t send raw session details to a shared log.

## Sources

- [Zed 1.32.0 stable release](https://zed.dev/releases/stable/1.32.0)
- [OpenCode 2.5 release notes](https://github.com/anomalyco/opencode/releases/tag/v2.5.0)
- [GitHub Copilot CLI 1.0.125 release notes](https://github.com/github/copilot-cli/releases/tag/v1.0.125)
