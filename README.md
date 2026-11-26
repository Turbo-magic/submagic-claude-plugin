# Submagic for Claude

Caption videos, turn YouTube videos into short clips, follow your brand and see how your posts perform, from a conversation, with your Submagic account.

The plugin connects Claude to Submagic and adds skills that teach it how to use Submagic well. Claude picks the right one from what you ask, so you never have to name it.

| Skill | What it does |
| --- | --- |
| `caption-video` | Adds animated captions to a video you share as a link, or send from your device, and hands back the finished file. It also changes and re-exports a project that exists. |
| `repurpose-youtube` | Turns a YouTube video into several short clips with Magic Clips. |
| `brand-consistency` | Reads your brand kit and keeps your videos on brand, and says what it could and could not match. |
| `weekly-performance-report` | Reports how your published videos performed against the previous period. |
| `publish-to-social` | Posts an exported video to your connected social accounts, only when you ask. |
| `edit-with-iris` | Has Iris, Submagic's editing assistant, edit a video from a link in one of her templates, or asks her for changes to a video she edited (music, b-roll, captions, cuts and more), then hands back the file. |

Try it with a prompt such as "Add captions to this video: https://example.com/clip.mp4", "Turn this YouTube video into short clips" or "How did my videos perform this week?".

## Install

In Claude on the web, in the desktop app and in Cowork, open Customize, then Plugins, and add Submagic from the directory. Then open the plugin's Connectors tab, connect Submagic and sign in with your Submagic account. A Submagic account is required.

In Claude Code, add this repository as a marketplace and install the plugin:

```bash
claude plugin marketplace add Turbo-magic/submagic-claude-plugin
claude plugin install submagic@submagic
```

Claude Code asks you to sign in to Submagic the first time a tool is used (run `/mcp` to see the connection).

## What it sends and stores

The plugin has no code of its own: it is instructions and one connector setting, and it stores nothing. Everything it does goes through the Submagic connector at `https://api.submagic.co/mcp`, after you sign in with your Submagic account.

The connector receives what you ask it to act on: links to videos you share, videos you send through an upload link, the edit options you choose (caption style, language, hook title, music, B-roll), project ids, and the text you approve for each post you publish. It returns your projects, transcripts, download links, brand kit, media library, saved presets and publishing statistics, which stay in the conversation.

Creating and clipping videos, and Iris edits, use credits from your Submagic account; exporting and messages to Iris are free. Nothing is posted to your social accounts unless you ask for it.

Privacy policy: https://www.submagic.co/privacy. Support: support@submagic.co.
