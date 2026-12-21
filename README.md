# active-search

An agent skill that makes your agent check the live web and X before it specs anything.

Models stop learning when training ends. Agent infra, SDKs and APIs change every week. So an agent speccing from memory is speccing in the past. This skill makes it search first, then write down what it checked and when.

## What it uses

- **Web search:** Keenable (our pick: fresh index, keyless MCP at `https://api.keenable.ai/mcp`), or any search you already have
- **Images:** Firecrawl, to pull the publisher's real images and charts off pages
- **X:** Grok CLI, where developer discussions land first
- **Or one key for the lot:** treg or Composio's instant API

## Install

Easiest: paste this into Claude (or any agent):

```
Install the active-search skill from https://github.com/ArchieeR/active-search. Download SKILL.md into my skills folder (for Claude Code: ~/.claude/skills/active-search/SKILL.md), then tell me what it does and what I need to connect (Keenable, Grok CLI, Firecrawl).
```

Or by hand in Claude Code:

```
mkdir -p ~/.claude/skills/active-search
curl -fsSL https://raw.githubusercontent.com/ArchieeR/active-search/main/SKILL.md -o ~/.claude/skills/active-search/SKILL.md
```

Other harnesses: put `SKILL.md` wherever your agent loads skills from.

Grok CLI needs signing in on the machine your agent runs on. See "X: Grok CLI" in `SKILL.md`.

## Coming soon

A checked, dated map of agent infrastructure over the aldr.md MCP. When it's live, the skill reads it first.

Made by [@archieldroberts](https://x.com/archieldroberts).
