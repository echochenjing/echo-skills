# 新闻事件拼图 · News Event Puzzle

[中文](#中文) · [English](#english)

---

## 中文

一个开源的 AI Skill：输入任何国家的一条新闻，输出一张“事件拼图”。事实、背景、各方说法、多地媒体对比、标题与事实的落差、信源清单，一次看全。中文提问就用中文回答，英文提问就用英文回答。

方法受新闻 App [Particle](https://particle.news) 的“事件策展”思路启发，用一个提示词文件实现，任何能联网的 AI 都能用。本项目与 Particle 没有关联。

### 它输出什么

| 模块 | 内容 |
| --- | --- |
| 一句话 | 30 字以内，发生了什么 |
| 只看事实 | 何时、何地、谁、做了什么、为什么、结果，每条标来源 |
| 背景脉络 | 前因、相关历史、关键关系 |
| 各方说法 | 当事各方的立场和原话 |
| 多地视角 | 至少 3 个地区的媒体报道重点和用词差异 |
| 标题与事实的落差 | 哪些标题超出了原始文件的认定范围 |
| 还不知道的 | 未证实、有争议、待后续 |
| 信源清单 | 媒体、标题、日期、链接 |

每条信息都会标注【事实】【说法】【未证实】。信源同时覆盖英文国际媒体、事件发生地的本地媒体、中文媒体和原始文件。

快捷指令：`事实` `五岁` `背景` `多地` `正反` `影响`，发一个词就能切换角度。

完整输出效果见 [examples/](examples/)。

### 怎么用

**Claude / ChatGPT / Codex 等支持 Skill 的工具**

把 `news-event-puzzle/` 整个文件夹作为 Skill 安装，然后说“帮我做新闻拼图：某某事件”。

**豆包 / DeepSeek / Kimi / 元宝等国内 AI**

1. 打开“联网搜索”。
2. 打开 [`news-event-puzzle/SKILL.md`](news-event-puzzle/SKILL.md)，复制全部内容，粘贴进新对话发送。
3. 发一个事件名或几个新闻链接。

在豆包里可以把它存成智能体，以后不用每次粘贴。

### 局限

- 信源质量取决于你用的 AI 能搜到什么。国内 AI 搜英文外媒通常较弱，“多地视角”可能偏少。
- AI 仍可能给出错误或不存在的链接。重要信息请点开信源核对。
- 它不做实时推送，也不能读取付费墙后的全文。

---

## English

An open-source AI skill that turns a news event from any country into an "event puzzle": the facts, the background, what each side says, how media in different regions covered it, where headlines overstate the record, and a source list. Ask in English and it answers in English; ask in Chinese and it answers in Chinese.

Inspired by the event-curation approach of the [Particle](https://particle.news) news app, built as a single prompt file that works in any AI assistant with web search. Not affiliated with Particle.

### What you get

| Section | Contents |
| --- | --- |
| In one line | What happened, under 30 words |
| Just the facts | When, where, who, what, why, outcome; each line sourced |
| Background | Causes, history, key relationships |
| What each side says | Every party's position and words |
| How regions covered it | Focus and wording across at least 3 regions |
| Headlines vs. the record | Where coverage goes beyond what primary documents establish |
| Still unknown | Unconfirmed, disputed, pending |
| Sources | Outlet, title, date, link |

Every line is tagged **[Fact]**, **[Claim]** or **[Unverified]**. Sources always span more than one language: international wires, local media where the event happened, Chinese-language media, and primary documents.

Commands: `facts` `eli5` `background` `regions` `sides` `impact`. Send one word to switch the angle.

See [examples/](examples/) for a full run.

### How to use

**Claude, ChatGPT, Codex, or any tool that supports Agent Skills**

Install the `news-event-puzzle/` folder as a skill, then ask: "Make a news puzzle: [event]".

**Any other AI assistant (ChatGPT free tier, Gemini, DeepSeek, Doubao...)**

1. Turn on web search.
2. Copy the full contents of [`news-event-puzzle/SKILL.md`](news-event-puzzle/SKILL.md) into a new chat and send it.
3. Send an event name or a few news links.

### Limits

- Output is only as good as the sources your AI can find.
- AIs can still return wrong or made-up links. Click through before relying on anything important.
- No live alerts, and no access to paywalled articles.

---

## 作者 · Author

陈兜兜 Echo: 18 years in journalism, now in Silicon Valley, covering the China–US AI ecosystem.
18 年媒体人，现居硅谷，做中美 AI 生态观察。

- 小红书 Xiaohongshu: AI星球日记 (EchoinAI) · Echo陈兜兜 (EchoinFutures)
- 公众号 WeChat: 陈兜兜

Issues and PRs welcome: which AI you ran it on, how it went, which section needs work.
欢迎提 Issue 或 PR：你在哪个 AI 上跑过、效果如何、哪个模块需要改。

## License

MIT
