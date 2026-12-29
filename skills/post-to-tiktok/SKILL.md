---
name: post-to-tiktok
description: Publish an approved video or photo set to TikTok through Welder with the right audience, cover, labels and caption.
---

Start with `get_context` and find the TikTok account with `list_accounts`. Welder does not generate media; you or the host do. Get media IDs through the workflow in the get-started skill: a local path, chat attachment or remote URL is not a media ID.

TikTok takes one video or a set of photos, never text alone.

- Video: MP4 or MOV, 3 seconds to 10 minutes, up to 500 MB. Vertical 9:16 fills the screen. Keep important text away from the bottom and the right edge, where TikTok puts its own buttons.
- Photos: up to 35 in one post, JPEG, PNG or WebP. Welder fits each photo to 9:16 with borders. A photo post can also have a `title` of up to 90 characters.
- Caption: up to 2,200 characters with hashtags. Put the point in the first line; a few exact hashtags work better than a long list.

Before posting, settle these with the person:

- Who can watch (`options.tiktok.privacy`): `public`, `friends`, `followers` or `private`, as the account allows. Always ask unless they already said; never choose for them.
- Labels: `ai_generated` for AI-made content, `brand_content` for a paid partnership, `brand_organic` for their own brand. Paid partnership content cannot be private.

Use the other options only when the person wants them: `disable_comment`, `disable_duet`, `disable_stitch`; the cover as `cover_timestamp_ms` for a video or `cover_index` for photos; `auto_add_music` for photo posts; `mode: "draft"` to send the post to their TikTok inbox. A draft is finished in the TikTok app, so never call it published.

TikTok can confirm a post before its public link exists. When `url_pending` is true, say the post is accepted and the link is still being prepared.

TikTok views and comments are not available in Welder. Say so when asked and point to the TikTok app.

Show the post before it goes live: caption, account, options and time. An explicit request to post those exact details authorizes it; ask only about missing or conflicting details. Call `validate_post` with the exact payload and resolve blocking issues before `create_post`; warnings do not block. If `validate_post` returns `outcome: "save_only"`, say the post can be saved but not posted yet, and ask whether to save it. If `create_post` returns `state: "saved_not_posted"`, say it is saved in Welder and not posted.

Keep one stable, non-secret `idempotency_key` for the same post and reuse it after a timeout. If the payload changes, validate again and use a new key. Never create a new post to retry an unclear result: ask the person to check the account first.

Use `create_post`, then `get_post`, and report the actual status with the link when there is one. Queued, processing, scheduled and saved are not published. If no public link is returned, say so; never build one from an ID.

To send the same post to other networks as well, add their accounts as targets and adapt the text with `options.<network>.caption` when `create_post` accepts it.
