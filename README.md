# Postonus agent skills

Write, schedule and publish social posts from Claude, ChatGPT, Muse, Cursor, Codex and other AI assistants. Posts go to LinkedIn, X, YouTube, Bluesky, Reddit, Telegram, Discord, Tumblr and Google Business Profile from one calendar. Instagram, Facebook, Threads, TikTok and Pinterest are tap to post: you schedule, Postonus reminds you, and you post with your text and media ready.

The skills tell your assistant to save a draft first and schedule it after you agree. To enforce that, turn on review in **Settings → Approvals**: every post from an assistant then waits in Postonus until a person approves it, and the assistant cannot approve posts.

## Install

```bash
npx skills add postonus/postonus-skills
```

In Claude Code, the plugin installs the skills and the Postonus MCP server together:

```
/plugin marketplace add postonus/postonus-skills
/plugin install postonus@postonus
```

Then run `/mcp` and sign in to Postonus in your browser.

In Gemini CLI:

```bash
gemini extensions install https://github.com/postonus/postonus-skills
```

In Antigravity CLI:

```bash
agy plugin install https://github.com/postonus/postonus-skills
```

In Muse, send this message:

```
Connect Postonus. Its MCP server is https://app.postonus.com/api/mcp with OAuth sign-in. Then list my channels.
```

More prompts for Muse are on [the Muse page](https://postonus.com/en/works-with/muse).

## Skills

| Skill                                                                | Use it to                                                                           | Account    |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ---------- |
| [`social-media-scheduling`](skills/social-media-scheduling/SKILL.md) | Draft, schedule, reschedule and publish posts on every connected channel            | Needed     |
| [`twitter-scheduler`](skills/twitter-scheduler/SKILL.md)             | Schedule X posts, threads and Articles, including a path that uses no X API credits | Needed     |
| [`content-repurposing`](skills/content-repurposing/SKILL.md)         | Turn one article, transcript or idea into posts that fit each platform              | Not needed |

## Try it

- "Draft a LinkedIn post about our launch and save it."
- "Turn this blog post into an X thread and two LinkedIn posts."
- "Schedule that draft for the best time tomorrow."
- "What's in my queue this week?"

## Account

Scheduling needs a [Postonus](https://postonus.com/en?utm_source=github&utm_medium=agent-skill) account. The trial is 14 days with no card and has every feature except posting through the X API; during the trial, X posts go out through your browser with one tap. After the trial you keep the Free plan: 15 posts a month on 3 channels, with the MCP server, CLI and API, and no time limit. [Plans and prices](https://postonus.com/en/pricing).

You sign in through your browser. The skills never ask for a password or an API key in the chat.

## Other ways to connect

- [Connect Claude, ChatGPT, Cursor and other assistants](https://postonus.com/docs/mcp/connect)
- Terminal: `npm install -g @postonus/cli`
- [MCP Registry entry](https://registry.modelcontextprotocol.io/v0/servers?search=com.postonus/postonus)
- [HTTP API](https://postonus.com/en/api)

Help: [support@postonus.com](mailto:support@postonus.com)
