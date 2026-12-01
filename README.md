# Echo Skills

**一条新闻，十家媒体十种说法？把它丢给 AI，几分钟拼出事件全貌：哪些是事实，哪些只是说法，标题又夸大了什么。**

陈兜兜 Echo 开源的 AI Skills 合集，来自 18 年媒体人的日常工作流。每个 Skill 都是一个纯文本文件：Claude、ChatGPT、Codex 可以直接安装；豆包、DeepSeek、Kimi 等其他 AI，把内容粘贴进对话也能用。中英文都可以。

Open-source AI skills by Echo (陈兜兜), built from 18 years of newsroom habits. Each skill is a plain-text file: install it in Claude, ChatGPT or Codex, or paste it into any other AI assistant. Works in Chinese and English.

## Skills

| Skill | 做什么 | What it does | 看效果 |
| --- | --- | --- | --- |
| [Echo 新闻拼图 · echo-news-puzzle](skills/echo-news-puzzle/) v1.1 | 把任何国家的新闻拆成多信源事件拼图：事实、背景、各方说法、多地视角、标题与事实的落差、信源清单 | Turns any news event into a multi-source puzzle: facts, background, each side, regional coverage, headlines vs. the record, sources | [示例：Meta 被意大利罚 8.05 亿欧元](examples/echo-news-puzzle/2026-11-meta-italy-fine.md) |

更多 Skill 陆续上线。More coming.

## 三步上手 · Quick start

**用豆包 / DeepSeek / Kimi / 元宝 / Gemini 等 AI**

1. 点开上表里的 Skill，再点开里面的 `SKILL.md` 文件。
2. 点文件右上角的 **复制按钮**（鼠标悬停显示 “Copy raw file”），全文就复制好了。手机上看不到这个按钮的话，点 **Raw** 打开纯文本页面，再长按全选复制。
3. 打开 AI 的 **联网搜索**，把复制的内容粘进输入框，**在同一条消息最后另起一行写上你的问题**，然后发送。

**用 Claude / ChatGPT / Codex 等支持 Skill 的工具**

点仓库页面上方绿色的 **Code → Download ZIP** 下载，把 `skills/` 下对应的文件夹作为 Skill 安装即可。

**Any assistant:** open the skill's `SKILL.md`, click **Copy raw file** (top right of the file view), paste it into a new chat with web search on, and add your request on the last line of the same message.

**Tools that support Agent Skills (Claude, ChatGPT, Codex):** **Code → Download ZIP**, then install the folder under `skills/`.

## 作者 · Author

陈兜兜 Echo：18 年媒体人，现居硅谷，做中美 AI 生态观察。
Echo (陈兜兜): 18 years in journalism, now in Silicon Valley, covering the China–US AI ecosystem.

- 小红书 Xiaohongshu: AI星球日记 (EchoinAI) · Echo陈兜兜 (EchoinFutures)
- 公众号 WeChat: 陈兜兜

欢迎提 Issue 或 PR：你在哪个 AI 上跑过、效果如何、哪里需要改。
Issues and PRs welcome: which AI you ran it on, how it went, what needs work.

**觉得有用，请点右上角的 ⭐ Star。** 这是对开源作者最直接的鼓励，也能让更多人看到它。
**If it helped, a ⭐ Star helps others find it.**

## License

MIT
