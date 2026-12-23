# 零编程基础：从 0 构建一个 AI 应用的推荐阅读顺序

> 整理日期：2026-12-23 · 面向**没有任何编程基础**、想借 AI 从零做出一个真实应用的人
> 配套文档：[Magpie 工作流整理](./magpie-workflow.md)（那是「产品已有初步形态之后」的迭代策略；本文是它的前置半段：0 → 1）

## 总览：按这个顺序读

| 顺序 | 案例 / 作者 | 一句话定位 | 现在读吗 |
|---|---|---|---|
| 1 | [Respiro · Kostiantyn Vlasenko（Anthropic 官方案例）](https://claude.com/resources/articles/how-a-non-technical-project-manager-built-and-shipped-a-stress-management-app-with-claude-code-in-six-weeks) | 零代码项目经理 6 周把 iOS App 上架，和你起点最接近 | **必读** |
| 2 | [MenuGen · Andrej Karpathy](https://karpathy.bearblog.dev/vibe-coding-menugen/) | 「vibe coding」提出者的全栈踩坑实录，专治「一句话生成 App」幻觉 | **必读** |
| 3 | [voice-input-src · yetone](https://github.com/yetone/voice-input-src) | 一段约千字 Prompt 生成完整应用，看「需求怎么写到足够清楚」 | **选读，只看不跑** |
| 4 | [Present.app · Simon Willison](https://simonwillison.net/2026/Feb/25/present/) | 45 分钟做出自用小工具，附起始 Prompt、对话记录与代码导览 | **轻松加餐** |
| 5 | [Context · Indragie Karunaratne](https://www.indragie.com/blog/i-shipped-a-macos-app-built-entirely-by-claude-code) | 资深 Mac 开发者的工程规范与上下文管理方法 | **暂缓，进阶再看** |
| 6 | [syntaqlite · Lalit Maganti](https://lalitm.com/post/building-syntaqlite-ai/) | 严肃项目里 AI 的能力边界，带 4000 字日志与证据 | **暂缓，进阶再看** |

---

## 1. 先读：Respiro（建立信心 + 建立正确角色感）

- **链接**：[How a non-technical project manager built and shipped a stress management app with Claude Code in six weeks](https://claude.com/resources/articles/how-a-non-technical-project-manager-built-and-shipped-a-stress-management-app-with-claude-code-in-six-weeks)（Anthropic 官方，2026-05）
- **故事**：作者 Kostiantyn Vlasenko 是游戏公司项目经理，十年工作经验，2026 年 2 月前**没写过一行代码**。为参加 Claude Code Hackathon，用 72 小时做出 MVP，约 6 周后 Respiro（实时检测压力并引导呼吸练习的 iOS App）上架 App Store，已有数百用户。
- **为什么排第一**：他的起点和你一样，而且文章的重点恰好不是编程技巧，而是「非程序员靠什么赢」——把带团队的经验迁移成带 AI agent：让 Claude 组织出 15+ 个分工角色并行干活；不会配 Apple 开发者后台、Sentry、Amplitude，就**截图发给 Claude 问「这一步该点什么」**；React Native 版不好测，就让 Claude 几小时重写成 Swift，不心疼推倒重来。
- **怎么读**：直接跳过「TCA 架构」「subagent 分工」等技术名词，只盯三件事——**他怎么提需求、怎么把卡住的画面交给 AI、怎么一步步把东西真正交到用户手里**。他自己的两句话最值得记：「项目管理经验比写代码能力更重要」「做产品其实不难，讲清它的价值才难」。

## 2. 再读：MenuGen（建立对「真实成本」的预期）

- **链接**：[Vibe coding MenuGen](https://karpathy.bearblog.dev/vibe-coding-menugen/)（Andrej Karpathy，2025-04；[配套推文](https://x.com/karpathy/status/1917961248031080455)）
- **故事**：「vibe coding」一词的提出者、自称几乎没有 Web 开发经验的 Karpathy，用 Cursor + Claude 3.7 从零做出 [menugen.app](https://www.menugen.app/)（拍菜单生成菜品插图），带登录、支付并真的收费，100% 代码由 AI 写成。
- **为什么排第二**：Respiro 给你信心，这篇给你防幻觉的清醒剂，且同样是非 Web 开发者视角。最值钱的三个数字/结论：
  - 本地原型几分钟出来，「感觉完成了 80%」——**实际才 20%**；
  - 后面一周几乎全耗在**浏览器标签页之间**：API key、限流、文档过时、Vercel 部署的 `.env.local` 被 `.gitignore` 排除、买域名配 DNS、Clerk 登录、Stripe 支付；
  - 人类审查救了一次设计错误：AI 想用邮箱匹配付款与用户积分，他指出付款邮箱可能与登录邮箱不同，要求改传唯一 user id。
- **怎么读**：不用纠结每段 API 配置细节，重点感受「AI 写代码很快，把应用真正上线很慢」这个结构性事实，以及**人最不可替代的动作是审查关键假设**。

## 3. 浏览：voice-input-src（看「规格」长什么样）

- **链接**：[yetone/voice-input-src](https://github.com/yetone/voice-input-src)（2026-03）；中文圈复刻讨论见 [V2EX 帖](https://www.v2ex.com/t/1202162)
- **故事**：仓库里没有任何代码文件，README 只有一条 `claude --dangerously-skip-permissions -p "..."` 命令加约千字自然语言规格，一次生成完整 macOS 菜单栏语音输入法。社区用 Codex（GPT-5.4）原样复刻成功，由此引出「**Code is cheap, show me the prompt**」。
- **为什么排第三**：让你直观看到「把需求写到 AI 一次做对」究竟要具体到什么程度（按住 Fn、抑制事件传递、默认简体中文、波形由实时音频 RMS 驱动、CJK 输入法下先切 ASCII 再粘贴、LLM 只保守纠错、仅菜单栏运行、SwiftPM 打包……）。
- **怎么读**：**只读 README 那段需求文字，不要照跑命令**——它是 macOS Swift 应用，而你是 Windows；这条命令带 `--dangerously-skip-permissions`，也不适合新手直接模仿。

## 4. 轻松加餐：Present.app（原样公开全过程）

- **链接**：[I vibe coded my dream macOS presentation app](https://simonwillison.net/2026/Feb/25/present/)（Simon Willison，2026-02）；[GitHub 仓库](https://github.com/simonw/present) · [起始 Prompt 与对话记录](https://gisthost.github.io/?bfbc338977ceb71e298e4d4d5ac7d63c/page-001.html#msg-2026-02-21T05-53-43-395Z) · [代码线性导览 walkthrough.md](https://github.com/simonw/present/blob/main/walkthrough.md)
- **故事**：讲演前一晚 45 分钟用 SwiftUI 做出一个「每页幻灯片是一个 URL」的演示 App，全程没打开 Xcode，产物仅 355KB；第二句 prompt 又加了手机遥控的本地 Web 服务。
- **为什么值得看**：他公开了起始 Prompt、完整对话转录和后面的代码导览，是观察「一轮轮怎么把需求说清楚」最透明的样本；还顺手指出手写 HTTP 路由带来的 CSRF 隐患，示范了「事后让 AI 带自己通读代码」这一习惯。

## 5–6. 暂时不要读（会劝退，但以后很有价值）

- **[Context · Indragie Karunaratne](https://www.indragie.com/blog/i-shipped-a-macos-app-built-entirely-by-claude-code)**（2025-07）：2008 年起做 Mac 软件的资深开发者，用 Claude Code 做出约 2 万行原生 macOS 应用，手写不到 1000 行。方法论密度极高（CLAUDE.md 约束、先读源码与文档再总结、详 Spec、先计划后实现、build/test/截图反馈环、2000 行自动化发布脚本），但需要 Swift 并发、Xcode 签名公证等背景。**等你自己做完一两个小工具再回来读。**
- **[syntaqlite · Lalit Maganti](https://lalitm.com/post/building-syntaqlite-ai/)**（2026-04，[Simon Willison 推荐](https://simonwillison.net/2026/Apr/5/building-with-ai/)）：8 年夙愿、3 个月 250 小时从零做出 SQLite 解析/格式化/校验/LSP 工具链；第一个月纯 vibe coding 的原型全部推倒重写。核心结论「AI 是实现的放大器，却是设计的危险替代品」非常深刻，但涉及语法树、Rust、上游 1,390 个测试文件的差分验证。**留到进阶阶段。**

---

## 给零基础读者的三条实操提醒

1. **MVP 快 ≠ 上线快**：72 小时做出能跑的东西，和 6 周真正上架之间隔着账号、密钥、配置、审核、支付、分发。给自己的时间表留足这段。
2. **最大的摩擦往往不是代码**：而是登录/付款/域名/API key/后台配置。Karpathy 明确说，他大部分时间花在浏览器里当「胶水工」，而不是代码编辑器里。
3. **最小起步路径**：先选一个只解决自己麻烦的小工具 → 让 AI 在本地跑通 → 卡住就截图、贴报错、说清「我点哪里、期望发生什么」→ 反复几轮 → 跑通了再考虑要不要加登录、支付、上架。**你真正要练的不是语法，是把需求说具体，以及判断 AI 交出来的东西对不对。**

---

## 参考链接汇总

1. [Respiro · Anthropic 官方专访](https://claude.com/resources/articles/how-a-non-technical-project-manager-built-and-shipped-a-stress-management-app-with-claude-code-in-six-weeks)
2. [Karpathy · Vibe coding MenuGen](https://karpathy.bearblog.dev/vibe-coding-menugen/)
3. [yetone · voice-input-src](https://github.com/yetone/voice-input-src) · [V2EX 复刻帖](https://www.v2ex.com/t/1202162)
4. [Simon Willison · Present.app](https://simonwillison.net/2026/Feb/25/present/) · [仓库](https://github.com/simonw/present) · [对话记录](https://gisthost.github.io/?bfbc338977ceb71e298e4d4d5ac7d63c/page-001.html#msg-2026-02-21T05-53-43-395Z) · [walkthrough.md](https://github.com/simonw/present/blob/main/walkthrough.md)
5. [Indragie Karunaratne · I Shipped a macOS App Built Entirely by Claude Code](https://www.indragie.com/blog/i-shipped-a-macos-app-built-entirely-by-claude-code) · [Context 仓库](https://github.com/indragiek/Context)
6. [Lalit Maganti · Eight years of wanting, three months of building with AI](https://lalitm.com/post/building-syntaqlite-ai/) · [syntaqlite 仓库](https://github.com/LalitMaganti/syntaqlite) · [Simon Willison 推荐](https://simonwillison.net/2026/Apr/5/building-with-ai/)
