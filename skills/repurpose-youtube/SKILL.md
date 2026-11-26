---
name: repurpose-youtube
description: Turn a YouTube video into several short vertical clips with Submagic Magic Clips and hand back each clip with its title and download link. Use when the user gives a YouTube link and wants shorts, reels, TikToks or highlights, or asks to repurpose a podcast, interview, webinar or long video into short-form clips.
---

# Turn a YouTube video into short clips

The user wants a set of clips ready to post. When the job is done, list each clip with its title, length and download link.

## What you can work from

- A YouTube link. Magic Clips takes only YouTube links: use the `caption-video` skill for a video file shared as a link.
- Credits for Magic Clips: Magic Clips credits, or 8 unified credits per job when the account uses them. Check `get_account` before starting and tell the user if what is left will not cover a long video.

## What the user can control

- Each clip's length range, `minClipLength` and `maxClipLength`, in seconds from 15 to 300 (defaults 15 and 60).
- The caption style (`templateName`, from `list_templates`) and the language.
- Not how many clips: Submagic decides that. If the user asks for a number, say so and offer a length range instead.

## One call, then wait

`create_magic_clips` starts one job per call, and a retry charges again. Use `wait_for_project` with the project id until `stillProcessing` is false. A long video takes several minutes, and `stillProcessing: true` means keep waiting, not that it failed. The finished project lists its clips, as `get_project` does afterwards; chats that show apps show them as a gallery. Each clip is already exported with its captions (`downloadUrl`). To change one, use `update_project` with the clip's id, `export_project`, then `wait_for_project` with that id and the `previousDownloadUrl` it returned. A clip made in the Submagic app may have no file yet: export it the same way. In `list_projects` the whole job is one project.

## Posting

Do not post any clip unless the user explicitly asks. When they do, use the `publish-to-social` skill.
