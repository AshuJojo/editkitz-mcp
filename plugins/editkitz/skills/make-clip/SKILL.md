---
name: make-clip
description: "Make a short custom clip or animation with EditKitz, such as a countdown, number counter, search bar typing, bar chart race, animated line chart, line chart race, notification popup, text message chat, progress bar, subscribe button, Instagram follow button, like and share, Reels button or handle animation, lower third name tag, text match cut, star rating, camcorder overlay or social media follow animation. Use when the user asks for a clip like these, or any other short clip or animation, even one not listed here: EditKitz adds new ones."
---

# Make a clip with EditKitz

EditKitz renders clips in the user's own browser. You cannot produce the video file: you prefill a Tool and give the user a link.

The clip makers and their options change over time, so none are listed here. Take them from the `editkitz` MCP server first and the website second, in this order.

1. **Look in the MCP tools.** Check the `editkitz` server's tool list for one that fits the request, and load its input schema. If it has an option for everything the user asked for, call it.
2. **A tool fits, but something the user asked for is not among its options:** your copy of the tool list may be out of date. Read `https://editkitz.com/tools/<slug>/ai`, where `<slug>` is the tool name without `create_`, with `_` written as `-` (`create_bar_chart_race` is `bar-chart-race`). If the page has the option, follow the page's "Making the link" steps and include every option the user asked for.
3. **No MCP tool fits:** read `https://editkitz.com/tools/ai`, the current list of clip makers. If one there fits, read its `https://editkitz.com/tools/<slug>/ai` page and follow it.

## Rules

- **Unclear request**, or more than one clip maker fits: ask before creating anything. Give a numbered list of at most 4 clip makers, each with what it makes and its page link (`https://editkitz.com/tools/<slug>`). If one clearly fits, go straight on: settings the user did not mention use their defaults.
- **Nothing fits** in either list: say so. Do not force the closest one.
- **Map every detail the user gave** to an option. Never call a tool with empty arguments when the user asked for anything specific, because the link would open with the defaults. Send only what the user asked to change.
- **Never invent** an option name or a value. Copy them exactly from the tool's schema or the page. When you read a page, ask for its exact text rather than a summary.
- If a call returns an "Invalid options" error, fix the named option using the range in the message and call again.
- If you cannot open web pages, do what the MCP tool allows and tell the user what you could not set.
- A link you write yourself is not checked: the page silently replaces a value it cannot accept with the default. Check each value against the page's table and ask the user to check the preview.
- Uploads such as images and audio cannot be sent in a link. Each tool's description or page says what to add on the Tool's page; tell the user (files stay in their browser).

## Reply

Give the link on a line of its own, or as a short markdown link such as `[Open the countdown](url)`. A long URL inside a sentence wraps in a terminal and then only part of it is clickable. Tell the user to open it, check the preview and press **Export** to download the MP4. Do not promise a finished video.
