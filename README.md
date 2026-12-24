![ClawAdFlow](images/logo.png)

# ClawAdFlow for Claude

**Make ads for your products by talking to Claude.** Send a product photo and say what you want. You get ad images with the headline set as real text, short videos, voice-overs in Vietnamese and English, captions and ad copy.

[clawadflow.com](https://clawadflow.com) · [How to connect](https://clawadflow.com/how-to-connect) · [Support](https://clawadflow.com/support) · [Tiếng Việt](README.vi.md)

![Three ads made with ClawAdFlow: a running shoe, a candle and an iced coffee](images/ads-en.jpg)

*Made with ClawAdFlow. The brands are invented.*

## What you get

This repository is a Claude plugin marketplace with one plugin, [`clawadflow`](plugins/clawadflow/README.md). It brings two things:

- **A connection to the ClawAdFlow server**, `https://clawadflow.com/mcp`. You sign in with Google or your email. There is no API key to copy.
- **Six skills** that tell Claude how to do the work well, step by step.

| Skill | Use it for |
|---|---|
| [`start`](plugins/clawadflow/skills/start/SKILL.md) | First steps, credits, brand colours and logo, campaign budgets |
| [`ad-image`](plugins/clawadflow/skills/ad-image/SKILL.md) | Ad images, headline variants, sizes for each placement, recurring characters |
| [`ad-video`](plugins/clawadflow/skills/ad-video/SKILL.md) | Short clips, narrated ad videos, motion graphics, films of several shots |
| [`voice-and-sound`](plugins/clawadflow/skills/voice-and-sound/SKILL.md) | Voice-overs, music, sound effects, dubbing |
| [`edit-video`](plugins/clawadflow/skills/edit-video/SKILL.md) | Trimming, joining, resizing, captions, short clips from a long recording |
| [`copy-and-testing`](plugins/clawadflow/skills/copy-and-testing/SKILL.md) | Ad copy, reading an existing ad, reports you imported, test plans |

## Install

In Claude Code:

```
/plugin marketplace add ClawAdFlow/clawadflow-marketplace
/plugin install clawadflow@clawadflow-marketplace
```

Then run `/mcp`, choose `clawadflow` and sign in.

In the Claude app without plugins, add a custom connector with the address `https://clawadflow.com/mcp`. You get the same tools without the skills.

## Try it

- "Here is my product photo. Make a square ad with the headline *Awake all day* and a *Buy now* button."
- "Read this script aloud in Vietnamese: 30% off this week, only 249,000đ."
- "Make a 4 second vertical clip from the product photo. Tell me the price first."
- "Read this ad and tell me what it says, what is missing and what to test."

## Cost, privacy and safety

- Claude tells you the price in credits before it makes anything. A generated video clip starts only after you approve it, and a job that fails costs nothing.
- The plugin holds text files and pictures only: no hooks, no scripts, no programs on your computer, no keys.
- ClawAdFlow never publishes an ad, never changes an ad budget and does not swap faces.
- What the server receives and how long it is kept: [plugin README](plugins/clawadflow/README.md#what-the-plugin-runs-and-sends) and [privacy policy](https://clawadflow.com/privacy).

## In this repository

```
.claude-plugin/marketplace.json      the marketplace: one plugin
plugins/clawadflow/
  .claude-plugin/plugin.json         name, version, links
  .mcp.json                          the address of the server
  skills/<name>/SKILL.md             what Claude reads for a kind of work
  skills/<name>/references/*.md      the detailed guides
  assets/                            icon and logo
```

To check a change: `claude plugin validate plugins/clawadflow --strict`.

[MIT License](LICENSE) · [Terms](https://clawadflow.com/terms) · [Privacy](https://clawadflow.com/privacy)
