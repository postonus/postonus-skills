---
name: twitter-scheduler
description: Write and schedule X (Twitter) posts, threads and X Articles with Postonus. Use when the user wants to schedule a tweet, write or schedule a Twitter thread, post to X, attach media to a tweet, publish an X Article, or schedule X posts without paying for the X API. Triggers on tweet scheduler, schedule a tweet, post to twitter, post to X, twitter thread, x thread, twitter automation, X Article.
---

# X (Twitter) scheduler

This skill needs a Postonus account with an X channel. If the Postonus MCP tools and the `postonus` command are both missing, follow the setup at https://postonus.com/docs/mcp/connect or run `npm install -g @postonus/cli` and `postonus login`. Ask before you install anything.

## Write

- A post holds 280 characters and up to 4 media items.
- Put one idea in one post. Open with the result, the number or the moment, not with "I'm excited to".
- Use a thread when the idea needs steps or evidence. Each segment must make sense alone, and the first must earn the second. Split where the thought ends, not where the count ends.
- Write full, plain sentences. Do not write slogan fragments such as "One idea. Every channel." or "No X. No Y.", unless the user wrote them. Make it sound like the user typed it: open with a moment, a number or a question, keep one specific detail, and give each post a different shape from the last one. Do not bring up what a product lacks unless the user asks for it, and never claim what it does not do.
- Keep every fact, number and link the user gave. Add none of your own.

## Choose the delivery

|                            | `API` (default)                 | `BROWSER`                                                           |
| -------------------------- | ------------------------------- | ------------------------------------------------------------------- |
| Who presses Post           | Postonus, at the scheduled time | The user, from a one-tap reminder or the Postonus browser extension |
| X credits                  | Yes                             | 0                                                                   |
| In the 14-day trial        | No                              | Yes                                                                 |
| Threads and first comments | Yes                             | No                                                                  |

A plain API post costs 1 X credit. A link costs more, and `settings.twitter.linkHandling` controls how much: `first_reply` moves it to the first reply (2 credits, the default), `plain_text` makes it unclickable (1), `keep_live` leaves it in the post (13). Tell the user before you use `keep_live`.

## Schedule

With the MCP tools: `list_channels`, then `save_draft` with `content` or `thread`, show the copy, and `schedule_draft` after the user approves. Set `delivery: "BROWSER"` for the 0-credit path.

With the CLI:

```bash
postonus post "We cut our build from 9 minutes to 2." --to x --draft
postonus queue schedule <postId> --optimal
postonus post --thread-file thread.md --to x --at 2027-03-02T09:30:00Z --dry-run
postonus post "We cut our build from 9 minutes to 2." --to x --delivery browser --at 2027-03-02T09:30:00Z
```

A thread file separates segments with a line of `---`.

## X Articles

Set `settings.twitter.postType` to `"article"` and `settings.twitter.title` (1 to 100 characters). Put the Markdown body in `content`. `settings.twitter.coverMediaId` takes an imported image. Articles always use `BROWSER` delivery: the Postonus browser extension fills X's editor and the user presses Publish.

## Rules

Do not schedule or publish a post the user has not approved. Postonus does not automate likes, follows, replies or DMs. If the user asks for that, say so, and offer to draft a reply they can send.
