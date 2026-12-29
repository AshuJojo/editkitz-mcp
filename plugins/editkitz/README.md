# EditKitz plugin for Claude Code

Make short custom clips with [EditKitz](https://editkitz.com), the free clip maker that runs in your browser. This plugin connects Claude to the EditKitz MCP server and adds a skill that picks the right tool for your request. Claude fills in the tool and gives you a link. You open the link, check the preview and press Export to download the MP4. The clip is made in your own browser, so nothing is uploaded and no account is needed.

## What you get

- **The EditKitz MCP server**, a remote server at `https://editkitz.com/mcp` with one tool for each EditKitz clip maker: film leader countdown, number counter, search bar typing, bar chart race, animated line chart, line chart race, notification popup, text message chat, progress bar, subscribe button animation, follow button, like and share, Reels button and handle animations for Instagram, lower third, text match cut, star rating, camcorder overlay and social media follow animation.
- **The `make-clip` skill**, which maps what you ask for to the right tool and its options, and returns the prefilled link.

## Install

```
/plugin marketplace add AshuJojo/editkitz-mcp
/plugin install editkitz --marketplace AshuJojo/editkitz-mcp
```

## Try it

Ask: "Make a 10 second film leader countdown with heavy grain." Claude answers with a link to the Film Leader Countdown Maker, already set up. Open it and press Export.

## Privacy and limits

The server only builds a link from the options Claude sends. It needs no sign-in, stores nothing and keeps no sessions. Options that need a file upload, such as custom icons, images or audio, are not available; for example, the film leader countdown's own background images and audio, the bar chart race's data, logos and music, the animated line chart's picture at the tip and own music, its and the line chart race's CSV or Excel import and own sounds, the progress bar's logo and own sounds, the subscribe button's profile picture and own sounds, the star rating's own sounds, the camcorder overlay's own beep, the social media follow animation's profile picture, platform image, own sounds and verified badge, and the lower third's logo or photo and own sound, are added on the Tool's page after you open the link. An animated line chart or line chart race link carries the chart's numbers (and an animated line chart's notes on points), so anyone with that link can see them. See the [privacy policy](https://editkitz.com/privacy) and the [documentation](https://docs.editkitz.com).
