---
name: social-media-scheduling
description: Draft, schedule and publish social media posts from one conversation with Postonus, a social media scheduler for LinkedIn, X (Twitter), YouTube, Bluesky, Reddit, Telegram, Discord, Tumblr and Google Business Profile. Use when the user wants to write, plan, schedule, cross-post, thread, reschedule or publish a social post, attach an image or video to one, find the best time to post, or see what is in their content calendar or queue. Triggers on social media scheduler, schedule a post, post to LinkedIn, post to Instagram, cross-post, content calendar, social media automation, best time to post, Postonus.
---

# Social media scheduling

Use Postonus to write and schedule social posts. The user's words are the deliverable.

## Connect

Use the first of these that works:

1. The Postonus MCP tools (`list_channels`, `save_draft` and the rest) are available. Use them.
2. The `postonus` command is installed. Run `postonus whoami`, then use the commands under "CLI".
3. Neither is available. Tell the user that this skill needs a [Postonus account](https://postonus.com/en?utm_source=skills.sh&utm_medium=agent-skill) (14-day trial, no card) with a connected channel, and offer the setup that fits their assistant:
   - Claude Code: `claude mcp add --transport http postonus https://app.postonus.com/api/mcp`, then `/mcp` to sign in.
   - Other MCP clients: add `https://app.postonus.com/api/mcp`. Steps for each client: https://postonus.com/docs/mcp/connect
   - Terminal: `npm install -g @postonus/cli`, then `postonus login`. Needs Node.js 22.12 or newer.

Ask before you install anything. Sign-in happens in the browser: never ask the user to paste a password or an API key into the chat. While the user sets up, you can still write the copy.

## Workflow

1. Call `list_channels` first. It gives each channel's `id`, `username`, `maxChars` and `supportsThreads`. Two channels on one platform differ by `username`.
2. To draft, call `save_draft`. Use it whenever the user has not given a time. Show the user the copy and the dashboard link it returns. Write full, plain sentences. Do not write slogan fragments such as "One idea. Every channel." or "No X. No Y.", unless the user wrote them. Make it sound like the user typed it: open with a moment, a number or a question, keep one specific detail, and give each post a different shape from the last one. Do not bring up what a product lacks unless the user asks for it, and never claim what it does not do.
3. Schedule only after the user approves. Call `schedule_draft` for a saved draft. Call `schedule_post` when the time is known. For "best time", call `get_best_times` and use a time it returns. When the user asks to post now, call `schedule_post` with `publishNow`.
4. Target with `channelIds`. `platforms` posts to every channel on that platform, including a second account.
5. When copy is over a channel's `maxChars`: tighten wording only if no fact, number, link or example is lost, and say what you changed. Otherwise send a `thread`; segments publish as a real reply chain. Channels that cannot thread get the segments joined into one post. For a channel that cannot thread and is still over its limit, put shorter copy for it alone in `perChannelContent` and name that channel in your reply.
6. For images or video, use `import_media` for a public URL, or `create_media_upload` then `complete_media_upload` for a local file. Attach the result with `edit_post`.
7. To change or cancel a post, use `edit_post` or `delete_post`. Check the queue with `list_queue`; filter it by `platforms`, `search`, or a send-time window (`scheduledFrom`, `scheduledTo`). Read one post with `get_post`. For a failed channel, tell the user its `failureReason`, then use `retry_schedule` once the cause is fixed.

## Generate an image or video, then post it

1. Make the image or video with the generation tool the user already has. Show it to the user.
2. Bring it into Postonus: `import_media` for a public URL, or the two upload tools for a local file.
3. `save_draft` with the copy and the returned `mediaId` in `media`.
4. `schedule_draft` after the user approves the copy and the media together.

Instagram, TikTok, YouTube and Pinterest posts always need media. Reddit needs `settings.reddit.subreddit`. TikTok direct posts need `settings.tiktok.privacyLevel`: ask the user, never pick it for them.

## CLI

```bash
postonus channels list --json
postonus post "Doors open at 9 on Saturday." --to linkedin,bluesky --draft
postonus queue schedule <postId> --optimal
postonus post --file post.md --channel <id> --at 2027-03-02T09:30:00Z
postonus post "New menu" --to instagram --media ./menu.jpg --draft
postonus best-times --to linkedin
postonus queue list --json
```

Times are RFC 3339 with an offset. Add `--dry-run` to run every server check and save nothing. `--thread-file` reads a thread with segments separated by a line of `---`.

## Rules

Do not publish or schedule a post the user has not approved. Do not schedule a time in the past. If a call is refused, tell the user the reason it names and offer a fix. If a workspace holds agent posts for review, the result says `review: "pending"`; tell the user a teammate must approve it.

For X only, see the `twitter-scheduler` skill. To turn one long piece into many posts, see `content-repurposing`.
