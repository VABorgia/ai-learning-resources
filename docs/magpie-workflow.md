# Magpie 作者 yetone 的 AI 自动维护工作流

> 整理日期：2026-12-23 · 主题：Loop Engineering / 开源项目自动化维护
> 这是一套「产品已有初步形态之后」的迭代策略，不是从 0 到 1 的建法；从 0 到 1 的推荐阅读顺序见 [另一份文档](./ai-from-zero-reading-order.md)。

## 1. 背景与出处

| 时间 | 来源 | 内容 |
|---|---|---|
| 2026-10-13 | [yetone 原推](https://x.com/yetone/status/2109855710444237018) | 公开 Magpie 维护工作流，附 3 张 `/loop` 提示词截图 |
| 2026-10-14 | [宝玉（@dotey）整理帖](https://x.com/dotey/status/2110084393255514268) / [Today for AI 存档](https://todayforai.com/en/items/art-2e279279-5d5) | 中文社区传播最广的拆解，解释 `/loop`、Jev 前置过滤、三端环境与记忆系统 |
| 2026-10-14 | [Tony's Lab 逐字转录](https://u1-lab.xiaoxia.io/yetone-loop-workflow) | 三条 loop 的原始提示词全文 + 评论区追问整理 |
| 2026-10-13 | [OrcaRouter 技术分析](https://www.orcarouter.ai/blog/claude-code-loop-engineering-three-agents) | 英文视角，重点拆解 Claude Code `/loop` 的机制与边界 |
| 2026-10-12 | [WquGuru《yetone 的魔法》](https://x.com/wquguru/status/2109650264601117141) | 引出「全 AI 自动化做软件行不行」的争论，解析 `CLAUDE.md` / `AGENTS.md` / `LESSONS.md` |
| 2026-11-15 | [ghfind 人物长文](https://ghfind.com/collections/yetone) | yetone（关锡鹏）背景与 Magpie 迭代数据综述 |

作者原话自评：「很多人想让我分享一下工作流，我一直没想好怎么分享，因为其实我没有任何的魔法，甚至还特别简陋……其实我就是用 Claude Code，然后用官方的 Opus 5.5 模型执行 loop 就可以了。我会并行执行图里的 3 个 loop，然后每晚抽一点时间铲铲屎（主要是 UI/UX 的问题），然后就没活儿了。」

Magpie 本身是本地模型网关：让 Claude Code、Codex、OpenCode 等编程 Agent 通过同一个端口使用任意模型与订阅。

## 2. 整体结构

```
         ┌──────────────────────────────────────────────┐
         │  Claude Code + Claude Opus 5.5               │
         │  3 条并行 /loop（无显式间隔，模型自定节奏）   │
         ├──────────────────────────────────────────────┤
         │ LOOP-01  GitHub issue / PR + Discord          │
         │ LOOP-02  X（Twitter）用户反馈                 │
         │ LOOP-03  清理屎山 / 沉淀教训 / 拉黑            │
         ├──────────────────────────────────────────────┤
         │ 底座：三端真机复现 + 记忆与设计文档 + 廉价前置过滤 │
         ├──────────────────────────────────────────────┤
         │ HUMAN：每晚一点时间「铲屎」（主要是 UI/UX）   │
         └──────────────────────────────────────────────┘
```

`/loop` 是 Claude Code 的内置命令：让同一段提示词反复执行。不带间隔时由模型按上一轮观察动态决定等待时间（OrcaRouter 依据官方文档总结为 1 分钟～1 小时之间）；三段提示词均未写间隔。宝玉在 Codex 实测默认约 1 小时。

## 3. 三条 Loop 的职责与指令要点

以下按 [Tony's Lab 的截图转录](https://u1-lab.xiaoxia.io/yetone-loop-workflow) 整理（英文拆解常按「仓库 / Discord / X」三个输入面概括，分组略有出入，实质一致）。

### LOOP-01 · 社区与代码（GitHub issue / PR + Discord）

- **issue**：仔细分析哪些值得修复或实现；修完/实现后**发版并回复**，不值得做的**也要回复**。
- **固定话术**：中转站广告商统一回复「感谢关注，日后会出相关合作方案，敬请期待」，不能一股脑把第三方中转站直接加进产品。
- **PR（最严格的一段）**：逐行 review 每行代码、每个逻辑，**把代码拉下来实际跑一遍**验证没有 bug；理由原文：「我怕有的人提的 PR，是无脑用 Coding Agent 乱写的，自己都没测过。」确认无误后才能合并，否则回复或关闭 PR。
- **Discord**：实时监控 Magpie Discord Server，**所有 channel 一个都不能漏**；有价值反馈就修复或加功能，值得讨论就继续讨论；在 Discord 里要**真实 @ 到人**，只写名字对方收不到通知。

### LOOP-02 · 舆情与反馈（X / Twitter）

- 盯推特上关于 magpie 的反馈；有价值的建议或真实可复现的 bug 就实现/修复，**上线后回复那条推文**。
- **前置廉价过滤**：「你应该先用便宜的决策模型比如 jev 去判断推文是不是与 magpie 相关，是不是 magpie 的反馈，如果不是直接忽略不要把内容转发给你，不然太浪费 Token 了。」
- 宝玉补充说明：Jev 是 TypeSafe AI 的判断题/选择题/打分模型，每百万输入 token 约 $0.042、输出免费。yetone 需要它，是因为「magpie」在英文里是「喜鹊」，关键词抓取噪音极大；若产品名足够稀有，未必需要这一层。

### LOOP-03 · 清理屎山与自我迭代

- 指令开头：「现在 magpie 完全是自动化更改代码和合并社区里的 PR」。
- 定时清理屎山代码和恶意代码，防止项目难以维护「以至于变废」。
- **总结教训**：哪些 PR 不该合、哪些验证不缜密，写进经验文件供后续 agent 参考，避免重复犯错。
- 把老是提交低质量代码的人拉入黑名单。

## 4. 真正让它跑起来的三块底座

### 4.1 真实三端复现环境

yetone 在评论区补充：准备一台 Mac、一台 Windows，再在 Windows 上开一个 Linux 虚拟机，三端复现环境齐备。**AI 每次都要在三端真实复现 bug，再去修**。被问到盯推特是否用 X CLI，回答是「所有的操作都是 browser use」。

### 4.2 记忆 + 仓库设计文档兜底决策

关于「AI 怎么做出符合作者心意的决策」，靠的是 Claude Code 的记忆系统与仓库中的设计文档。开发 Magpie 之初与 Claude Code 头脑风暴的内容被记进记忆文件，因此在审美和取舍上能做出比较贴合本人的判断。

仓库当前的文件结构直接体现了这套机制（均为公开一手资料）：

- [CLAUDE.md](https://github.com/yetone/magpie/blob/main/CLAUDE.md)：全文仅两行 `@AGENTS.md` 与 `@LESSONS.md`。
- [AGENTS.md](https://github.com/yetone/magpie/blob/main/AGENTS.md)：路由表，不自行写规则，只告诉 agent 干活前翻哪份文档——改子系统看 `docs/subsystems/`、写代码与审代码看 `docs/code-standards.md`、改用户可见文案看 `docs/translating.md`、审社区 PR 看 `docs/contributors.md`、改代码前看 `LESSONS.md`。
- [LESSONS.md](https://github.com/yetone/magpie/blob/main/LESSONS.md)：开头即声明「magpie's code is written, reviewed, merged and released by agents. Each night the day's commits are reviewed...」。每条经验按「规则 + 原因 + 证据（issue/commit 号）」记录，标注「Seen N×」；**同一教训在 3 个不同日期被复盘发现，就升格进 `docs/code-standards.md`**。文档持续按日更新到 2026 年 12 月。
- [docs/contributors.md](https://github.com/yetone/magpie/blob/main/docs/contributors.md)：把「先查有害改动」（`.github/`、发布脚本、新增网络地址/凭据读取/依赖/中转站等一律停止 review）、「不看就关」的情形、以及拉黑标准写成明确规则；但规定 **agent 只负责提出证据与建议，是否拉黑由维护者决定**。

### 4.3 用便宜模型挡在贵模型前面

LOOP-02 的 Jev 前置分类是「监听类任务」的通用降本模式：先用极低成本模型过滤噪音，只把真正的信号交给 Opus 5.5。作者自述每月在 Magpie + Alma 上支出至少 400 美元，另加约 200 美元用于工作，因此 token 成本不是小事。

## 5. 运行实证与演进

`LESSONS.md` 中可核验的迭代节奏（节选）：

| 时间段 | 提交 / 发布 | 复盘发现的问题 |
|---|---|---|
| 2026-10-05 | 220 commits、约 170 releases | 约 40 个是修当天或前一天刚发布的东西 |
| 2026-10-08 | 192 commits、18 releases | 2 条教训第 3 次出现，升格为代码规范 |
| 2026-10-11 05:20 – 10-14 04:00 | 602 commits、56 tags | 4 个提交只跑了选定 package 导致 main 变红；7 条教训升格 |
| 2026-10-14 04:16 – 10-15 07:30 | 275 commits、16 tags | 2 个安全漏洞（`Origin: null`、DNS rebinding）；1 个社区 UI PR 合并当天回滚 |
| 2026-10-16 – 10-18 | 73 + 77 commits | 移除 11 个已退役内置订阅约 3 万行；多会话并行跑全量测试互相超时 |

社区观察称「十天 2862 个 commit」；[ghfind](https://ghfind.com/collections/yetone) 统计到 11 月中旬累计约 8410 commits、2904 个版本。到 12 月，`LESSONS.md` 仍在逐日记录，说明「每晚复盘 + 教训回写」已经固化为项目制度，而非一次性演示。

## 6. 评价、争议与已知缺口

**被认可的先进之处**：把维护者没时间做的「分诊（triage）」拆成三条独立流水线，每条有独立输入、独立策略和独立唤醒理由；用真机实跑建立可验证性；用记忆与设计文档承接偏好；用每晚复盘形成自我迭代闭环。

**争议**：[WquGuru 的文章](https://x.com/wquguru/status/2109650264601117141) 引发「全 AI 自动化做软件到底行不行」的讨论，Magpie 被部分同行评价为「快餐式服务」「不太敢用」。常见反驳是：工程能力越强的人用 AI，产出优势越大，AI 不放宽质量门槛。

**评论区与机制层面的缺口**：

1. **并行工作区隔离与权限边界**：三条 loop 都可能改同一个 git 仓库，是否用 worktree / 合并队列 / 目录划分，以及 `deny` 规则共用还是独立，未公开。
2. **跨渠道去重**：GitHub、Discord、X 三路都收反馈，缺统一去重聚合层。
3. **「什么情况必须叫人」的规则**：写不清就会要么频繁打扰人、要么出事无人知晓。
4. **提示词注入 / 恶意 issue**：作者仅回应「现在已经很难了」。
5. **`/loop` 自身限制**（[OrcaRouter 整理](https://www.orcarouter.ai/blog/claude-code-loop-engineering-three-agents)）：循环任务**创建 7 天后自动删除**、只在 Claude Code 开着且空闲时触发、关机不补跑、恢复会话不还原自定节奏循环；单会话任务上限 50 个，三条远未触顶，真正瓶颈是工具调用竞争同一会话的注意力。
6. **成本**：每月四位数美元级别，不是零成本玩法。

## 7. 可复用的做法（按优先级）

1. **先搭验证环境，再让 AI 动手**：改完能在出问题的系统上真跑一遍，「已修复」才有意义；网页/服务端项目一个容器可能够用，多端项目要把每端备齐。
2. **提示词的主要篇幅写边界情况**：不值得修也要回复、广告统一话术、必须真实 @ 人、无关内容别送贵模型——提前想清会收到哪些奇怪输入。
3. **廉价模型前置过滤**：几乎所有监听类任务都能套用。
4. **建立可累积的教训库并设升格机制**：从每日复盘 → `LESSONS.md` → `code-standards.md`，让下一轮 agent 读到上一轮的错。
5. **项目早期就把偏好写下来**：想让 AI 少问你，先通过讨论把设计决策与审美偏好记进记忆和设计文档。
6. **人只保留机器判不了的那一小块**：产品取舍与 UI/UX 审美，并把每次人工纠偏顺手写进规则文件，逐步缩小「铲屎窗口」。

---

## 参考来源

- [yetone 原推（2026-10-13）](https://x.com/yetone/status/2109855710444237018)
- [宝玉整理帖（2026-10-14）](https://x.com/dotey/status/2110084393255514268) · [Today for AI 存档](https://todayforai.com/en/items/art-2e279279-5d5)
- [Tony's Lab：三条 loop 原始提示词与评论区](https://u1-lab.xiaoxia.io/yetone-loop-workflow)
- [OrcaRouter：Loop Engineering at Three Agents](https://www.orcarouter.ai/blog/claude-code-loop-engineering-three-agents)
- [WquGuru：yetone 的魔法](https://x.com/wquguru/status/2109650264601117141)
- [ghfind：木匠与流水线——开发者 yetone](https://ghfind.com/collections/yetone)
- 仓库一手文档：[CLAUDE.md](https://github.com/yetone/magpie/blob/main/CLAUDE.md) · [AGENTS.md](https://github.com/yetone/magpie/blob/main/AGENTS.md) · [LESSONS.md](https://github.com/yetone/magpie/blob/main/LESSONS.md) · [docs/contributors.md](https://github.com/yetone/magpie/blob/main/docs/contributors.md)
