---
name: publish-to-social
description: Post an exported Submagic video to the user's connected social accounts (YouTube, TikTok, Instagram, X, Facebook, LinkedIn), now or scheduled. Use only when the user explicitly asks to publish, post or schedule a video, never as a step they did not ask for.
---

# Publish to social media

Publishing sends the video out of Submagic, publicly, from the user's own accounts, and it cannot be taken back from here. Do it only when the user has asked, and only to the platforms and at the time they chose.

## What has to be true first

- The project is finished and exported: `wait_for_project` returned a `downloadUrl`. `get_project` shows its status.
- The platforms, and when: now, or a `scheduledFor` time in UTC ending in Z (convert from the user's time zone, and ask which one if you do not know). When the user asks what time is best, or wants to schedule without naming one, `get_best_times_to_post` gives two: from their own audience, or general ones for the network when they have too few posts to tell (`basis`). Say which they are.
- The text for each post, which the user has seen. When they did not give it, write it from what the video is about and show it before posting.

## What each platform needs

- YouTube: a title (up to 100 characters) and a description.
- X: up to 280 characters. It is `twitter` in the request.
- Facebook: up to 5000 characters. LinkedIn: up to 3000.
- Instagram: a format (reel, post or story), and text for a reel or post.
- TikTok: up to 2200 characters, the post's privacy level, and whether comments, duets and stitches are allowed. Ask the user for these, do not choose for them.

TikTok also asks for two confirmations, `contentPreviewConfirmed` and `expressConsentGiven`, that the person publishing has seen the post and consents to it. Set them only after the user has seen the TikTok text and settings and said yes in this conversation. Never set them on your own.

## Which profile

A user can have several publishing profiles (brands), each with its own accounts. `list_profiles` lists them with their accounts. With one profile, or when the user did not name one, leave `profileId` out and the post goes to the primary profile. When they name a brand or an account, pass that profile's `id` as `profileId`; ask when it is unclear which one they mean. To post to several profiles, make one call per profile.

## One call

Send every platform of a profile in one `publish_project` call. A retry posts again, so if the call fails or times out, do not repeat it: look in `list_published_projects` first and tell the user what you found. When a platform has no connected account, call `connect_social_account` with that `platform`: it shows the user a card, or a link, that opens Submagic on that network's sign-in. The user signs in there themselves. Post once `list_profiles` shows the account.

When it is done, tell the user what was posted or scheduled, where, and when. A scheduled post that is not out yet can be moved to another time with `reschedule_publication` (its `id` and the new `scheduledFor`, in UTC), or cancelled with `cancel_publication`, when the user asks; to change its text, cancel it and publish again. The `weekly-performance-report` skill shows how it did later.
