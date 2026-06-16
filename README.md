# live-video-postprod

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-d97757.svg)](https://claude.com/claude-code)
[![Methodology: 12 episodes](https://img.shields.io/badge/methodology-12%20episodes-2ea44f.svg)](#how-it-works--技术原理)

**Record a long talking-head video, hand Claude Code one sentence, and the whole post-production line runs itself — transcript, burned-in bilingual subtitles, four-ratio covers, and per-platform publish copy.**

**录完一段真人长视频,给 Claude Code 一句话,整条后期生产线自己跑完 —— 逐字稿、烧录中英双语字幕、四比例封面、各平台发布文案。**

live-video-postprod is a [Claude Code](https://claude.com/claude-code) / Agent skill. It is a *methodology*, not a black box: every rule in [SKILL.md](./SKILL.md) maps to a specific bug that was hit once for real and then engineered out. Drop a 5–20 minute video into the chat, ask for subtitles, covers and publish copy, and Claude Code walks the four stages in order — transcript → subtitle line → cover → publish copy — using the playbook below. You record; finishing the video is the same as recording it.

live-video-postprod 是一个 [Claude Code](https://claude.com/claude-code) / Agent 技能。它是一套*方法论*,不是黑盒:[SKILL.md](./SKILL.md) 里的每一条规则,都对应一次真实踩过、再被工程化消化掉的坑。把一段 5–20 分钟的视频拖进对话,让它加字幕、出封面、写发布文案,Claude Code 就按下面的打法依次跑完四个环节 —— 逐字稿 → 字幕生产线 → 封面 → 发布文案。你只管录,讲完就等于做完。

## Why live-video-postprod · 为什么用 live-video-postprod

A one-person daily-upload channel does not break on the recording — it breaks on the finishing. ASR drifts the timecodes, libass mangles the subtitle box, the cover quietly beautifies a real face until it stops looking like you, and three platforms each want a different copy format. Each of those is an afternoon lost. This skill is the accumulated answer: thirteen episodes of "张拼拼·XNTJ" worth of fixes, frozen into one repeatable pass so the failures do not come back.

一个人的日更频道,卡点从来不在录制,而在后期收尾。ASR 把时间码拉飘、libass 把字幕框搞糊、封面悄悄把真人脸美化到不像本人、三个平台又各要一套文案格式 —— 每一项都是搭进去半天。这个技能就是把这些答案攒下来:十三期「张拼拼·XNTJ」的修复,冻进一条可复现的流程,让踩过的坑不再回来。

Most "auto-subtitle / auto-publish" tutorials stop at the happy path and leave you to discover the failure modes alone. live-video-postprod takes the opposite stance: it is mostly made of failure modes and the guardrails around them — QA gates that abort before a broken timecode reaches the burn-in, a forbidden-words list that stops the cover from re-sculpting your face, and field-level cheat sheets so the same video never ships the same copy twice.

多数「自动字幕 / 自动发布」教程只讲顺路那一面,失败模式留给你自己撞。live-video-postprod 反过来:它主要由失败模式和对应护栏组成 —— QA 门在坏时间码进入烧录前就 abort、禁字列表拦住封面把你的脸重新捏一遍、字段级速查表保证同一个视频不会两次套同一份文案。

## Features · 功能特性

- **One sentence, four stages** — drop in the video, ask once, and Claude Code runs transcript → subtitle → cover → publish copy without further prompting. **一句话,四个环节** —— 拖入视频、问一次,Claude Code 就把逐字稿 → 字幕 → 封面 → 发布文案依次跑完,中途不用再追问。
- **Segmented ASR with hotwords** — audio is cut into ≤ 3-minute chunks (so the stretch bug stays local) and this episode's product / model names are fed in as HOTWORDS, so "Seedance 2.0" never lands as "C dance". **切段 ASR + 热词** —— 音频切成 ≤ 3 分钟的段(把 stretch bug 关在单段里),本期产品 / 模型名作为 HOTWORDS 喂进去,「Seedance 2.0」不会落成「C dance」。
- **Bilingual subtitles, PIL not libass** — rounded, semi-transparent CN/EN two-line subtitles are rendered as PNG with PIL and composited via ffmpeg overlay, dodging libass's broken box-alpha and the gap between two stacked boxes. **中英双语字幕,走 PIL 不走 libass** —— 圆角半透明的中英双行字幕用 PIL 渲染成 PNG,再用 ffmpeg overlay 合成,绕开 libass 的 box-alpha 失效和双行中间的缝。
- **Three QA gates** — duration ≤ 10s, end ≤ video length, no overlap, monotonic numbering are checked after ASR, after translation alignment, and right before burn-in; any failure aborts, because ffmpeg overlay never complains about a bad timecode on its own. **三道 QA 门** —— 时长 ≤ 10 秒、end ≤ 视频时长、不重叠、编号递增,在 ASR 后、翻译对齐后、烧录前各查一遍;任一失败即 abort,因为 ffmpeg overlay 自己永远不会报坏时间码。
- **Parallel burn-in, ~11.5× faster** — the video is split at subtitle gaps into segments burned in parallel with `ProcessPoolExecutor`, then concatenated: 34 minutes serial → 3 minutes. **并发烧录,提速约 11.5×** —— 视频在字幕间隙处切段,用 `ProcessPoolExecutor` 并发烧录再 concat 合并:串行 34 分钟 → 3 分钟。
- **Four-ratio covers with a face firewall** — 3:4 / 9:16 / 16:9 / 4:3 in one ~90-second pass, each = badge + headline + subhead over a watercolor background, guarded by a forbidden-words list + three candidates per ratio + a Gemini Flash likeness score so the real face stays the real face. **四比例封面 + 真人脸防火墙** —— 3:4 / 9:16 / 16:9 / 4:3 一次约 90 秒出齐,每张 = badge + 主标 + 副标叠在水彩背景上,由禁字列表 + 每比例 3 候选 + Gemini Flash 相似度评分守住,真人脸还是真人脸。
- **Per-platform publish copy** — a field-level cheat sheet for the three algorithms: WeChat Channels' 16-character title rule, Douyin's hook-first title, Xiaohongshu's topic tags at the end of the body. **各平台发布文案** —— 三套算法的字段级速查表:视频号 16 字短标题铁律、抖音钩子前置标题、小红书话题标签放正文末。

## When to use · 适用场景

Reach for live-video-postprod after recording a 5–20 minute talking-head video — a solo AI daily upload, a podcast cut to video, or a long video you want to take overseas as Chinese-English bilingual on YouTube. It is not the tool for sub-one-minute shorts, for comic / animation content (there is no real face to protect, and the subtitle/cover rules assume one), or for an audio-only podcast.

录完一段 5–20 分钟的真人长视频就用 live-video-postprod —— 单人 AI 日更、播客转视频、想做成中英双语带去 YouTube 出海的长视频。它不适合一分钟以内的短视频、漫画 / 动画类内容(没有真人脸要保护,而字幕和封面规则默认有),也不适合纯音频播客。

## Install · 安装

Clone this repository into your Claude Code skills directory:

把本仓库克隆到你的 Claude Code 技能目录:

```bash
# macOS / Linux
git clone https://github.com/xntj-ai/live-video-postprod.git ~/.claude/skills/live-video-postprod

# Windows (PowerShell)
git clone https://github.com/xntj-ai/live-video-postprod.git $env:USERPROFILE\.claude\skills\live-video-postprod
```

The skill itself is just the methodology — no install step beyond the clone. The pipeline it describes leans on tools you provide: **FFmpeg** for audio extraction and burn-in, **Python with Pillow (PIL)** for subtitle and cover rendering, and API access to an **ASR model** (Gemini 2.5 Pro / 3 Flash in the playbook), a **translation model**, and **Gemini Flash** for cover likeness scoring. Swap in the equivalents you already use; the rules are model-agnostic.

技能本身只是方法论 —— 克隆之外没有安装步骤。它描述的生产线依赖你自备的工具:**FFmpeg** 抽音频与烧录、**Python + Pillow (PIL)** 渲染字幕和封面、以及 **ASR 模型**(打法里用 Gemini 2.5 Pro / 3 Flash)、**翻译模型**、和给封面打相似度分的 **Gemini Flash** 的 API。换成你已经在用的同类即可,规则不绑定具体模型。

## Usage · 用法

**With Claude** — drop the video file into the conversation and ask in one sentence; Claude Code picks up the skill by its description and runs the four stages:

**对 Claude 说** —— 把视频文件拖进对话,一句话提出来;Claude Code 会按 description 选中这个技能,跑完四个环节:

```
（拖入视频文件）

请你帮我把这个视频添加字幕烧录,制作 4 比例封面,
生成 publish.html 撰写各平台分发文案,
完成后检查一遍提示我查阅并发布。
```

**Without Claude Code** — the methodology is not bound to the harness. Paste the whole of [SKILL.md](./SKILL.md) (or open [methodology.html](./methodology.html)) into any LLM chat — Claude, ChatGPT, Gemini — and follow it by hand. It just rides best with Claude Code.

**不经 Claude Code** —— 这套方法论不绑定 harness。把整份 [SKILL.md](./SKILL.md) 内容(或打开 [methodology.html](./methodology.html))粘进任意 LLM 对话 —— Claude、ChatGPT、Gemini 都行 —— 照着手动跑。只是配合 Claude Code 最顺。

## Pipeline · 生产线

Four stages, in order. Stages 1–3 are one continuous subtitle line internally; the table is the contract for what comes out of each.

四个环节,按序执行。第 1–3 步内部是一条连续的字幕生产线;下表是每步产物的契约。

| # | Stage · 环节 | Output · 输出 | Key point · 关键点 |
|---|---|---|---|
| 1 | **Transcript · 逐字稿提取** | `ep_zh_split.srt` | Segmented ASR for accurate timecodes. 切段 ASR 出准时间码。 |
| 2 | **Subtitle line · 字幕生产线** | `ep_final.mp4` | Bilingual PIL render, parallel burn-in. 中英双语 PIL 渲染、并发烧录。 |
| 3 | **Cover · 封面方法论** | `cover_{3x4,9x16,16x9,4x3}.png` | Four ratios in one pass. 四比例一次出齐。 |
| 4 | **Publish copy · 发布文案** | `publish.html` | Three-platform field cheat sheet. 三平台字段速查。 |

**Stage 1 · Transcript.** Extract `mp3 16kHz mono`, cut into ≤ 3-minute chunks at pauses, ASR each chunk independently with the duration hard-coded into the prompt, then merge by per-chunk offset. Running the whole video at once is what triggers the stretch bug — Gemini occasionally assigns a short line 30–50 seconds, pushing the final `end` past the video length. **QA Gate 1** checks duration ≤ 10s, end ≤ video length, no overlap, monotonic numbering before anything moves downstream.

**第 1 步 · 逐字稿。** 抽 `mp3 16kHz mono`,在停顿处切成 ≤ 3 分钟的段,每段把时长写死进 prompt 后独立 ASR,再按段偏移合并。整段一口气跑正是 stretch bug 的诱因 —— Gemini 偶尔给短句分配 30–50 秒,把末尾 `end` 顶出视频时长。**QA 门 1** 在进入下游前检查时长 ≤ 10 秒、end ≤ 视频时长、不重叠、编号递增。

**Stage 2 · Subtitle line.** The seven-step path is `抽音频 → 切段 ASR → fix_srt → split_long_srt → translate → sync_timecodes → shift_orphan_particles → PIL 渲染 + overlay`. Subtitles are rendered with PIL (not ASS/libass, whose box-alpha breaks and whose two-line CN/EN stacks leave a gap) and burned in via ffmpeg overlay. A `CN_NO_BREAK_WORDS` dictionary keeps compound words intact, orphan particles are migrated back onto the previous line, and **QA Gate 3** re-runs the timecode checks right before burn-in — because a bad subtitle ships silently, ffmpeg overlay never validates timing.

**第 2 步 · 字幕生产线。** 七步路径是 `抽音频 → 切段 ASR → fix_srt → split_long_srt → translate → sync_timecodes → shift_orphan_particles → PIL 渲染 + overlay`。字幕用 PIL 渲染(不用 ASS/libass —— 它 box-alpha 失效、中英双行之间留缝),再用 ffmpeg overlay 烧录。`CN_NO_BREAK_WORDS` 词典保住复合词不被拆,承接字迁回上一条,**QA 门 3** 在烧录前再跑一遍时间码检查 —— 因为坏字幕会静默上线,ffmpeg overlay 从不校验时序。

**Stage 3 · Cover.** Each cover = **badge + headline + subhead** over a Gemini watercolor background with a PIL text layer, laid out by height ratio so 3:4 / 9:16 / 16:9 / 4:3 emit from one config in ~90 seconds. The face firewall has three lines: a forbidden-words list (no face-shape adjectives in the prompt), three candidates per ratio, and a Gemini Flash likeness score that picks the closest to the reference photo. Copy rules: headline is a strong noun as subject; subhead keeps the fixed "一个广告人 + action" cadence; only methodology the transcript actually stated.

**第 3 步 · 封面。** 每张封面 = **badge + 主标 + 副标**,叠在 Gemini 水彩背景上加 PIL 文字层,按高度比例排版,3:4 / 9:16 / 16:9 / 4:3 一套配置约 90 秒出齐。真人脸防火墙三道:禁字列表(prompt 不写脸型形容词)、每比例 3 候选、Gemini Flash 相似度评分挑出最贴近参考图的一张。文案规则:主标用强名词当主语;副标保留固定的「一个广告人 + 动作」句法;只保留逐字稿真说过的方法论。

**Stage 4 · Publish copy.** Three platforms, three field rules, three algorithms — the same video cannot reuse one copy. WeChat Channels: ≤ 16-character title (no `|` / `｜`; use 「丨」U+4E28), description + tags ≤ 100 chars in one block. Douyin: standalone hook-first title, tags trailing the description. Xiaohongshu: standalone title (emoji ok), `#topic` tags at the end of the body. Output as `publish.html` for review before posting.

**第 4 步 · 发布文案。** 三个平台、三套字段规则、三种算法 —— 同一个视频不能套同一份文案。视频号:短标题 ≤ 16 字(不能有 `|` / `｜`,用「丨」U+4E28),描述 + 标签 ≤ 100 字写在同一段。抖音:独立的钩子前置标题,标签跟在描述末尾。小红书:独立标题(可用 emoji),`#话题` 标签放正文末。输出成 `publish.html`,发布前过一遍。

## Examples · 示例

[methodology.html](./methodology.html) — the same playbook as a designed, light-mode reading page: four sections with data tables and WHY / HOW / TRAP / QA color tags. Open it in a browser.

[methodology.html](./methodology.html) —— 同一份打法的精美直读版:四节,带数据表和 WHY / HOW / TRAP / QA 四色标签。浏览器打开即可。

[EP0014 · AI 帮我做视频](https://xntj.tv/ep/live-ep0014/) — the episode where this whole line is walked through end to end, with the bilingual transcript.

[EP0014 · AI 帮我做视频](https://xntj.tv/ep/live-ep0014/) —— 整条生产线从头到尾走一遍的那期视频,附中英双语逐字稿。

## How it works · 技术原理

The skill is a methodology distilled from thirteen episodes of "张拼拼·XNTJ" long-form video, and its core insight is that long-form post-production fails in predictable, repeatable ways — so the right unit of work is not a script but a set of guardrails. ASR runs in segments because integral ASR stretches timecodes; subtitles use PIL because libass can't do the box; covers gate on likeness because a beautified face kills the channel's trust; publish copy is a per-platform cheat sheet because three algorithms reward three formats. Three QA gates (after ASR, after translation alignment, before burn-in) bracket the fragile middle, and parallel burn-in at subtitle gaps turns a 34-minute serial pass into 3 minutes.

这个技能是从十三期「张拼拼·XNTJ」长视频里蒸馏出来的方法论,核心洞察是:长视频后期会以可预测、可复现的方式出错 —— 所以正确的工作单元不是脚本,而是一组护栏。ASR 切段跑,因为整段会拉伸时间码;字幕用 PIL,因为 libass 做不出那个框;封面卡相似度,因为美化过的脸会毁掉账号信任;发布文案是每平台速查表,因为三种算法奖励三种格式。三道 QA 门(ASR 后、翻译对齐后、烧录前)夹住脆弱的中段,在字幕间隙处并发烧录把 34 分钟串行变成 3 分钟。

## FAQ · 常见问题

**Is this code I run, or a methodology?** A methodology. The repo ships [SKILL.md](./SKILL.md) and [methodology.html](./methodology.html), not a one-click binary — Claude Code reads the playbook and drives your own FFmpeg / PIL / model stack. That is deliberate: the value is in the rules and the guardrails, which stay true across whatever tools you swap in.

**这是要运行的代码,还是方法论?** 方法论。仓库给的是 [SKILL.md](./SKILL.md) 和 [methodology.html](./methodology.html),不是一键运行的二进制 —— Claude Code 读这份打法,驱动你自己的 FFmpeg / PIL / 模型栈。这是有意为之:价值在规则和护栏上,你换任何工具,它们都成立。

**Why segment the ASR instead of running the whole video?** Because integral ASR over 5+ minutes occasionally assigns a short line 30–50 seconds — the stretch bug — and that drift accumulates until the last subtitle's `end` overshoots the video and ffmpeg burn-in errors out. Segments keep any single failure local and cheap to redo.

**为什么 ASR 要切段而不整段跑?** 因为 5 分钟以上整段 ASR 偶尔给短句分配 30–50 秒 —— stretch bug —— 这种偏移会累积,直到末条字幕的 `end` 超出视频、ffmpeg 烧录报错。切段把任何单点失败关在局部,重做便宜。

**Why not just use ASS / libass for subtitles?** libass's semi-transparent box alpha doesn't take effect, it has no rounded corners, and a two-line CN/EN subtitle becomes two boxes with a gap between them. Rendering rounded semi-transparent PNGs with PIL and compositing via ffmpeg overlay produces a clean two-line subtitle in one shot.

**字幕为什么不直接用 ASS / libass?** libass 的半透明 box alpha 不生效、不支持圆角,中英双行会变成中间有缝的两个 box。用 PIL 渲染圆角半透明 PNG 再 ffmpeg overlay 合成,一次出齐干净的双行字幕。

**Will publishing AI-made video get the account limited?** Day-to-day AI content isn't blocked — it posts and recommends normally. A video that goes big can trigger a manual review, get flagged as AI-generated, and have ad placement limited; natural recommendation traffic is unaffected (verified when EP0001 went big). So the production flow doesn't change, only the ad strategy adapts.

**发布 AI 做的视频会被限流吗?** 日常 AI 内容不拦 —— 正常发、正常推。爆了的视频可能触发人工审、被标记 AI 生成、限制广告投放;自然推荐流量不受影响(EP0001 大火时验证过)。所以生产流程不用改,只是广告策略要适配。

## Related · 相关

- [ppvi](https://github.com/xntj-ai/ppvi) — PinPin Visual Identity, the light-mode design language the covers and methodology page are built on. 封面与方法论页所沿用的浅色设计语言。
- [meeting-to-proposal](https://github.com/xntj-ai/meeting-to-proposal) — a sibling full-pipeline skill: client interview → complete proposal. 同源的整条生产线技能:客户访谈 → 完整提案。
- [cross-review](https://github.com/xntj-ai/cross-review) — multi-model adversarial review for big decisions. 大决策的多模型对抗式审查。
- [xntj.tv](https://xntj.tv) — more Claude Code workflows and skills from 张拼拼 · XNTJ, with an illustrated post for every episode. 更多来自张拼拼·XNTJ 的 Claude Code 工作流与技能,每期都有图文版。

## License · 许可证

[MIT](./LICENSE) © [张拼拼 · XNTJ](https://xntj.tv)
