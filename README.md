# agent-techniques

给 AI 助手立规矩、建记忆、沉淀技能的方法骨架。脱敏模板，无任何真实配置。

English version: [en/README.md](en/README.md)

## 要解决的问题

- 同样的纠正反复说，助手下次照样犯；
- 助手说「确认了」「办好了」，其实没查、没办；
- 摸索出的好做法不留存，换个会话从零开始。

## 骨架总览

| 件 | 作用 | 文件 |
|---|---|---|
| 总纲 | 把要求写成文件里的铁律，每次会话自动生效 | [techniques/01-charter.md](techniques/01-charter.md) |
| 记忆库 | 分层记录：长期事实 / 每日日志 / 人物档案 | [techniques/02-memory.md](techniques/02-memory.md) |
| 技能沉淀 | 重复的活复盘成技能文件，下次直接调用 | [techniques/03-skill-sedimentation.md](techniques/03-skill-sedimentation.md) |
| 查证纪律 | 结论强度不许超过证据强度 | [techniques/04-verification.md](techniques/04-verification.md) |

## 文件清单

- `techniques/`：四套方法的骨架（定义、结构、规则条目、验收标准）
- `templates/`：五个空白模板（总纲 / 长期记忆 / 技能 / 每日日志 / 人物档案）
- `.gitignore`：排除真实配置文件，防误传

## 上手

1. `templates/AGENTS.template.md` → 改名 `AGENTS.md`，占位符换成自己的，放工作区根目录；
2. `templates/MEMORY.template.md` → 建长期记忆文件，空着开始，用中积累；
3. 固定节奏复盘：犯错 → 进总纲；好做法 → 沉淀成技能；
4. 一个月后看一个指标：为同一件事重复说话的次数有没有下降。

## 安全铁律

真实在用的 `AGENTS.md` / `MEMORY.md` 含账号、资产、业务参数和个人信息，**永不公开**。本仓库只有方法骨架。

## 许可

MIT。
