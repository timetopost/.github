# TimeToPost

The social media scheduler that auto posts to 17 networks at your best time. From $12/mo.

Write the week once. TimeToPost picks the minute your audience is online and publishes from your own accounts.

**[Open TimeToPost](https://timetopost.co/?utm_source=github&utm_medium=org&utm_campaign=profile_readme)**

## What it does

- Publishes to your own accounts on Instagram, X, Bluesky, Mastodon, Pixelfed, Telegram, Tumblr, WordPress, Ghost, DEV, Write.as, Whop, Buttondown, TikTok, LinkedIn, Threads, and YouTube
- Best time to post, from your own audience
- One approval queue for every draft. Approve each post, or switch a workflow to autopilot
- Official [MCP server](https://github.com/timetopost/timetopost-mcp) so any assistant that supports MCP can draft and schedule posts after you sign in once
- Articles researched, written and published to your own site on the Growth plan
- Unlimited social accounts on every plan

## Official MCP server

The TimeToPost MCP server lets Claude, Cursor, ChatGPT and other MCP clients draft, queue and schedule posts. Hosted endpoint: `https://api.timetopost.co/mcp`. Docs: [timetopost.co/docs/mcp](https://timetopost.co/docs/mcp/?utm_source=github&utm_medium=org&utm_campaign=profile_readme)

```bash
claude mcp add --transport http timetopost https://api.timetopost.co/mcp
```

After you add it, sign in once in the browser. Call `whoami` and `get_capabilities` before drafting or scheduling.

## Repositories

- [timetopost/timetopost-mcp](https://github.com/timetopost/timetopost-mcp): official MCP server (MIT)

## Links

- Product: [timetopost.co](https://timetopost.co/?utm_source=github&utm_medium=org&utm_campaign=profile_readme)
- MCP docs: [Docs](https://timetopost.co/docs/mcp/?utm_source=github&utm_medium=org&utm_campaign=profile_readme)
