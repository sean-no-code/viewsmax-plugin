# ViewsMax for Claude

Post once and publish everywhere: YouTube, TikTok, X, LinkedIn, Threads, Instagram and Bluesky. Find the videos that massively outperformed their channel first, remake them for your niche, then plan the week, all from a conversation with Claude.

## Try it in 60 seconds

You need a ViewsMax account (free to start; create one on the ViewsMax website).

1. Add the plugin (see your app below) and sign in when Claude asks.
2. Say **"Start with ViewsMax"** (in Claude Code: `/viewsmax:start`). Claude checks your accounts and does one of two things:
   - **Accounts connected:** give it one idea. It writes the post for X, LinkedIn, Threads and Bluesky, shows you each version, and publishes to all of them after you say yes.
   - **Nothing connected yet:** pick one. Tell it what you make content about and it shows the videos that beat their channel's average in your niche. Or give it one idea and it drafts your first post for X, LinkedIn, Threads and Bluesky, which you can review in the ViewsMax app under Posts before it goes live. Either way it gives you the link to connect your accounts (about a minute each). Say *connected* and it publishes your first post everywhere.
3. Then say **"plan the rest of the week"** and approve the 3 to 5 posts it drafts.

Posting is public, so Claude always shows you the post and waits for a yes. Drafts can also be reviewed in the ViewsMax app under Posts.

## Make it a weekly habit

Ask Claude once a week: "Draft this week's ViewsMax posts from my best-performing post and my saved outliers, spread them across my accounts, and show me what to approve." To automate the reminder, Claude Code Desktop and Cowork can run that as a local scheduled task ("every Monday at 9am, ..."), and claude.ai Pro and Max can run it as a cloud routine with `/schedule`. Keep it on drafts; approve before anything publishes.

## Add it to Claude

**claude.ai, Claude Desktop and Cowork:** add ViewsMax from the Claude plugin directory (Customize, then Plugins). Open the plugin's Connectors tab and select Connect. Plugins sync with your claude.ai account, so it also appears in Claude Code.

**Claude Code:** once the plugin has synced, run `/mcp`, select viewsmax, and sign in. Skills appear as `/viewsmax:start`, `/viewsmax:publish-post`, and so on.

### Already using the ViewsMax connector?

Nothing changes. The plugin uses the same server, so in claude.ai, Desktop and Cowork its Connectors tab already shows Connected and the skills work right away. In Claude Code you may see the plugin's own ViewsMax server listed as needing authentication in `/mcp`; the skills still work through your connector, and signing in to it once removes the notice. Don't also add the server by hand; that creates a duplicate that needs its own sign-in.

## What you need

| To do this | You need |
|---|---|
| Research outliers, get AI breakdowns, draft posts, save videos to your library | A ViewsMax account. Nothing else. |
| Publish or schedule posts | A ViewsMax account **and** the social accounts you post to, connected under **Dashboard, Connections**. X, LinkedIn, Threads and Bluesky post text with no media; TikTok, Instagram and YouTube need a video or image at a public URL. |

## What's included

**Connection:** one remote MCP server, run by ViewsMax, which asks you to sign in the first time it is used.

**Skills:**

| Skill | What it does |
|---|---|
| `start` | Checks your accounts, gets you a first result, and sets up your first cross-post. |
| `publish-post` | Writes, schedules, or publishes a post to your connected accounts and reports whether it published. |
| `plan-content-calendar` | Shows what's scheduled for a period, builds a week of posts from one idea, and moves or cancels scheduled posts. |
| `research-outliers` | Finds videos that far outperformed their channel's average, explains why, drafts your version, and saves them to your library. |

Outlier research covers YouTube by topic search; TikTok and Instagram videos are added individually by URL or creator handle. A topic that has never been searched takes 1 to 2 minutes the first time.

## What the server's tools can do

The ViewsMax server's tools act on your ViewsMax account and on the social accounts you connected to it. In plain words, they can send, publish, delete and change access:

- **Publish and send:** `create_post` and `update_post` can publish a post immediately, or schedule it to publish later, on your connected YouTube, TikTok, X, LinkedIn, Threads, Instagram, Facebook, Bluesky, Pinterest and Telegram accounts. They can also send follow-up comments and replies under a published post. Published posts are public and can't be edited afterwards.
- **Delete:** `delete_post` deletes a post from ViewsMax, whether draft, scheduled or published; it does not remove content already live on a platform. `remove_saved_outlier` deletes a saved video from your library.
- **Change access:** `disconnect_account` disconnects a social account from ViewsMax, and scheduled posts to that account then fail. Connecting an account is never done by a tool: `get_connect_url` only returns a link, and you approve access yourself in the browser.
- **Create and change your data:** `create_pinterest_board` creates a public board on your Pinterest account. `upload_media` copies an image or video from a public URL to ViewsMax storage. `save_outlier` saves a video to your library. `search_outliers`, `fetch_outlier` and `generate_outlier_breakdown` start background research jobs, and pulling in a creator's videos adds that creator to your competitor list.
- **Only on a plan with Monetization:** accounts on such a plan are also given `create_offer`, `update_offer` and `create_tracking_link`, which create and edit offers and tracked links, and `delete_offer`, which deletes an offer and stops its links being tracked. Other accounts are not given these tools.
- **Pay:** nothing. No tool makes a payment, charges a card, or changes your plan or billing.
- **Read only:** every other tool only reads your accounts, posts, statistics and outlier research.

The skills tell Claude to show you the post and wait for a yes before publishing or scheduling, and to confirm before deleting anything. Your Claude permission settings decide whether each tool call also needs your approval.

## Example prompts

- "Start with ViewsMax"
- "Post this to all my accounts: <your caption>"
- "Find outlier videos about <your niche> and draft my version for X and LinkedIn."
- "Plan and schedule this week's posts across my accounts."
- "Why did this video blow up? Break down the hook and structure: <link>"

## Troubleshooting

- **Claude says ViewsMax needs to sign in, or the tools aren't available:** in Claude Code run `/mcp`, select viewsmax, Authenticate; in claude.ai open Customize, Connectors, ViewsMax, Connect. Sign-in can't be completed in a non-interactive session.
- **Claude says an account isn't connected:** open the Connections page in your ViewsMax dashboard, click Connect next to the platform, then tell Claude *connected*.
- **A platform isn't listed or a post can't go to it:** connect that account in ViewsMax under **Dashboard, Connections**, then ask again.
- **A post failed:** ask Claude "Did that post publish?" It shows the reason for each platform, such as an account that needs reconnecting.
- **Claude can't reach ViewsMax:** reconnect ViewsMax from Claude's connector settings and sign in again.
- **Plans and billing:** these are managed on the ViewsMax website, not through Claude.

## What it sends and where

- The plugin is four skills and one connection to the ViewsMax server, over HTTPS. Nothing in it runs on your computer.
- Each tool call acts on your own ViewsMax account. Claude asks before publishing, and asks you to choose privacy settings where a platform needs them. See **What the server's tools can do** above for the tools that publish, delete or change access.
- Posts you publish go from ViewsMax to the social accounts you connected.
- Every tool call is recorded in your ViewsMax activity log (**Settings, AI Assistant Access**).

## Privacy and support

The privacy policy, the setup guide and the support contact are on the ViewsMax website, linked from this plugin's listing.

## License

MIT. See the LICENSE file.
