# Waylo Voice skills

Skills and the MCP server that let an AI agent work in Waylo Voice.

| Skill | What it does |
| --- | --- |
| `agent-phone` | Give an agent a phone line: a voice agent with its own number that answers calls, places calls, and reports what was said. |

## Install

### Claude Code: the plugin

The plugin brings the skills and the Waylo Voice MCP server.

```
/plugin marketplace add conversational-wayloai/skills
/plugin install waylo-voice@waylo-voice
```

### Other agents: the skills

```
npx skills add conversational-wayloai/skills --skill agent-phone
```

Then add the Waylo Voice MCP server to your agent: [Connect](https://docs.waylovoice.ai/mcp-server/connect).

Either way, create an account in the [web app](https://app.waylovoice.ai/signup) first. The MCP server signs in through the browser.

## Environment

- Web app: https://app.waylovoice.ai
- MCP server: https://api.waylovoice.ai/mcp
- Docs: https://docs.waylovoice.ai

## Layout

```
.claude-plugin/marketplace.json   Marketplace manifest
.claude-plugin/plugin.json        Plugin manifest
.mcp.json                         Waylo Voice MCP server
skills/<name>/SKILL.md            One folder per skill
```
