# 乌托邦 AI · Claude Code 技能（Skill / Hook）

阿浩自己天天在用的 Claude Code 小技能，拿回去就能用。不调用大模型、不花 token、不拦你干活，只在该提醒的时候提醒一句。

| 技能 | 解决什么 | 文件 |
|---|---|---|
| 防幻觉提醒 | AI 开口前先提醒它查本地资料，少瞎编 | `hooks/anti-hallucination-prompt-guard.sh`（说明见同名 README） |
| 反向劝阻 | 你一说「全做／一键／烧满额度」这类话，提醒 AI 先劝一句「这个不用搞那么重」 | `hooks/anti-reverse-pushback.sh` |
| 配置示例 | 怎么挂到 `~/.claude/settings.json` | `examples/settings.json.example` |
| 触发词清单 | 反向劝阻认哪些词 | `examples/trigger-words.md` |

## 怎么装
1. 把要用的 `hooks/*.sh` 放进 `~/.claude/hooks/`，`chmod +x`。
2. 照 `examples/settings.json.example` 在 `settings.json` 里挂上。
3. 重开一个 Claude Code 窗口就生效。

更多说明和用法：<https://cal.wutuobangai.com/skills/>

想要哪个新技能，来 Issues 说一声，我排前面。
