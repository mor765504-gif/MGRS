<p align="center">
  <img src="https://github.com/Mimi-personal-agent.png" alt="Mimi" width="84" />
</p>

<h1 align="center">MGRS · 一起讨论 Agent 该怎么替人做事</h1>

<p align="center">
  <a href="MGRS.md"><img alt="MGRS v0.1" src="https://img.shields.io/badge/MGRS-v0.1-8B5CF6?style=flat-square"></a>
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

我把它放出来，是因为我自己用着顺手的做法，放到你那里可能反而很烦。比如每周都开的例会，你早就跟助手说好了可以直接改，它还来问一遍干嘛？我很想听听你当时是怎么交代的。看到草案里有一句放到你那里就说不通，也可以直接来改。[参与共创](CONTRIBUTING.md)

[阅读指南：先谈原则，再谈实现](docs/README.md) · [我为什么做秘秘](docs/MIMI-OVERVIEW.md) · [MGRS 的设计想法](docs/000-philosophy.md) · [还想一起讨论的问题](docs/OPEN-QUESTIONS.md) · [六部分架构与治理索引](MGRS.md) · [十六条治理准则](spec/01-purpose-and-boundaries.md#mgrs-1)

## 从治理原则到完整架构

这次我把秘秘的多设备、模型接入、记忆、工坊、工具、GenUI 与持续工作重新放到同一套架构下。这并没有改变 MGRS 最初想讨论的事情：用户交代的工作怎样跨设备、跨模型、跨时间仍然受同一份有效委托约束。

```mermaid
flowchart TB
    U["用户：目标、授权与接管"] --> C["手机 / 电脑 / Web / CLI"]
    C <--> R["统一协议 · Remote"]
    R <--> H["Mimi Home · 唯一 Core / T0"]
    H --- I["四层记忆 · Persona · 任务 · 权限"]
    H --> W["本地设备 / 云电脑 / VPS · Worker"]
    W -->|成果与真实回执| H
    H --> G["跨端交付 · GenUI"]
    G --> C
    classDef core fill:#F0E7F3,stroke:#72246C,color:#402044
    class H core
```

[完整架构图解](docs/007-architecture-baseline.md) · [设计决定 D19](docs/DECISIONS.md#d19)

这些图描述 Mimi 的目标架构，不新增治理条文，也不代表产品已完成验收。六部分和十六条治理准则保持原有结构。

MGRS 0.1 是秘秘的专有治理框架草案，公开供讨论和修订。规范文本按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权，可复制、翻译、改编与再分发，条件为署名；许可证全文见 [LICENSE](LICENSE)。[项目定位与许可](NOTICE.md)
