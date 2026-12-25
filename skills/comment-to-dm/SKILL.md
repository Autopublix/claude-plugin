---
name: comment-to-dm
description: Create, edit, turn on or turn off AutoPubliX automations that reply to Instagram or Facebook comments and send a DM, such as "comment MENU and get the link". Use when the user mentions comment-to-DM, auto-DM, keyword replies or AutoPubliX automations.
---

# AutoPubliX comment-to-DM automations

An active automation sends public replies and private messages to real people. Always create a draft, and activate it only after the user has approved the final setup.

## Collect first

- The Instagram account or Facebook page
- Which post or reel: a specific one, or any
- The trigger keyword or keywords
- The DM text, and the link to send if there is one
- The public comment reply, if wanted

Ask only for what is missing. Never make up a link, price or offer.

## 1. Find the post or reel

Call `list_connected_accounts`. For a specific post or reel, call `list_recent_posts_for_trigger` with `platform` and the chosen `accountId` (Instagram) or `pageId` (Facebook). Confirm the right one with the user by its caption or permalink. Skip this lookup for "any post" or "any reel".

## 2. Create the draft

Call `create_automation`:

| Field | Value |
|---|---|
| `platform` | `Instagram` or `Facebook` |
| `platformKey` | `instagram` or `facebook` |
| `templateType` | `instagram-post-comment-to-link`, `instagram-reel-comment-to-link`, or the `facebook-` versions |
| `connectedAccount` | Instagram: `{ "id": accountId }`. Facebook: `{ "id": pageId, "pageId": pageId }` |
| `commentsOn` | `{ "selectedOption": "a specific post", "selectedMediaId": "POST_ID" }` |
| `links` | `[{ "title": "View menu", "url": "https://example.com/menu" }]`, only if the user gave a link |
| `includesSpecificWords` | `{ "enabled": true, "specificWords": ["MENU"] }` |
| `replyToComments` | `{ "enabled": true, "replyMessages": ["Sent! Check your DMs."] }`, or `{ "enabled": false }` |
| `openingDMText` | First message, up to 500 characters |
| `dmWithLinkMessage` | Message that carries the link |
| `status` | `draft` |

- `selectedOption` is `a specific post` or `any post` for post templates, and `a specific reel` or `any reel` for reel templates. Leave out `selectedMediaId` for the "any" options.
- **Without `commentsOn`, the automation never runs.**
- Always send both `openingDMText` and `dmWithLinkMessage`. If they are missing, generic default text is saved.
- To change a draft, use `update_automation` with only the changed fields. `links` replaces the whole list. Never put `status` in that patch.

## 3. Confirm the setup

Call `get_automation` and check the target, keywords, messages and links against what the user asked for.

Tell the user that a comment must match a keyword exactly. Capital letters do not matter, but "MENU please" does not match "MENU". Suggest adding common variations as separate keywords.

## 4. Activate

Show the account, post, keywords, replies, DM and link. After a clear yes, call `set_automation_status` with `active`. Use `inactive` to turn it off.

Mention that people who comment will start receiving messages straight away.

## When something fails

- `ACCESS_REQUIRED` for `automations:activate`: the user must reconnect and tick that permission on the consent screen, or turn the automation on from its `openUrl`.
- A conflict about an "any" trigger: another automation already covers any post or reel on that account. Offer a specific post, or let the user edit the other one.
- Plan or monthly DM limit: pass on the message. Do not look for a way around it.
- Quick-reply, live-stream, custom and moderation automations need a Creator or Growth plan. Set those up in the dashboard.
- Deleting automations is not available here.
