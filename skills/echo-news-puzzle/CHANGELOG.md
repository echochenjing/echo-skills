# 更新记录 · Changelog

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
