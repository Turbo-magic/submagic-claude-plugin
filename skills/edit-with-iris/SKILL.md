---
name: edit-with-iris
description: Have Iris, Submagic's editing assistant, edit a video from a link, or several videos, photos and a song from the user's device, in one of her templates, or change a video she already edited by asking her in plain words (b-roll, music, sound effects, voice volume, captions, cuts and pauses, framing, the hook title and graphics, eye contact, clean audio, translation), then hand back the video. Use when the user wants Iris to edit a video, or to tweak, fix or adjust an Iris edit, or talks to Iris about one of their Submagic projects.
---

# Edit with Iris

Iris is Submagic's editing assistant. From a talking video up to 6 minutes long, or a voiceover alone (an MP3, or a video with no picture), she makes a finished short-form edit in one of her templates, and she changes the edits she made. A project she edited shows an `aiEditTemplate` starting with `ref:` in `get_project`. She does not change other projects; for captions alone, use the `caption-video` skill. She edits the user's own footage and does not make AI-generated video.

## A new edit

Iris needs the video: a video attached to this chat that the chat app passes to you as a file (give it to `start_iris_edit` as `file`), a direct file link, or a public Google Drive or Dropbox link. For any other file on the user's device, or several files for one edit, use an upload link (step 3, and "Several files").

1. `list_iris_templates`, and let the user pick a style: chats that show apps show them as a gallery of clips; elsewhere give a few names with their one-line description and `previewUrl`. Ask about the frame (`ratio`, 9:16 by default) only if they mention one.
2. An Iris edit spends credits as in the Submagic app, 20 for every started 3 minutes of video. Call `get_account` first, and tell the user if the balance looks short. When it shows `freeIrisEdit: true`, the account's first Iris edit is free whatever the balance: go on, and tell the user before it starts that they can watch it and ask for changes, and that a free account does not include downloading the video file.
3. `start_iris_edit` once, with the link and the template's `id`. A retry starts and charges another edit, so never call it twice for one video. For a file on the user's device, call `create_upload_link` with `iris` (the template's `id` and the same switches) instead: the user adds it in the upload box the chat shows, or through its `uploadUrl` where there is no box (or, if the file is on a computer where you can run commands, run its `fileUploadCommand` with the file's path yourself), then `wait_for_upload`, which starts the edit when the video arrives. What the user wants from the edit goes in `instructions`, in their words.
4. Tell the user the edit usually takes about a quarter of an hour, then let it run. In a chat that shows Submagic's cards, a live card shows Iris's steps and plays the edit when it is ready, with a way to ask her for changes or export it. When the user asks how it is going, or in a chat without cards, `wait_for_project` with the returned `id` returns `irisProgress` (her step, how long it has run, how long an edit usually takes) while she works, and the finished edit once she is done. `stillProcessing: true` is not a failure.
5. `status: failed` comes with a `failureReason` (a video over 6 minutes, for one): tell the user. A refusal from `start_iris_edit` says why (no Iris on the account, its free edit already used, the month's Iris edits used, not enough credits): tell the user as it is.

When the edit is done, give the user the project link (`dashboardUrl`) to watch it. Change it below, or get the file as in "The video".

## Several files

The same upload link takes several files for one edit: up to 20 videos, photos and one audio file, with half an hour of footage at most. Iris picks the best takes, puts them in order and makes one video of up to 6 minutes. Pass the files attached to the chat as `files` when the chat app gives them to you and there are no others to add. Otherwise the user adds them all in the upload box, or on the link's page, from any device.

Nothing starts, and nothing is charged, before the user clicks Start editing there. While `wait_for_upload` says the files are ready to start, they are in Submagic and the edit has not begun: say so, and ask if there is more to add. When the user tells you that is everything, call `wait_for_upload` with `startNow: true`, and `instructions` if they told you more about what they want. If one video is over 6 minutes on its own, or there is no video, it says why it did not start: tell the user, and what they sent is kept.

## A template from a reel

When the user wants their videos edited like a reel they like, `create_iris_template` makes a template of their own from it: a public Instagram reel or post, or a YouTube Short. It spends 4 credits (refunded if it fails), so check `get_account` first and call it once per reel. Iris needs a few minutes to study the reel; `get_iris_template` says when it is ready, and it then shows in `list_iris_templates` as `saved`, ready for `start_iris_edit`.

## Find the project to change

Use the project the user names. Otherwise `list_projects`, and check with `get_project` that it is one of Iris's. If it is not, tell the user Iris only changes videos she edited.

## Ask once, in the user's words

She can also undo her last change or go back to an earlier version when the user asks.

Send what the user asked with `ask_iris`, all of it in one message, in their words: "make the music quieter and add a b-roll of a city at night when I say New York". Each video allows a limited number of messages, so do not split one request into several, and do not resend a message.

Messages to Iris spend no credits; `get_account` shows the plan if the user asks what Iris is included in. Iris works on one message at a time. When `stillWorking` is true, call `wait_for_iris` with the same `jobId` until she answers; it is not a failure.

## Her answer

- `reply` says what she did: tell the user.
- `question` means she needs a choice: ask the user, with her options, and send their answer with `ask_iris`.
- `version` is null when she changed nothing: tell the user her reply.
- A refusal says why (not one of Iris's projects, no plan for Iris, no messages left for this video): tell the user as it is. Messages left for a video can be added in the Submagic app.

## The video

An edit is not rendered by itself, and a change saves a new version without changing the file. Once the user is happy, call `export_project` (it renders Iris's latest version and spends no credits), then `wait_for_project` with the same id and the `previousDownloadUrl` that `export_project` returned, even when it is empty. Hand back the `downloadUrl` and the project link (`dashboardUrl`), where the user can also keep talking to Iris.

## Posting

Do not post the video anywhere unless the user explicitly asks. When they do, use the `publish-to-social` skill.
