![ClawAdFlow](assets/logo.png)

# ClawAdFlow

Make ads for your products by talking to Claude. ClawAdFlow turns your product photo into ad images with headlines set as real text, short videos, voice-overs in Vietnamese and English, captions and ad copy. It can also read an existing ad and tell you what to test next.

*[Tiếng Việt](README.vi.md)*

## What you can ask

- "Here is my product photo. Make a square ad with the headline *Awake all day* and a *Buy now* button."
- "Try three different headlines on that picture."
- "Read this script aloud in Vietnamese: 30% off this week, only 249,000đ."
- "Make a 4 second vertical clip from the product photo. Tell me the price first."
- "Add captions to this video, and fix the brand name if it is misspelled."
- "Read this ad and tell me what it says, what is missing and what to test."

## Install

In Claude Code:

```
/plugin marketplace add ClawAdFlow/clawadflow-marketplace
/plugin install clawadflow@clawadflow-marketplace
```

Then run `/mcp`, choose `clawadflow` and sign in with Google or your email. During sign-in you choose how many credits this connection may spend.

If your Claude app has no plugins, add a custom connector with the address `https://clawadflow.com/mcp`. You get the same tools without the skills below.

## Skills

| Skill | Use it for |
|---|---|
| `start` | First steps, credits, brand colours and logo, campaign budgets |
| `ad-image` | Ad images, headline variants, sizes for each placement, recurring characters |
| `ad-video` | Short clips, narrated ad videos, motion graphics, films of several shots |
| `voice-and-sound` | Voice-overs, music, sound effects, dubbing |
| `edit-video` | Trimming, joining, resizing, captions, short clips from a long recording |
| `copy-and-testing` | Ad copy, reading an existing ad, reports you imported, test plans |

## What it costs

Making and editing media costs credits. Claude tells you the price first. A generated video clip does not start until you approve it. A job that fails costs nothing. Credits are bought on the website; no tool can take a payment.

## What the plugin runs and sends

- The plugin contains text files and two pictures. It has no hooks, no scripts and no programs that run on your computer.
- It connects Claude to one server, `https://clawadflow.com/mcp`. You sign in there; the plugin holds no key or password.
- The server receives what a tool needs for the job you asked for: your text, and the files you choose to upload.
- Some jobs run on AI model services that work for us. They receive the text and files of that job, not your name or email.
- Your files stay in your library until you delete them. Details: [privacy policy](https://clawadflow.com/privacy).

## Limits

ClawAdFlow never publishes an ad and never changes an ad budget. It does not swap faces, and it copies a voice only from your own recordings, after you confirm it on the website. Results are drafts: check claims, prices and pictures before you publish.

## If something goes wrong

- **Claude says the tools are missing.** Run `/mcp`, choose `clawadflow` and sign in again.
- **"This connection reached its 30-day credit budget."** The limit you chose at sign-in is used up. Open **Connect** on clawadflow.com and press **Change limit**; nothing has to be connected again.
- **A download link stopped working.** Links last about 15 minutes. Ask Claude for the file again.
- **Anything else.** Ask Claude to "send feedback to ClawAdFlow", or see [support](https://clawadflow.com/support).

[Terms](https://clawadflow.com/terms) · [Privacy](https://clawadflow.com/privacy) · [Support](https://clawadflow.com/support)
