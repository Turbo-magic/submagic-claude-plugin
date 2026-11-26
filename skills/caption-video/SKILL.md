---
name: caption-video
description: Add animated captions to a video the user shares as a link or has as a file on their own device, with the caption style, language, hook title, music, zooms or AI B-roll they ask for, and hand back the finished video. Use when the user wants captions or subtitles on a video, wants a clip made ready to post, attaches or mentions a video file to edit, or gives a video URL (a direct file, Google Drive, Dropbox or S3 link) to edit with Submagic. Also covers changing and re-exporting a project that already exists.
---

# Caption a video

The user wants a finished, captioned video they can post. Hand it back with the download link and the link to the project in Submagic, and say which style and options you applied.

## What you can work from

- A link to the video file: a direct file link, a public Google Drive file link, a Dropbox share link or an S3/R2 URL.
- A video the user attached to this chat, when the chat app passes it to you as a file: give it to `create_project_from_url` as `file`, with no `videoUrl`.
- Any other video file on the user's own device, attached or not: do not ask them to find a link, use `create_upload_link` (see "A file on their device").
- YouTube and other social-media links are not accepted. A YouTube video becomes short clips with Magic Clips: use the `repurpose-youtube` skill.

## Choices

- Caption style: `list_templates` shows the styles as a gallery in chats that show apps, and their names elsewhere. Use the one the user names. A style they saved themselves in the editor is in `list_themes`: pass its `id` as `userThemeId`. Otherwise pick one that suits the video and tell them which. If they mention their brand, read it first with `get_brand_kit` (see the `brand-consistency` skill).
- Language: leave it on auto unless the user names one. `list_languages` has the codes.
- A saved preset (`presetId`) carries a whole edit made in the Submagic editor. It replaces the style options, so do not combine it with them.
- A video spends the account's credits. On unified credits a captioned video costs 3, and AI Auto B-roll, zooms, a hook title the AI writes, bad-take removal, silence removal and clean audio each add 1 to 2, and eye contact correction from a preset adds 3; an account without them pays 1 API credit per started minute. A video longer than 10 minutes is refused. Before you create one, or make an upload link, check `get_account` and tell the user if what is left will not cover it.

## One call, then wait

Put every edit the user asked for in the single `create_project_from_url` call: caption style, AI Auto B-roll (`magicBrolls`), hook title, music, zooms, bad-take removal. Each call creates and renders a separate project and spends credits, so a retry makes a duplicate, and applying the request afterwards with `update_project` means rendering it a second time.

The project is not done when the call returns. Use `wait_for_project`, not repeated `get_project` calls. `stillProcessing: true` means keep waiting, not that it failed. Only `status: failed` is a failure: then tell the user and give them the project link.

## A file on their device

Use `create_upload_link` instead of `create_project_from_url`, with every edit the user asked for: it takes the same options, apart from the link. In chats that show apps it opens an upload box, where the user chooses the video. It also gives an `uploadUrl`: show it to the user as a link they can open, on any device, to choose the video there. The page says which account the video goes to. The link works once, for 30 minutes, and making it costs nothing.

Then call `wait_for_upload` with the `uploadId` straight away, without waiting for the user to say they are done. It waits on the server and, when the video arrives, creates the project with those edits and returns it: carry on with `wait_for_project` as above. If it says `stillWaiting`, the video has not arrived yet: remind the user to open the link and call it again with the same `uploadId`. Make a new link only when it says the link has expired or was not found. The video is charged when it arrives, so do not make a second link for one that is on its way.

## Changing a project that exists

`update_project` makes the change, `export_project` renders it again (exporting spends no credits), then `wait_for_project` with the same id and the `previousDownloadUrl` that `export_project` returned. Another caption style (`templateName`), the captions' size, colours and position (`captionFontSize`, `captionColor`, `captionHighlightColor`, `captionPositionY`) or a misspelled word (`replaceWords`) is such a change: never make the video again for it. On a finished video it also adds AI Auto B-roll (`magicBrolls`), zooms (`magicZooms`) and clean audio (`cleanAudio`), each once and each charged on its own: tell the user the cost, call `update_project`, then `wait_for_project` until they are added, and only then `export_project`. Never ask for the video again for these. The subtitles as a file (SRT or WebVTT) are `get_transcript` with `format: srt` or `vtt`. Captions in another language are `translate_captions` (1 credit, the voice stays), then `export_project`.

## Posting

Do not post the video anywhere unless the user explicitly asks. When they do, use the `publish-to-social` skill.
