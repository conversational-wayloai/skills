# Waylo Voice skills

Skills and the MCP server that let an AI agent work in Waylo Voice.

| Skill | What it does |
| --- | --- |
| `agent-phone` | Give an agent a phone number: a voice agent with its own US number that answers calls, places calls, and reports what was said. |

## What the MCP server's tools can do

The plugin connects to the Waylo Voice MCP server at https://api.waylovoice.ai/mcp. Its tools act in your Waylo Voice account with your own role. They can:

- **Send:** place real phone calls, speak in a live call, submit your business details to Twilio for caller ID review, and resend call results to an address you already saved.
- **Publish:** put agent and tool changes live for real callers.
- **Pay:** buy phone numbers, billed monthly, and place calls. Both use your account credit.
- **Connect:** bring in a number from your own Twilio account, which points its calls to Waylo Voice. They can also set the US phone number that an agent transfers callers to.
- **Delete:** erase transcripts, documents, a person's call records, your business profile, or a whole workspace. Releasing a phone number is permanent. They can also end a live call.
- **Change access:** add, replace or turn off saved credentials, provider keys, signing secrets, phone connections and workspaces.

They can't add or change the address of an outside server, web page or destination. An admin adds those in Waylo Voice, and the tools only use the ones already saved. During calls, your agents can send information to those saved services. The tools also can't create or revoke API keys, add or remove members, or edit the organization's profile.

The `agent-phone` skill asks you before anything that costs money or can't be undone.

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
