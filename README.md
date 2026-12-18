# Hatbox SEO Spy

Find out what people actually search for and who takes that traffic on page one, so you know exactly what to write to get found on Google.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/seo
```

Type it with the slash: `setup tryhatbox seo` (no slash) doesn't work. The web address works too:
`set up hatbox - tryhatbox.com/seo`.
It asks for your email, connects SEO Spy and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/seo](https://tryhatbox.com/seo).
Claude Code plugin: `/plugin marketplace add tryhatbox/seo`, then `/plugin install hatbox-seo@hatbox-seo`, then say
`set up hatbox seo spy`.

## What you can ask

- "I want more people finding my site on Google. Who's on page one for 'standing desk' right now, and what do those pages have that mine doesn't?"
- "Why does my competitor show up on Google before me for 'family dentist Denver'? Show me who ranks and what they do differently."
- "Give me 20 keywords around 'low acid coffee' I could actually rank for, with real monthly searches, easiest first."

## How it works

SEO Spy is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 1 credit for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:seo:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/seo) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
