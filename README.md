# Awesome Fable 5.2

[English](README.en.md)

Claude Fable 5.2 的精选索引：官方文档、用法，以及作者公开、能直接打开的作品。

模型由 Anthropic 于 2026-11-09 发布。API 模型 ID 是 `claude-fable-5-2`。它面向长时间推理和多步代理任务：上下文 100 万 token，单次输出最多 12.8 万 token。

本仓库只做索引。作品版权归原作者。点赞数来自公开帖子，会变。本项目与 Anthropic 无关。

## 目录

- [官方](#官方)
- [怎么用](#怎么用)
- [可打开的作品](#可打开的作品)
- [更大的社区索引](#更大的社区索引)
- [投稿](#投稿)

## 官方

- [发布说明：Claude Fable 5.2 与 Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2)
- [模型概览](https://platform.claude.com/docs/en/models/fable-5-2/overview) — 模型 ID、上下文、价格、各平台 ID
- [相对上一版的变化](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2)
- [提示词指南](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)
- [System Card（PDF）](https://assets.claude.com/27d60918d218125e7504bc7354c4b4626ec56b11.pdf)
- [Anthropic System Cards 目录](https://www.anthropic.com/system-cards)

Fable 5.2 对所有 Claude API 客户开放。Mythos 5.2 是同一底层模型，网络安全与生物相关限制更宽，只通过 Anthropic 的核验项目提供，模型 ID 为 `claude-mythos-5-2`。

标价（标准模式）：输入 $8 / 百万 token，输出 $40 / 百万 token。可选快速模式大约再快 2.5 倍，价格为 $16 / $80。

## 怎么用

自适应思考默认开启。用 `effort` 控制深度，不要关掉 thinking。

| effort | 适合 |
| --- | --- |
| `low` | 来回很快、任务已经写清楚、量大的子代理 |
| `medium` | 交互式编程、聊天、日常知识工作 |
| `high` | 默认。难的编程、研究和长时间代理。能力提升主要在这一档 |
| `xhigh` | 测过确实更好的超长编程或代理任务 |
| `max` | 测上限，或时间与 token 都不重要的开放问题 |

API 默认是 `high`。Claude 应用和 Claude Code 里，日常任务仍建议先从 Opus 5.5 开始，范围变大再升到 Fable。

各平台模型 ID：Claude API、Google Cloud、Microsoft Foundry 为 `claude-fable-5-2`；Amazon Bedrock 为 `global.anthropic.claude-fable-5-2`。

## 可打开的作品

作者在原帖里说明用 Fable 5.2 完成。先玩，再看原帖。结构化副本在 [`data/works.json`](data/works.json)。

### 游戏

| 作品 | 作者 | 打开 | 原帖 |
| --- | --- | --- | --- |
| Saltline，雨中集装箱码头第一人称射击。作者称一次提示、约 8 小时、约 $550，模型、声音和贴图都由代码生成 | [@felixrieseberg](https://x.com/felixrieseberg) | [玩](https://claude.ai/artifact/BGY1SztrAYcJQHSsnHHGmp) · [本地镜像](https://github.com/realcodebear/saltline-fable-5.2) | [帖](https://x.com/felixrieseberg/status/2119925633564463609) |
| Starry Nightrider，在梵高《星月夜》里骑自行车 | [@ebbyamir](https://x.com/ebbyamir) | [玩](https://starrynightrider.com) | [帖](https://x.com/ebbyamir/status/2120284261089673376) |
| Uno com Escada，车顶绑着梯子的 1996 Uno，单文件赛道 | [@ViktorKav](https://x.com/ViktorKav) | [玩](https://viktorkav.com.br/apoio/uno-com-escada/fable/) | [帖](https://x.com/ViktorKav/status/2122647483281015155) |
| Oil Paint，浏览器里每帧约 150 万笔触的手绘森林 | [@BlendiByl](https://x.com/BlendiByl) | [玩](https://patch.gg/blendi/oil-paint) | [帖](https://x.com/BlendiByl/status/2120341251178594532) |
| Small Magic，一天做成的第一人称法术沙盒，没有外部模型和贴图 | [@BlendiByl](https://x.com/BlendiByl) | [玩](https://patch.gg/play/blendi/small-magic) | [帖](https://x.com/BlendiByl/status/2121594536153718972) |
| CROSSTOWN，浏览器里的曼哈顿开放世界 | [@mattshumer_](https://x.com/mattshumer_) | [玩](https://nyc.somethingbig.ai/) | [帖](https://x.com/mattshumer_/status/2123134336891318350) |
| HEAT，1986 迈阿密霓虹驾车，自写 WebGL2，无外部素材 | [@AravSrinivas](https://x.com/AravSrinivas) | [玩](https://heat.pplx.app/) | [帖](https://x.com/AravSrinivas/status/2122338465648103676) |
| What the Water Keeps，提灯小船穿过八个梦境 | [@kevin_t_ngo](https://x.com/kevin_t_ngo) | [玩](https://what-the-water-keeps.vercel.app/) | [帖](https://x.com/kevin_t_ngo/status/2119868968307695818) |
| Gilt & Gutter，镀金游艺厅里的 1v1 射击 | [@kevin_t_ngo](https://x.com/kevin_t_ngo) | [玩](https://gilt-and-gutter.vercel.app) | [帖](https://x.com/kevin_t_ngo/status/2119900487688622171) |
| 雾锁山门，一个下午写成的单 HTML 武侠动作 | [@op7418](https://x.com/op7418) | [玩](https://op7418.github.io/guizang-game-skill/) | [帖](https://x.com/op7418/status/2120694045299327187) |
| I Would Have Gotten Away With It，你来扮演鬼屋反派 | [@emollick](https://x.com/emollick) | [玩](https://i-would-have-gotten-away-with-it.netlify.app) | [帖](https://x.com/emollick/status/2119876449494540554) |
| Tidewright，暴风雨夜里重新点亮灯塔 | [@felixrieseberg](https://x.com/felixrieseberg) | [玩](https://claude.ai/artifact/JTgyEMn7sn1q2riWrMb7D4) | [帖](https://x.com/felixrieseberg/status/2119867839033352596) |
| The Waking River，金船穿过会醒来的世界。作者公开了完整提示词 PDF | [@flxrnc](https://x.com/flxrnc) | [玩](https://rivergame-kappa.vercel.app) | [帖](https://x.com/flxrnc/status/2120494277528580110) |
| Papertrails，折纸书一样立起来的地形 | [@xikhar](https://x.com/xikhar) | [玩](https://xikhar.github.io/papertrails/) | [帖](https://x.com/xikhar/status/2122682962647122403) |

### 场景

| 作品 | 作者 | 打开 | 原帖 |
| --- | --- | --- | --- |
| Mirror Earth，体素地球，天气对齐现实 | [@mattshumer_](https://x.com/mattshumer_) | [打开](https://www.spawn.co/@mattshumer/earth?room=local) | [帖](https://x.com/mattshumer_/status/2119877065701036047) |

只有视频、还没有公开可玩地址的例子：[@M__Houser 的 Age of Dragon](https://x.com/M__Houser/status/2120253236309569696)（作者称地图很大，公开构建当时还没放出）。

## 更大的社区索引

这些仓库各自维护，条目比这里多。需要全量目录时直接看它们。

- [fengyiqicoder/awesome-fable-5.2](https://github.com/fengyiqicoder/awesome-fable-5.2) — 可玩作品与视频演示，网页版 [fablelist.000ooo.ooo](https://fablelist.000ooo.ooo/)
- [ummydev/awesome-claude-fable-games](https://github.com/ummydev/awesome-claude-fable-games) — 游戏向，多数带原帖
- [apimodels/claude-fable-5-2-prompts](https://github.com/apimodels/claude-fable-5-2-prompts) — 作者公开过的提示词
- [EvoLinkAI/awesome-claude-fable-5-2-use-cases](https://github.com/evolinkai/awesome-claude-fable-5-2-use-cases)
- [jiachengliu12345/awesome-code-native-3d](https://github.com/jiachengliu12345/awesome-code-native-3d)
- [yldm-tech/awesome-vibe-games](https://github.com/yldm-tech/awesome-vibe-games)

## 投稿

一个 PR 一条。写清作品链接、原帖、作者账号，以及作者如何说明这是 Fable 5.2 做的。详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可

清单本身为 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)。被链接的游戏、帖子和提示词仍归原作者。
