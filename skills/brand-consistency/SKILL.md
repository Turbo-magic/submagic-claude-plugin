---
name: brand-consistency
description: Make Submagic videos follow the user's brand by reading their brand kit (colours, fonts, logos), using a saved preset or the caption style that fits it, and saying exactly what was matched. Use when the user mentions their brand, brand colours, fonts or logo, wants every video to look the same, or asks which caption style fits their brand.
---

# Follow the user's brand

The user wants their videos to look like their brand without describing it every time. Be exact about what was matched and what was not.

## What the tools hold

- `get_brand_kit` returns the colours (hex), font families and logo links the user saved in Submagic: the default kit, with any other kits listed in `otherBrandKits` (pass `brandKitId` to read one). `brandKit` is null when the account has no kit or its plan does not include them. Then do not invent brand colours: kits are made in the Submagic app, under Brand kits.
- `list_presets` and `get_preset` return saved presets: whole edits made in the Submagic editor (captions, hook title, logo, colour filter, music and more). `configured` shows which of those settings a preset has saved. A preset's id passed as `presetId` when creating a project applies it.
- `list_templates` and `list_hook_title_templates` give names; chats that show apps also show the user each style's picture. You cannot see a style's colours or fonts from them yourself.
- `update_project` sets a captioned video's `captionColor` and `captionHighlightColor` (hex), so the brand's colours can be put on it. It cannot set a font.

## What can and cannot be done

An edit by Iris takes a brand kit: pass its id as `brandKitId` to start_iris_edit, which spends credits, so read the balance with get_account first. A captioned project does not: for one, the dependable way to get the same look every time is a preset made in the editor with the brand's caption style: use one when it exists, and when none does, tell the user a preset can be saved in the editor.

Without a preset, choose a caption style by name. Say which one you chose, and offer to set the kit's colours on the captions once the video is made (`update_project`, then `export_project`). Do not claim a style matches the brand's fonts.

`update_preset` changes a preset's settings for projects created afterwards. It cannot change colours or fonts, and existing projects are not rendered again. Change a preset only when the user asks.
