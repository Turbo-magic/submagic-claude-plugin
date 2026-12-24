---
name: caption-video
description: Add animated captions to a video file the user sends through an upload link, or edit an attached talking video with Iris. Use when the user wants captions or subtitles on a video, wants a clip made ready to post, or asks to change and re-export an existing project. Captions alone need the video file itself; Iris can also start from a public video link.
---

# Caption a video

The user wants a finished, captioned video they can post. Hand it back with the download link and the link to the project in Submagic, and say which style and options you applied.

## What you can work from

- A talking video attached to the chat: use `start_iris_edit` for a full Iris edit, which includes captions. For captions only, or Magic Clips, pass the attached video to `create_upload_link` as `file`: Submagic copies it, and there is nothing for the user to send.
- Several videos or photos to make one video from: that is an Iris edit, with the `edit-with-iris` skill. A link for captions takes one video.
- A video file on the user's device that the chat did not pass through as an attachment: use `create_upload_link` (see "A file on their device") to make a captioned project.
- A link to a video file (Google Drive, Dropbox, a file on the web): Iris can edit it (`start_iris_edit` with `videoUrl`); captions alone and Magic Clips need the file itself, through `create_upload_link`. A YouTube video becomes short clips with Magic Clips: use the `repurpose-youtube` skill.
- Other social-media links are not accepted.

## Choices

- Caption style: `list_templates` shows the styles as a gallery in chats that show apps, and their names elsewhere. Use the one the user names. A style they saved themselves in the editor is in `list_themes`: pass its `id` as `userThemeId`. Otherwise pick one that suits the video and tell them which. If they mention their brand, read it first with `get_brand_kit` (see the `brand-consistency` skill).
- Language: leave it on auto unless the user names one. `list_languages` has the codes.
- A saved preset (`presetId`) carries a whole edit made in the Submagic editor. It replaces the style options, so do not combine it with them.
- A video spends the account's credits. On unified credits a captioned video costs 3, and AI Auto B-roll, zooms, a hook title the AI writes, bad-take removal, silence removal and clean audio each add 1 to 2, and eye contact correction adds 3. An account not on unified credits cannot create a video here; it can in the Submagic app. A video longer than 10 minutes is refused. Before you create one, or make an upload link, check `get_account` and tell the user if what is left will not cover it.

## One call, then wait

Put every caption and edit option the user asked for in the single `create_upload_link` call: caption style, AI Auto B-roll (`magicBrolls`), hook title and music. Each upload creates and renders a separate project and spends credits, so a retry can create a duplicate, and applying the request afterwards with `update_project` means rendering it a second time.

The project is not done when the call returns. Use `wait_for_project`, not repeated `get_project` calls. `stillProcessing: true` means keep waiting, not that it failed. Only `status: failed` is a failure: then tell the user and give them the project link.

## A file on their device

Make the link as soon as the user wants a video file captioned: call `create_upload_link` with every edit the user has asked for so far, without first asking about a style they have not mentioned. The video can be on its way while you talk, and once the project exists its caption style, hook title, music and the captions' size, colours and position are changed with `update_project` at no cost. In chats that show apps it opens an upload box, where the user chooses the video: that is all they need, so do not write the `uploadUrl` in your reply. In a chat that shows no apps, or when the user sees no box, show the `uploadUrl` as a link they can open, on any device, to choose the video there. The page says which account the video goes to. The link works once, for 90 minutes, and making it costs nothing. If the file is on a computer where you can run commands, send it yourself instead: run `fileUploadCommand` with the file's path. Never open `uploadUrl` in a browser of your own: its file picker needs a person.

Then call `wait_for_upload` with the `uploadId` straight away, without waiting for the user to say they are done. It waits on the server and, when the video arrives, creates the project with those edits and returns it: carry on with `wait_for_project` as above. If it says `stillWaiting`, the video has not arrived yet: remind the user to add it in the upload box (or through the link) and call it again with the same `uploadId`. Make a new link only when it says the link has expired or was not found. The video is charged when it arrives, so do not make a second link for one that is on its way.

## Changing a project that exists

`update_project` makes the change, `export_project` renders it again (exporting spends no credits), then `wait_for_project` with the same id and the `previousDownloadUrl` that `export_project` returned. Another caption style (`templateName`), the captions' size, colours and position (`captionFontSize`, `captionColor`, `captionHighlightColor`, `captionPositionY`) or a misspelled word (`replaceWords`) is such a change: never make the video again for it. On a finished video it also adds AI Auto B-roll (`magicBrolls`), zooms (`magicZooms`), clean audio (`cleanAudio`) and eye contact (`eyeContact`, 3 credits: the speaker looks at the camera, for someone who read a script), each once and each charged on its own: tell the user the cost, call `update_project`, then `wait_for_project` until they are added, and only then `export_project`. Never ask for the video again for these. To put the speaker in front of a new background, place a picture or video from their media library over the moments they name with `items` and `layout: "greenscreen"` (2 credits, once per video): the speaker is cut out in front of it. There is no transparent background, so ask which picture they want. The subtitles as a file (SRT or WebVTT) are `get_transcript` with `format: srt` or `vtt`. Captions in another language are `translate_captions` (1 credit, the voice stays), then `export_project`.

## Posting

Do not post the video anywhere unless the user explicitly asks. When they do, use the `publish-to-social` skill.
