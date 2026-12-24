# Submagic for Claude

Iris, Submagic's AI video editor, edits your raw video from A to Z in the style you pick, and changes anything you ask in plain words. Send a talking video and pick a style: she cuts the pauses, writes the hook, and adds captions, zooms, b-roll, music and sound effects. Then ask for any change ("make the intro punchier", "swap that b-roll", "bigger captions") and she edits it again.

The plugin also adds viral captions to any video, turns long videos into short clips, keeps your videos on brand, publishes them to your socials and reports how they performed, all from a conversation, with your Submagic account.

The plugin connects Claude to Submagic and adds skills that teach it how to use Submagic well. Claude picks the right one from what you ask, so you never have to name it.

| Skill | What it does |
| --- | --- |
| `edit-with-iris` | Has Iris, Submagic's AI video editor, edit a video from a link, or several videos, photos and a song from your device, in the style you pick, or asks her for changes to a video she edited (music, b-roll, captions, cuts and more), then hands back the file. |
| `caption-video` | Adds animated captions to a video you share as a link, or send from your device, and hands back the finished file. It also changes and re-exports a project that exists. |
| `repurpose-youtube` | Turns a YouTube video into several short clips with Magic Clips. |
| `brand-consistency` | Reads your brand kit and keeps your videos on brand, and says what it could and could not match. |
| `weekly-performance-report` | Reports how your published videos performed against the previous period. |
| `publish-to-social` | Posts an exported video to your connected social accounts, only when you ask. |

Try it with a prompt such as "Have Iris edit this video: https://example.com/clip.mp4", "Add captions to this video: https://example.com/clip.mp4", "Turn this YouTube video into short clips" or "How did my videos perform this week?".

## Install

In Claude on the web, in the desktop app and in Cowork, open Customize, then Plugins, and add Submagic from the directory. Then open the plugin's Connectors tab, connect Submagic and sign in with your Submagic account. A Submagic account is required.

In Claude Code, add this repository as a marketplace and install the plugin:

```bash
claude plugin marketplace add Turbo-magic/submagic-claude-plugin
claude plugin install submagic@submagic
```

Claude Code asks you to sign in to Submagic the first time a tool is used (run `/mcp` to see the connection).

The same repository is also a Cursor plugin and a Gemini CLI extension, with the same connector. In Gemini CLI:

```bash
gemini extensions install https://github.com/Turbo-magic/submagic-claude-plugin
```

Then run `/mcp auth submagic` in Gemini CLI to sign in with your Submagic account.

## What it sends and stores

The plugin has no code of its own: it is instructions and one connector setting, and it stores nothing. Everything it does goes through the Submagic connector at `https://api.submagic.co/mcp`, after you sign in with your Submagic account.

The connector receives what you ask it to act on: links to videos you share, videos you send through an upload link, the edit options you choose (caption style, language, hook title, music, B-roll), project ids, and the text you approve for each post you publish. It returns your projects, transcripts, download links, brand kit, media library, saved presets and publishing statistics, which stay in the conversation.

Creating and clipping videos, and Iris edits, use credits from your Submagic account; exporting and messages to Iris are free. Nothing is posted to your social accounts unless you ask for it.

Privacy policy: https://www.submagic.co/privacy. Support: support@submagic.co.
