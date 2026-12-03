<p align="center">
  <img src="https://github.com/Mimi-personal-agent.png" alt="Mimi" width="84" />
</p>

<h1 align="center">MGRS · 一起讨论 Agent 该怎么替人做事</h1>

<p align="center">
  <a href="MGRS.md"><img alt="MGRS v0.2" src="https://img.shields.io/badge/MGRS-v0.2-8B5CF6?style=flat-square"></a>
  <a href="docs/OPEN-QUESTIONS.md"><img alt="Status Draft" src="https://img.shields.io/badge/Status-Draft-F59E0B?style=flat-square"></a>
  <a href="MGRS.md"><img alt="Agent Governance" src="https://img.shields.io/badge/Agent-Governance-2563EB?style=flat-square"></a>
</p>

<p align="center">
  <a href="MGRS.md"><img alt="Structure 6 Parts" src="https://img.shields.io/badge/Structure-6_Parts-64748B?style=flat-square"></a>
  <a href="docs/README.md"><img alt="Docs Available" src="https://img.shields.io/badge/Docs-Available-16A34A?style=flat-square"></a>
  <a href="LICENSE"><img alt="License CC BY 4.0" src="https://img.shields.io/badge/License-CC_BY_4.0-64748B?style=flat-square"></a>
</p>

我最早做秘秘，就是自己的日程多到根本理不过来。比如我跟它说「帮我腾出周五下午」。那天有两场会，它要是帮我看看这两场各自还能挪到什么时候，我就省事很多。可假如我只打算挪其中一场，它已经把两封改期邮件都发了，那我还得一个个去跟人家解释。

这也是我为什么想单独聊聊 Agent 治理。找空档这种事，秘秘尽管自己想办法，我也没兴趣规定它先看哪封邮件。如果我刚刚补过一句「这场我去，你别动」，不管后面是哪个 Agent 在排日程，它都得听得到。我愿意给它看会议邀请，可也想自己决定哪几封私人邮件用不着翻。MGRS（Mimi Governed Runtime Standard）就是我在开发 Mimi Harness、处理这些组件协作问题时逐渐整理出来的治理框架。[MGRS 协议索引](MGRS.md)

用久了以后，还有一件很实际的事：同一类材料翻过好几次、顺手的检索顺序摸出来了，总不能每开一个新会话都像第一天见面一样重新试一遍。在 **MGRS 0.2** 里，我把原有的六部分运行架构往“受治理的持续学习”走了一步：规范要求秘秘能够在本地学习授权范围内把真实办成过事、改对过错的方法自动总结成**普通 Skill（Native Skill）**并在本域直接复用与修正，只有跨 Profile 分发或涉及受管能力扩展时才走 **受管 Skill（Managed Skill / P6）** 审批发布；底层依然只用 Hermes 一套运行循环和 Core 唯一账本，方法学会了也不多给半点行动权限。[第八条 · 持续学习、经验复用与 Skill 生命周期](spec/08-skill-lifecycle.md#mgrs-8)

我把它放出来，是因为我自己用着顺手的做法，放到你那里可能反而很烦。比如每周都开的例会，你早就跟助手说好了可以直接改，它还来问一遍干嘛？我很想听听你当时是怎么交代的。看到草案里有一句放到你那里就说不通，也可以直接来改。[参与共创](CONTRIBUTING.md)

[阅读指南：先谈原则，再谈实现](docs/README.md) · [我为什么做秘秘](docs/MIMI-OVERVIEW.md) · [MGRS 的设计想法](docs/000-philosophy.md) · [还想一起讨论的问题](docs/OPEN-QUESTIONS.md) · [六部分架构与治理索引](MGRS.md) · [十六条治理准则](spec/01-purpose-and-boundaries.md#mgrs-1)

## 0.2 · 工程证据

已有历史工程记录：**14/14 治理公理定向检查、56/56 子断言、120/120 故障检出、65/65 业务修复、55/55 合规等待、12/12 隔离补丁复验**。0.2 持续学习、Skill 分层治理与三方六指标基准已有源码，实际迁移成绩待核验。

[0.2 工程证据与评测](docs/sources/2026-12-04-mgrs-0.2-engineering-evidence.md) · [治理矩阵与 RepairBench 记录](docs/sources/2026-11-29-vnext18-governance-tests.md) · [版本变更](CHANGELOG.md)

MGRS 0.2 是秘秘的专有治理框架演进草案，公开供讨论和修订（见 [D11](docs/DECISIONS.md) 与 [D19](docs/DECISIONS.md#d19)）。规范文本按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权，可复制、翻译、改编与再分发，条件为署名；许可证全文见 [LICENSE](LICENSE)。[项目定位与许可](NOTICE.md)
