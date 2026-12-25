---
name: social-post
description: Write, draft, edit, schedule or publish social media posts through AutoPubliX for Instagram, Facebook, X, LinkedIn and Threads, including uploading images and videos. Use when the user wants to create, repurpose, update, schedule or publish a post.
---

# AutoPubliX social posts

Save a draft by default. Publish or schedule only when the user explicitly asks for it.

## Workflow

1. Call `list_connected_accounts`. If more than one account fits, ask which to use. Never guess or invent ids.
2. Get media into the Media Library if the post needs it (see below).
3. Write the caption within the platform limits.
4. Call `create_post_draft`. It validates first, so a separate `validate_post` is only needed for a check without saving.
5. Show the caption, accounts and media, and share the returned `openUrl`.

## Platform map

Each platform needs its own id field, filled from `list_connected_accounts`:

| Platform key | Id field | Value | Caption limit |
|---|---|---|---|
| `instagram` | `instagramAccountIds` | `accountId` | 2,200 |
| `facebook` | `pageIds` | `pages[].id` | 63,206 |
| `twitter` (X) | `twitterProfileIds` | `accountId` | 280 |
| `linkedin` | `linkedinProfileIds` | `accountId` | 3,000 |
| `threads` | `threadsAccountIds` | `accountId` | 500 |

```json
{ "instagram": { "enabled": true, "postType": "reel", "instagramAccountIds": ["ACCOUNT_ID"] } }
```

One post has one caption for all its platforms. If a caption is too long for X or Threads, or the user wants different wording, create a separate draft for each.

## Post types and media

| Platform | `postType` values |
|---|---|
| Instagram | `post` (1-10 images or videos), `reel` (1 video), `story` (1 image or video) |
| Facebook | `post` (0-10), `reel` (1 video), `story` (1 image or video), `video` (1 video) |
| LinkedIn | `post` (0-10), `image` (1-10), `video` (1 video) |
| X | `post` (0-4), `image` (1-4), `video` (1 video) |
| Threads | `text` (no media), `image` (1), `video` (1), `image_carousel` (2-20), `video_carousel` (2-20) |

Always set `postType` for Threads, because the default `post` is not valid there. Instagram always needs media.

## Getting a mediaId

- Already in the library: `list_media`. Skip items marked `planLocked`.
- Public URL: `import_media_from_url`.
- Local file, when you can run commands: call `create_media_upload` with the exact file size, then PUT the raw bytes to `uploadUrl` with the same `Content-Type`. The PUT response contains the media id.
- Otherwise: call `open_media_uploader` and wait until the user's upload returns a `mediaId`.

Limits are 8 MB for PNG and JPEG and 210 MB for video. Do not use `upload_media_file`, which is for ChatGPT files. An upload URL or an open uploader is not a finished upload; only a `mediaId` is.

## Editing

`update_post` replaces the fields you send and works only on posts that are not published. Call `get_post` first. To change media, send `mediaFiles` as `[{ "mediaId": "...", "url": "..." }]` using values from `get_media`; it does not accept `mediaIds`.

## Publishing

1. Show the exact caption, accounts and media, and get a clear yes for that content.
2. Call `publish_post_now` once. For a saved post, pass only its `id`. For a new post, pass `content`, `platforms` and `mediaIds`.
3. Success means accepted, not live. Call `get_post` and report the real status, including any `publishErrors`.

If a draft already exists, always publish it by `id`. Sending its content again creates a second post.

A saved post is published exactly as stored. To change it, call `update_post` first and confirm again.

If a publish or schedule call times out or its result is unclear, check `get_post` or `list_posts` before trying again, so nothing is posted twice.

## Scheduling

1. Get the account timezone from `get_account_overview`. Work out the exact date from phrases like "Friday 6 pm" in that timezone.
2. Show the caption, accounts, media, date, time and timezone, and get a clear yes.
3. Call `schedule_post` with `scheduledDate` (`YYYY-MM-DD`) and `scheduledTime` (24-hour `HH:mm`), plus either the saved post's `id` or `content` and `platforms`.

Pass the local time as it is, without converting to UTC. To reschedule, call it again with the same `id`. If scheduling fails, never publish immediately as a substitute.

## Not supported

TikTok, YouTube, deleting posts, and billing changes are not available here. Say so plainly.
