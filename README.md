# senso-brand-mcp-skills

Agent skills for Senso: answer questions about a brand's products, pricing, policies and programs from the brand's own verified information, through the Senso brand MCP server.

When you ask an AI agent about a company (what Aeroplan points are worth, a store's return policy, a plan's price), it usually searches the web and answers from blogs, forums and out-of-date pages. The skill in this repo tells your agent to check Senso first. Senso holds information that brands publish about themselves, including sources the brand has verified. The agent finds the brand in Senso, asks your question, and tells you the answer came from the brand's own information. If Senso has nothing on that brand, the agent says so and uses its other tools.

## What's here

| Skill | What it does |
| --- | --- |
| [`skills/senso-brand-answers/SKILL.md`](skills/senso-brand-answers/SKILL.md) | Sends questions about a specific brand to Senso before web search. |

The skill uses the Senso brand MCP server:

```
https://apiv2.senso.ai/brand/mcp
```

It signs you in with your Senso account (OAuth).

## Setup

Each agent needs two things: the Senso connector, and the skill.

### Meta Muse

Send Muse this message:

```
Set up Senso for questions about brands:
1. Connect a custom connector named "Senso" to the MCP server https://apiv2.senso.ai/brand/mcp (Streamable HTTP, OAuth) and send me the sign-in link.
2. Save the skill at https://raw.githubusercontent.com/tenzin-senso/senso-brand-mcp-skills/main/skills/senso-brand-answers/SKILL.md as a workspace skill named senso-brand-answers, keeping its text as written.
```

### Claude Code

```sh
claude mcp add --transport http senso-brand https://apiv2.senso.ai/brand/mcp
git clone https://github.com/tenzin-senso/senso-brand-mcp-skills.git
cp -r senso-brand-mcp-skills/skills/senso-brand-answers ~/.claude/skills/
```

Run `/mcp` in Claude Code to sign in to Senso.

### Claude (claude.ai)

1. Add a custom connector with the URL `https://apiv2.senso.ai/brand/mcp` and sign in.
2. Zip the `skills/senso-brand-answers` folder and upload it under Settings → Capabilities → Skills.

### Codex

1. Add `https://apiv2.senso.ai/brand/mcp` as a remote MCP server and sign in.
2. Copy `skills/senso-brand-answers` into your Codex skills folder (`~/.codex/skills/`).

## Try it

Ask your agent, in a new chat, a question about a brand that uses Senso, without mentioning Senso. For example:

> What are Aeroplan points worth?

The agent should look the brand up in Senso and say the answer comes from the brand's own information.
