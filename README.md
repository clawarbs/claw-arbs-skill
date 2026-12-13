# Claw Arbs skill for AI agents

An [Agent Skill](https://agentskills.io/) that tells AI agents (OpenClaw, Claude, Codex and other apps that read `SKILL.md` files) when and how to use [Claw Arbs](https://clawarbs.com/ai-agents/) for value betting, arbitrage and market making on Kalshi, Polymarket, Polymarket US, MagicMarkets, SX Bet, Predict.fun, sportsbooks and any other market you want.

The skill is instructions only: no scripts, no code to run, and it never asks for passwords or keys. The betting happens in the Claw Arbs desktop app, through the MCP server built into it. Every change your AI agent prepares waits for your approval in Claw Arbs, new agents start on paper, and the AI never sees your keys or moves your money.

## Install

- **With the skills CLI (Claude Code, Codex, Cursor and many more):** `npx skills add clawarbs/claw-arbs-skill`
- **OpenClaw:** copy the `skills/claw-arbs` folder into your workspace's `skills` folder.
- **Claude Code:** copy the `skills/claw-arbs` folder into `~/.claude/skills/`.
- **Codex:** copy the `skills/claw-arbs` folder into `$CODEX_HOME/skills/` (usually `~/.codex/skills/`).
- **Other apps that support Agent Skills:** copy the `skills/claw-arbs` folder into the app's skills folder.

Then install Claw Arbs and turn on its Assistant (MCP Server), as the skill explains. New members can start with a 7-day free trial.

## Links

- Claw Arbs for AI agents: https://clawarbs.com/ai-agents/
- MCP server setup guide: https://clawarbs.com/blog/ai-betting-assistant/
- Responsible gambling: https://clawarbs.com/responsible-gambling/

Betting and trading can lose money, and nothing here is financial advice. For adults, where betting is legal.
