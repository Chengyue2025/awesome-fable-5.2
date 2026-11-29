# Awesome Fable 5.2

[简体中文](README.md)

A curated index of Claude Fable 5.2: official docs, how to call it, and works the creators published that you can open.

Anthropic released the model on 2026-11-09. The API model ID is `claude-fable-5-2`. It is aimed at long-horizon reasoning and agentic work: a 1M-token context window and up to 128K output tokens.

This repository only indexes links. The works belong to their creators. Like counts on the original posts move. This project is not affiliated with Anthropic.

## Contents

- [Official](#official)
- [How to use it](#how-to-use-it)
- [Works you can open](#works-you-can-open)
- [Larger community indexes](#larger-community-indexes)
- [Contributing](#contributing)

## Official

- [Introducing Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2)
- [Model overview](https://platform.claude.com/docs/en/models/fable-5-2/overview)
- [What's new](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2)
- [Prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)
- [System card (PDF)](https://assets.claude.com/27d60918d218125e7504bc7354c4b4626ec56b11.pdf)
- [Anthropic system cards](https://www.anthropic.com/system-cards)

Fable 5.2 is available to all Claude API customers. Mythos 5.2 is the same underlying model with wider cybersecurity and biology access, limited to Anthropic's verification programs. Its model ID is `claude-mythos-5-2`.

List price, standard mode: $8 / million input tokens, $40 / million output tokens. Optional fast mode is up to about 2.5× faster at $16 / $80.

## How to use it

Adaptive thinking stays on. Set depth with `effort`. Do not disable thinking.

| effort | Use when |
| --- | --- |
| `low` | Fast back-and-forth, already-specified tasks, high-volume subagents |
| `medium` | Interactive coding, chat, everyday knowledge work |
| `high` | Default. Hard coding, research, and long agent runs. Most of the capability gain is here |
| `xhigh` | The hardest long runs, after you have measured a gain |
| `max` | Measuring the ceiling, or open problems where time and tokens do not matter |

The API default is `high`. In the Claude apps and Claude Code, start everyday work on Opus 5.5 and move up to Fable when the job gets larger.

Model IDs: `claude-fable-5-2` on the Claude API, Google Cloud, and Microsoft Foundry. Amazon Bedrock uses `global.anthropic.claude-fable-5-2`.

## Works you can open

Creators said these were made with Fable 5.2. Play first, then read the original post. The same entries live in [`data/works.json`](data/works.json).

### Games

| Work | Creator | Open | Post |
| --- | --- | --- | --- |
| Saltline — rainy container-port FPS. The author reported one prompt, about 8 hours, about $550; models, sounds, and textures generated in code | [@felixrieseberg](https://x.com/felixrieseberg) | [Play](https://claude.ai/artifact/BGY1SztrAYcJQHSsnHHGmp) · [Local mirror](https://github.com/realcodebear/saltline-fable-5.2) | [Post](https://x.com/felixrieseberg/status/2119925633564463609) |
| Starry Nightrider — bicycle through Van Gogh's *The Starry Night* | [@ebbyamir](https://x.com/ebbyamir) | [Play](https://starrynightrider.com) | [Post](https://x.com/ebbyamir/status/2120284261089673376) |
| Uno com Escada — a 1996 Uno with a ladder on the roof, one circuit, one file | [@ViktorKav](https://x.com/ViktorKav) | [Play](https://viktorkav.com.br/apoio/uno-com-escada/fable/) | [Post](https://x.com/ViktorKav/status/2122647483281015155) |
| Oil Paint — a forest of about 1.5 million brush strokes a frame, in a browser tab | [@BlendiByl](https://x.com/BlendiByl) | [Play](https://patch.gg/blendi/oil-paint) | [Post](https://x.com/BlendiByl/status/2120341251178594532) |
| Small Magic — first-person spell sandbox, one day, no external models or textures | [@BlendiByl](https://x.com/BlendiByl) | [Play](https://patch.gg/play/blendi/small-magic) | [Post](https://x.com/BlendiByl/status/2121594536153718972) |
| CROSSTOWN — Manhattan as a browser open world | [@mattshumer_](https://x.com/mattshumer_) | [Play](https://nyc.somethingbig.ai/) | [Post](https://x.com/mattshumer_/status/2123134336891318350) |
| HEAT — neon 1986 Miami driving, custom WebGL2, no external assets | [@AravSrinivas](https://x.com/AravSrinivas) | [Play](https://heat.pplx.app/) | [Post](https://x.com/AravSrinivas/status/2122338465648103676) |
| What the Water Keeps — a lantern boat through eight dream worlds | [@kevin_t_ngo](https://x.com/kevin_t_ngo) | [Play](https://what-the-water-keeps.vercel.app/) | [Post](https://x.com/kevin_t_ngo/status/2119868968307695818) |
| Gilt & Gutter — 1v1 shooter in a gilded arcade | [@kevin_t_ngo](https://x.com/kevin_t_ngo) | [Play](https://gilt-and-gutter.vercel.app) | [Post](https://x.com/kevin_t_ngo/status/2119900487688622171) |
| Mist-Locked Gate (雾锁山门) — one-afternoon wuxia action in a single HTML file | [@op7418](https://x.com/op7418) | [Play](https://op7418.github.io/guizang-game-skill/) | [Post](https://x.com/op7418/status/2120694045299327187) |
| I Would Have Gotten Away With It — you play the villain of the haunted house | [@emollick](https://x.com/emollick) | [Play](https://i-would-have-gotten-away-with-it.netlify.app) | [Post](https://x.com/emollick/status/2119876449494540554) |
| Tidewright — relight the lighthouses of a stormy night sea | [@felixrieseberg](https://x.com/felixrieseberg) | [Play](https://claude.ai/artifact/JTgyEMn7sn1q2riWrMb7D4) | [Post](https://x.com/felixrieseberg/status/2119867839033352596) |
| The Waking River — a golden boat through worlds that wake as you pass. The creator published the full prompt as a PDF | [@flxrnc](https://x.com/flxrnc) | [Play](https://rivergame-kappa.vercel.app) | [Post](https://x.com/flxrnc/status/2120494277528580110) |
| Papertrails — terrain that folds up like a pop-up book | [@xikhar](https://x.com/xikhar) | [Play](https://xikhar.github.io/papertrails/) | [Post](https://x.com/xikhar/status/2122682962647122403) |

### Scenes

| Work | Creator | Open | Post |
| --- | --- | --- | --- |
| Mirror Earth — a voxel Earth whose weather tracks the real planet | [@mattshumer_](https://x.com/mattshumer_) | [Open](https://www.spawn.co/@mattshumer/earth?room=local) | [Post](https://x.com/mattshumer_/status/2119877065701036047) |

Video only, no public build at the time of listing: [Age of Dragon by @M__Houser](https://x.com/M__Houser/status/2120253236309569696).

## Larger community indexes

These projects keep their own, larger catalogs. Use them when you want everything, not a short list.

- [fengyiqicoder/awesome-fable-5.2](https://github.com/fengyiqicoder/awesome-fable-5.2) — playable works and video demos, also on the web at [fablelist.000ooo.ooo](https://fablelist.000ooo.ooo/)
- [ummydev/awesome-claude-fable-games](https://github.com/ummydev/awesome-claude-fable-games)
- [apimodels/claude-fable-5-2-prompts](https://github.com/apimodels/claude-fable-5-2-prompts) — prompts the creators actually published
- [EvoLinkAI/awesome-claude-fable-5-2-use-cases](https://github.com/evolinkai/awesome-claude-fable-5-2-use-cases)
- [jiachengliu12345/awesome-code-native-3d](https://github.com/jiachengliu12345/awesome-code-native-3d)
- [yldm-tech/awesome-vibe-games](https://github.com/yldm-tech/awesome-vibe-games)

## Contributing

One work per pull request. Include the playable link, the original post, the creator's handle, and where they said it was made with Fable 5.2. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

The list itself is [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked games, posts, and prompts stay with their creators.
