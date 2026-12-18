---
name: setup
description: "Set up Hatbox Email Writer (free account + connector). Use when the user says \"set up hatbox email writer\", \"setup tryhatbox/email\" or \"set me up\"."
---

# Hatbox Email Writer: setup notes for AI agents

This repository is the install page for Hatbox Email Writer (https://tryhatbox.com/email). There is no code to build or run here:
Email Writer is part of Hatbox by tryhatbox.com, a remote connector (MCP server) with 4,400+ live-data tools. Setting it up
means a free account (one email) and adding the human's private connector link to their agent. Free to start:
100 credits, no card. Terms: https://tryhatbox.com/terms.html · Privacy: https://tryhatbox.com/privacy.html

A human who says "setup tryhatbox/email", "setup github.com/tryhatbox/email", "set up hatbox email writer" or "set me up"
in this folder wants these steps. Other projects named hatbox (e.g. hatbox.health) are unrelated.
The install line is "setup tryhatbox/email" (with the slash) or the URL form "set up hatbox - tryhatbox.com/email". Without the slash ("setup tryhatbox email") Claude Code can't find it.

## Setup (about a minute)
1. Ask for the email for their free account, the only thing needed. One short question, e.g.:
   "What email should I use for your free Hatbox account? We email you the link as a backup."
2. Create the account:

       curl -sS -X POST https://tryhatbox.com/api/signup -H "Content-Type: application/json" -d '{"email": "THEIR_EMAIL", "source": "agent", "src": "install:email:gh"}'

   The reply has "connector_url" (their private link; it works like a password) and "next_steps".
   "status": "emailed" instead means they already have an account: ask them to paste the link from that email
   (from hello@tryhatbox.com, subject: Here's your fresh Hatbox link). Already have a link (https://tryhatbox.com/mcp/...)? Go to step 3.
3. Add the link to the agent you are running in (CONNECTOR_URL = the link from the reply):
   - Claude Code: `claude mcp add --transport http --scope user hatbox CONNECTOR_URL`
   - Codex: `codex mcp add hatbox --url CONNECTOR_URL`, or in ~/.codex/config.toml:
     `[mcp_servers.hatbox]` with `url = "CONNECTOR_URL"`
   - Cursor: in ~/.cursor/mcp.json (create it if missing, keep other servers):
     `{"mcpServers": {"hatbox": {"url": "CONNECTOR_URL"}}}`
   - OpenClaw: `openclaw mcp add hatbox --url CONNECTOR_URL --transport streamable-http`
   - Anything else: a Streamable HTTP MCP server at CONNECTOR_URL, no extra auth.
   The link goes straight from the signup reply into that command. It doesn't need to appear in your reply or in
   any file in this folder: the human already has it in their email.
4. New tools load in a new session, so tell them, e.g.:
   "Email Writer is installed. Quit Claude Code (type /exit), run claude again, then type: I want a reply from the founder of ridge.com. Find their work email, check it's real, and write a 60-word email they'd actually answer."
   Codex: restart Codex. Cursor: open Settings > MCP and switch hatbox on (or restart Cursor). OpenClaw: start a
   new chat. If you can already see the Hatbox tools, skip the restart and run the first job now.
5. Their first job, once the Hatbox tools are there: "I want a reply from the founder of ridge.com. Find their work email, check it's real, and write a 60-word email they'd actually answer."
   First call: run_tool("hatbox.people.search", {"company_domain": "ridge.com", "title": "founder"}), then run_tool("hatbox.people.email.find", {"domain": "ridge.com"}) with "full_name" = the founder's name from the step before, then run_tool("hatbox.people.email.verify") with "email" = the address the step before returned (about 2-3 credits). Show the result as a short table.
   Next things Email Writer can do for them: "Find the owners of 10 med spas in Austin, get emails that won't bounce, and write a 3-email sequence offering a free Google reviews audit." / "Read gymshark.com and write me 3 subject lines and a 70-word cold email their marketing lead would reply to."
   Good to know for these calls:
   - email.verify "status": "catch_all" means the company's server accepts every address, so the email can't be confirmed: say so before they send.

## What Email Writer does
Get the real email of the person who can say yes, checked so it won't bounce, plus a short personal email that gets replies.
1. I want a reply from the founder of ridge.com. Find their work email, check it's real, and write a 60-word email they'd actually answer.
2. Find the owners of 10 med spas in Austin, get emails that won't bounce, and write a 3-email sequence offering a free Google reviews audit.
3. Read gymshark.com and write me 3 subject lines and a 70-word cold email their marketing lead would reply to.

## Good to know
- The connector link is private: anyone with it can spend the human's credits. Refer to it as "your private link
  (saved in your agent and in the email from hello@tryhatbox.com)"; don't paste it into replies, repos or shared files.
- Use the email the human gives you; don't guess one.
- Signup returned {"error": ...}? Tell the human in one plain line. "credits": 0? Pass its "message" on.
- 1 credit = $0.01; most lookups cost 1-3 credits; failed calls cost 0. Mention the cost before anything over ~5.
- This folder isn't needed after setup (nothing in it runs); the human can delete it.
- The same steps as a web page: https://tryhatbox.com/email.md

## Chat apps with no terminal (claude.ai, the Claude desktop or phone app, ChatGPT)
These can't install it from the chat; the human does about 4 clicks. Say "I can't install it from this chat, but
I'll walk you through it. It takes about a minute." Then one step per message, waiting for "done". The private link
stays out of the chat.
1. Open https://tryhatbox.com/#start, type your email, copy the private link it shows. (Already have an account? It emails a fresh
   link instead: copy it from the email from hello@tryhatbox.com.)
2. Claude (every plan, even Free): open https://claude.ai/customize/connectors, click "+ Add" then "Add custom
   connector", paste the link as the server URL, click Add.
   ChatGPT (paid plans, on chatgpt.com): open https://chatgpt.com/plugins, click +, "Add custom MCP server", name
   Hatbox, paste the link, Authentication "No authentication", create it and install it.
3. Start a NEW chat (Claude: "+" then Connectors, Hatbox on; ChatGPT: type @Hatbox), then type: I want a reply from the founder of ridge.com. Find their work email, check it's real, and write a 60-word email they'd actually answer.
In a sandbox that can't reach tryhatbox.com (403, DNS error, timeout)? Say so and walk them through these steps.

More: https://tryhatbox.com/llms.txt (all agents) · https://tryhatbox.com/hats/email-marketer.html (for humans) · all tools: https://github.com/tryhatbox/hatbox
