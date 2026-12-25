# AutoPubliX plugin for Claude

Work with your AutoPubliX account from Claude: check connected social accounts, draft, schedule and publish posts, manage your Media Library, and set up comment-to-DM automations. You need an AutoPubliX account from [autopublix.com](https://autopublix.com).

## What is included

| Skill | Use it for |
|---|---|
| `account-overview` | Connected accounts, scheduled posts, automation numbers, best time to post |
| `social-post` | Drafting, editing, scheduling and publishing posts for Instagram, Facebook, X, LinkedIn and Threads |
| `comment-to-dm` | Automations that answer comments and send a DM |

The plugin also connects Claude to the AutoPubliX MCP server at `https://mcp.autopublix.com/mcp`. It contains no scripts, hooks or local programs.

## Connect

1. Install the plugin and connect the AutoPubliX server. In Claude Code, run `/mcp` and choose it.
2. Sign in to AutoPubliX in the browser.
3. Choose the permissions and select **Allow**.

Publishing or scheduling posts and activating automations are optional permissions and start unticked. Only the account owner can connect. You can disconnect at any time in AutoPubliX under **Settings > MCP server**.

## Try it

- "What is connected on my AutoPubliX account?"
- "What is scheduled this week?"
- "Draft an Instagram post with my latest photo."
- "Schedule that draft for Friday at 6 pm."
- "Create a comment-to-DM automation for the word MENU as a draft."

## What it can change

Drafts are the default. Claude is instructed to ask before publishing or scheduling a post or activating an automation, because these reach real people. Deleting posts and billing changes are not available through this plugin.

## Data

- **Sent to AutoPubliX:** the requests Claude makes for you, including captions, message text, media files or links, and automation settings.
- **Returned to Claude:** your profile details (such as name, email, phone and business details), plan, timezone, connected account names and ids, posts, media links, and automation settings and statistics.
- **Sent onward by AutoPubliX:** posts you publish and automation replies go to the social networks you connected.
- **Activity log:** AutoPubliX records each tool call, its result and the id of the item it changed. Log entries are kept for 90 days.
- **Sign-in:** uses OAuth. This plugin contains no passwords, tokens or API keys.

See the [privacy policy](https://autopublix.com/privacy-policy) and [terms of service](https://autopublix.com/terms-of-service).

## Help

[Documentation](https://docs.autopublix.com/mcp) · [Contact support](https://autopublix.com/contact)
