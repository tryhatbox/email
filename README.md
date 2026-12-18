# Hatbox Email Writer

Get the real email of the person who can say yes, checked so it won't bounce, plus a short personal email that gets replies.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/email
```

Type it with the slash: `setup tryhatbox email` (no slash) doesn't work. The web address works too:
`set up hatbox - tryhatbox.com/email`.
It asks for your email, connects Email Writer and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/email](https://tryhatbox.com/email).
Claude Code plugin: `/plugin marketplace add tryhatbox/email`, then `/plugin install hatbox-email@hatbox-email`, then say
`set up hatbox email writer`.

## What you can ask

- "I want a reply from the founder of ridge.com. Find their work email, check it's real, and write a 60-word email they'd actually answer."
- "Find the owners of 10 med spas in Austin, get emails that won't bounce, and write a 3-email sequence offering a free Google reviews audit."
- "Read gymshark.com and write me 3 subject lines and a 70-word cold email their marketing lead would reply to."

## How it works

Email Writer is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 2-3 credits for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:email:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/email) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
