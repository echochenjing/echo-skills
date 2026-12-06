# Echo 新闻拼图 · Echo News Puzzle

当前版本 v1.4 · 更新记录见 [CHANGELOG](CHANGELOG.md)

[中文](#中文) · [English](#english)

---

## 中文

输入任何国家的一条新闻，输出一张多信源“事件拼图”。中文提问用中文回答，英文提问用英文回答。

方法受新闻 App [Particle](https://particle.news) 的“事件策展”思路启发，用一个提示词文件实现，任何能联网的 AI 都能用。本项目与 Particle 没有关联。

### 它输出什么

默认是简版，一两屏读完：

| 模块 | 内容 |
| --- | --- |
| 信息截至 | 写明时间点，事件在变时一眼看出新旧 |
| 一句话 | 30 字以内，发生了什么 |
| 只看事实 | 何时、何地、谁、做了什么、为什么、结果，每条标来源 |
| 标题与事实的落差 | 哪些说法超出了原始文件的认定范围 |
| 还不知道的 | 未证实、有争议、待后续 |
| 信源清单 | 媒体、标题、日期、链接 |

发 `完整` 再加上：背景脉络、各方说法、多地视角（至少 3 个地区）。

每条信息标注四种身份：【事实】【说法】【报道·匿名信源】【未证实】。

👉 看一份完整成品：[Meta 被意大利罚 8.05 亿欧元](../../examples/echo-news-puzzle/2026-11-meta-italy-fine.md)

### 快捷指令

| 指令 | 作用 |
| --- | --- |
| 完整 | 展开背景、各方、多地 |
| 更新 | 重新搜索，只报告和上次相比的新变化 |
| 事实 | 只看事实和信源 |
| 五岁 | 小学生也能懂的版本 |
| 背景 | 按时间线挖前因后果 |
| 多地 | 扩展到至少 4 个地区 |
| 正反 | 两方最强论据各 3 条 |
| 影响 | 对普通人、行业、不同地区意味着什么 |

### 怎么用

**豆包 / DeepSeek / Kimi / 元宝等国内 AI（推荐这样发）**

1. 打开“联网搜索”。
2. 打开 [`SKILL.md`](SKILL.md)，点文件右上角的复制按钮（Copy raw file）复制全文，粘进输入框。手机上可以点 **Raw**，再长按全选复制。
3. **在同一条消息最后另起一行写事件**，例如：`事件：黄仁勋复职`，然后发送。

Kimi、豆包会把太长的粘贴内容自动转成附件，这种情况下请在输入框里再单独打一遍事件那一行。

规则和事件一起发最稳。只发规则的话，部分 AI 会自己挑一条新闻来拆。

**Claude / ChatGPT / Codex 等支持 Skill 的工具**

把 `echo-news-puzzle/` 文件夹作为 Skill 安装，然后说“帮我做新闻拼图：某某事件”。

### 局限

- 信源质量取决于你用的 AI 能搜到什么。2026 年 12 月用同一事件实测六个 AI：付费 ChatGPT 最稳；Gemini、Kimi、豆包次之；元宝和 DeepSeek 信源偏中文转载，常缺一手文件和英文外媒。
- AI 仍可能给出错误或不存在的链接，也可能标错媒体所属地区。重要信息请点开信源核对。
- 事件变化快时，结论可能几小时就过时。看“信息截至”，需要时发 `更新`。
- 不做实时推送，读不到付费墙后的全文。

---

## English

Give it a news event from any country and get a multi-source event puzzle. Ask in English and it answers in English; ask in Chinese and it answers in Chinese. Inspired by the event-curation approach of [Particle](https://particle.news); not affiliated with Particle.

### What you get

The default short version: as-of time, one-line summary, tagged facts, headlines vs. the record, open questions, sources. Send `full` to add background, each side's claims, and coverage across at least 3 regions.

Every line is tagged **[Fact]**, **[Claim]**, **[Reported · anonymous sources]** or **[Unverified]**.

Commands: `full` `update` `facts` `eli5` `background` `regions` `sides` `impact`.

### How to use

**Any assistant with web search:** paste the full contents of [`SKILL.md`](SKILL.md) and add your event on the last line of the same message, e.g. `Event: Nvidia CEO change`.

**Claude, ChatGPT, Codex, or any tool that supports Agent Skills:** install this folder as a skill, then ask "Make a news puzzle: [event]".

### Limits

Output is only as good as the sources your AI can find. AIs can still return wrong links or mislabel an outlet's country, so click through before relying on anything important. Fast-moving stories can change within hours; check the as-of time and send `update`.
