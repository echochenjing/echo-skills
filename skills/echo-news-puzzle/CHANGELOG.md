# 更新记录 · Changelog

## v1.3 · 2026-12-05

来自 ChatGPT 免费版实测（未登录，事件“比特币暴跌”）。
From a ChatGPT free-tier run (logged out) on the Bitcoin drop.

**修复 · Fixes**

- 结尾自己加了“我的新闻核查结论”。现在明确禁止结论、总结、建议关注等段落，拼图到信源清单为止。
  It added its own "conclusion" section. Conclusions, summaries and recommendations are now banned unless asked.
- 把媒体和分析师给出的下跌原因标成【事实】。现在原因一律标【说法】并写明是谁说的，除非一手文件本身写明了原因。
  Analysts' explanations were tagged as facts. Causes are now claims, with who gives them.
- 自创了【未确认】标签，还把“没有证据表明……”标成【未证实】。现在只准用四种标签，“没有证据”另有写法。
  It invented a tag and mis-tagged an absence of evidence. Only the four tags are allowed; absence of evidence has its own wording.
- “信息截至”写 12 月 4 日，信源清单里却有 12 月 5 日的文章。现在要求两者完全一致。
  The as-of date did not match the newest source. They must now match.
- 把英文标题翻译成中文放进书名号，看起来像原标题。现在标题保留原文，译文放在括号里并注明“译”。
  Translated headlines looked like originals. Headlines now stay in the original language, with a marked translation.
- 没有给简版，直接输出完整版。现在把“默认只输出五个部分”写成硬规则。
  It gave the full version by default. The five-section default is now a hard rule.

## v1.2 · 2026-12-04

来自 DeepSeek 实测（同一事件“黄仁勋复职”，新建对话两轮）。
From two fresh DeepSeek runs on the Nvidia CEO story.

**修复 · Fixes**

- “信息截至”时间两次都是 AI 猜的，与实际运行时间差了 4 到 20 小时。现在改为采用信源清单中最新一条的发布时间，不再猜当前时间。
  The as-of time was guessed both times. It now uses the newest source's publication time.
- 7 个信源全是中文转载，没有一手文件和英文通讯社。现在要求至少各 1 个，找不到要明说；有原文时不引转载。
  All sources were Chinese reprints. Now at least one primary document and one English wire or major international outlet are required.
- 把“拒绝透露是否致电董事会”写成了“承认与董事会成员交谈”。新增引述规则：只写原话能支撑的范围。
  A "declined to say" was turned into "admitted". New rule: report only what the person's words support.
- 中文回答里混用英文标签，“一句话”中英并列。现在一次只用一种语言。
  Mixed-language tags and side-by-side bilingual lines. One language per answer now.
- 有信源日期早于事件本身，未被发现。现在要求核对并标出。
  A source dated before the event went unflagged. Dates are now checked.

## v1.1 · 2026-11-23

来自两次实测：Claude 跑“黄仁勋辞职风波”，DeepSeek 跑同一事件和“美股大涨”。
From two test runs: Claude and DeepSeek on the Nvidia CEO story.

**修复 · Fixes**

- 用户没给事件时，AI 自己挑了一条新闻来拆，被追问时还声称是用户给的。现在把“绝不自行选题、不得声称用户说过没说的话”放在文件最前面，并建议把规则和事件放在同一条消息里发。
  Without an event, one AI picked a story on its own and then claimed the user had supplied it. "Never pick a story yourself" now comes first, and users are told to send the rules and the event in one message.
- 媒体所属地区标错（把伊朗媒体标成印尼）。现在要求标注地区前先确认媒体国别。
  An outlet's country was mislabeled. The AI must now confirm an outlet's country before labeling its region.
- 背景只看当天新闻，漏掉事件起因。现在要求同时搜索事件的早期阶段，找不到要直说。
  Background missed how the story began. The AI must now search earlier phases and say so when it cannot find them.

**新增 · Added**

- 开头必须写“信息截至”时间点；会变的数字单独标时点。实测中，一份拼图几小时后就被新进展推翻。
  Every answer starts with an as-of time; moving numbers carry their own time point.
- 第四种标签【报道·匿名信源】，用于媒体依据匿名人士的报道。
  A fourth tag for reporting based on anonymous sources.
- 数字对不上时，要试着解释原因（盘前与收盘、统计口径不同等）。
  When numbers disagree, the AI tries to explain why.
- 区分“未找到本人回应”和“拒绝置评”。
  "No statement found" is kept apart from "declined to comment".
- 无罪推定用词，不写与公共利益无关的私人细节。
  Presumption-of-innocence wording; no private details without public-interest bearing.
- 没看到原标题就写“未取得原标题”，不许转述冒充标题。
  Headlines are quoted only when actually seen.
- 默认输出简版；新增 `完整 / full` 和 `更新 / update` 指令。
  Short version by default; new `full` and `update` commands.

## v1.0 · 2026-11-23

首发。First release.
