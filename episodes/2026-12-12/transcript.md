# Previously in Dev Tools: Debugger snapshots, Copilot tool calls, and TypeScript 7.1 RC

December 1–12, 2026 · 1:49 · AI-generated narration

## Transcript

### 0:00 · Opening

What if you could show your coding assistant where the program stopped, instead of pasting a page of logs? This is Previously in Dev Tools, covering December first through the twelfth. This briefing uses AI-generated narration.

*[Short original 8-bit cue]*

### 0:19 · VS Code: give chat the debug snapshot

VS Code 1.150 lets you attach a snapshot from a paused debug session to chat. It can include the call stack and variables at that moment. It doesn’t hand the assistant control of the live debugger. If you want to see whether this saves time, try it on a small local bug with dummy data. Check what’s in the snapshot before you share it.

### 0:45 · GitHub Copilot: fewer round trips

GitHub opened an opt-in preview for chaining tool calls in Copilot. Rather than send a large response back to the model after every step, it can run several dependent calls and return a smaller result. That could help on predictable jobs. I’d try the same read-only task with and without the preview, then compare the answer, time, and usage. A smaller response isn’t a win if you need another pass to get the facts right.

### 1:15 · TypeScript: test the release candidate

TypeScript 7.1 is out as a release candidate. It adds an ES2026 target and library, and the TypeScript team reports speed and memory improvements. If you own a build, run your normal type checks on a branch and see what actually changes. I wouldn’t move a production build just because the release candidate is out.

### 1:40 · One More Byte

One More Byte: the debugger has one feature I wish more meetings had. A pause button. Thanks for listening.

## Sources

- [VS Code 1.150 release notes](https://code.visualstudio.com/updates/v1_150)
- [GitHub Copilot programmatic tool calling preview](https://github.blog/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/)
- [TypeScript 7.1 release candidate](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)
