---
title: Reverse Engineering Directive (REA)
tags:
  - reverse-engineering
  - mcp
  - tooling
  - directive
---

# Reverse Engineering Directive (REA)

When we want to understand how a feature works in an app we do not have the source for, we investigate it with REA (Reverse Engineer Anything) instead of guessing or rebuilding from scratch. Binding in every IDE on this machine; the authoritative text lives in the workspace `AGENTS.md`, section "Universal Reverse Engineering Directive (REA)".

#reverse-engineering #mcp #directive

## What REA is
- One MCP server plus CLI (`rea`, npm package `rea-agents`, MIT, source `github.com/morluto/rea`) with 207 tools across native binaries, JavaScript and Electron apps, .NET assemblies, Go and Rust binaries, Android packages, websites, network captures, SQLite databases and firmware.
- Analysis runs locally. Every result is an Evidence record with its location, confidence, limitations and unknowns, which fits the [[Zero Hallucination Directive]].
- The `reverse-engineer-anything` skill tells the agent which tool to call first for each target type.

## How it is installed here (2026-10-16)
- `npm install --global rea-agents@6.5.0`; the MCP entry runs `node <global npm>/rea-agents/scripts/rea.mjs mcp`.
- Registered for Claude Code, Antigravity, ZCode, Gemini CLI and Codex. Skill copies in `~/.agents/skills`, `~/.claude/skills`, `~/.gemini/config/skills`, `~/.zcode/skills`.
- Not registered: VS Code (the Claude Desktop MSIX sandbox redirects AppData writes, so run setup from a plain terminal), Claude Desktop (must be fully quit during setup).
- No native decompiler configured yet. Ghidra 12.1.x via `GHIDRA_INSTALL_DIR` is the free option; IDA and Hopper need a legal license.

## The workflow
1. Route the target with the skill (ASAR or Electron folder, APK, .NET DLL, native EXE, website, capture).
2. Collect Evidence with REA and read its limitations before drawing conclusions.
3. Explain the mechanism with evidence citations.
4. Rebuild the behavior cleanly in our own codebase and style. Recovered code is reference only.
5. Report to `reports/rea/` in the project and journal it.

## Boundaries
- Only targets Lex owns or is authorized to examine, for learning, interoperability or designing our own product. See [[Copyright and Legal Compliance Directive]].
- Skip REA when we already have the full source; normal code reading is faster.
- The directive linter (`tools/lint_directives.py`) skips this vendor skill, because REA's own `rea doctor` verifies the installed copy and edits would break that check.

## Related
- [[Agent Skills]]
- [[Severus Development Process]]
- [[Security-First Deployment Gate]]
- [[Continuous Evolution]]
