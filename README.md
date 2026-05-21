# live-video-postprod

> 真人长视频后期生产线的 Claude Code skill —— 一句话完成「逐字稿 / 字幕烧录 / 4 比例封面 / 多平台发布文案」整条流水线。
> 沉淀自「张拼拼·XNTJ」视频号 12 期真人长视频的实战迭代。

## 它做什么

录完一段 5–20 分钟的真人长视频，扔给 Claude Code 一句话：

```
（拖入视频文件）

请你帮我把这个视频添加字幕烧录，制作 4 比例封面，
生成 publish.html 撰写各平台分发文案，
完成后检查一遍提示我查阅并发布。
```

Claude Code 会按本 skill 的方法论自动跑完 4 个环节：

```
逐字稿 → 字幕生产 → 封面 → 发布文案
```

剩下的不用管，每天讲完就等于做完。

## 它解决什么坑

每一条规则都对应一次真实踩过的坑：

| 环节 | 关键洞察 |
|---|---|
| 逐字稿 | 整段 ASR 在 5 分钟以上会触发 stretch bug → **必须切段 ASR + HOTWORDS 词典** |
| 字幕 | 不用 ASS/libass（半透明/圆角/中英双行都有坑）→ **PIL 渲染 + ffmpeg overlay 并发烧录提速 11.5×** |
| 封面 | AI 美化真人脸是 IP 灭顶之灾 → **禁字列表 + 每比例 3 候选 + Gemini Flash 评分** 三道防线 |
| 发布 | 三个平台三套字段规则 → **视频号 16 字铁律 + 抖音钩子 + 小红书话题末尾** 速查表 |

完整方法论在 [SKILL.md](./SKILL.md)。

## 在线阅读（精美直读版）

打开 [methodology.html](./methodology.html) — 这是同一份方法论的设计版本，分 4 节，含数据表 / WHY-HOW-TRAP-QA 四色 tag。直接浏览器打开就行。

## 安装到 Claude Code

```bash
# macOS / Linux
cd ~/.claude/skills
git clone https://github.com/xntj-ai/live-video-postprod.git

# Windows (PowerShell)
cd $env:USERPROFILE\.claude\skills
git clone https://github.com/xntj-ai/live-video-postprod.git
```

之后在 Claude Code 里直接调用 `/live-video-postprod`，或者让 Claude 自动按 description 触发。

## 不安装也能用

把整份 `SKILL.md` 或 `methodology.html` 内容直接粘贴到任意 LLM（Claude / ChatGPT / Gemini）对话里，效果一样。这套方法论不绑定 Claude Code，只是配合它最顺。

## 出处

- 张拼拼·XNTJ — 17 年跨 7 个行业，一人公司副业 8 年，40 岁 All in AI
- 配套博客：[xntj.tv](https://xntj.tv)（每期视频都有图文版）
- 讲这套方法论的那期视频：[EP0014 AI 帮我做视频](https://xntj.tv/ep/live-ep0014/)
- 元梗那期（讲博客怎么做的）：[EP0012 Claude Code 做个人博客](https://xntj.tv/ep/live-ep0012/)

## License

MIT — 把方法论拿走改成你自己的。如果有用，欢迎在视频号让我知道。
