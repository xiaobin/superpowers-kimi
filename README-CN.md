# Superpowers for Kimi Code CLI

Superpowers 是一套完整的编码代理软件开发方法论，基于一组可组合的技能和初始指令构建，确保你的代理在开发过程中始终遵循这些规范。

## 工作原理

从你启动编码代理的那一刻起，这套系统就开始发挥作用。当它发现你要构建某个功能时，它*不会*直接跳到写代码的环节。相反，它会先退一步，询问你真正想要实现什么。

在通过对话梳理出需求规格后，它会将设计文档分块展示给你，每一块都足够短小，便于你阅读和消化。

在你确认设计之后，代理会制定一份实现计划，详细到足以让一位热情高涨但品味不佳、缺乏判断力、没有项目背景且讨厌测试的初级工程师也能按部就班地执行。它强调真正的红/绿 TDD、YAGNI（你不会需要它）和 DRY（不要重复自己）原则。

接下来，只要你一声"开始"，它就会启动*子代理驱动开发*流程，派遣代理逐个完成工程任务，检查并评审它们的工作，持续向前推进。Kimi 经常能够连续自主工作数小时而不偏离你共同制定的计划。

这套系统还有很多细节，但以上就是它的核心。由于技能会自动触发，你不需要做任何特殊操作。你的编码代理自动拥有了 Superpowers。

## 安装

### 项目级（推荐）

这些技能已经放置在 `.agents/skills/` 目录中，当你在此目录下工作时，Kimi Code CLI 会自动发现并加载它们。

### 用户级（全局）

如果你想在所有项目中使用：

```bash
mkdir -p ~/.config/agents/skills
cp -r .agents/skills/* ~/.config/agents/skills/
```

或者在启动 Kimi 时指定 `--skills-dir` 参数：

```bash
kimi --skills-dir /path/to/superpowers-kimi/.agents/skills
```

## 基本工作流程

1. **brainstorming（头脑风暴）** - 在写代码之前激活。通过提问精炼粗糙的想法，探索替代方案，分块展示设计以获取验证。包含可选的**视觉伙伴**工具，支持在浏览器中展示原型和图表。保存设计文档。

2. **using-git-worktrees（使用 Git 工作树）** - 在设计获批后激活。在新分支上创建隔离的工作空间，运行项目初始化，验证干净的测试基线。

3. **writing-plans（编写计划）** - 在获批设计后激活。将工作分解为小块任务（每个 2-5 分钟）。每个任务都包含精确的文件路径、完整的代码和验证步骤。

4. **subagent-driven-development（子代理驱动开发）** 或 **executing-plans（执行计划）** - 在计划就绪后激活。为每个任务派遣全新的子代理进行两阶段评审（规格合规性评审，然后是代码质量评审），或以批量方式执行并设置人工检查点。

5. **test-driven-development（测试驱动开发）** - 在实现过程中激活。强制执行 RED-GREEN-REFACTOR：先写失败的测试，观察它失败，写最小化代码使其通过，观察测试通过，提交。删除在测试之前写的代码。

6. **requesting-code-review（请求代码评审）** - 在任务之间激活。对照计划进行评审，按严重程度报告问题。严重问题会阻止后续进展。

7. **finishing-a-development-branch（完成开发分支）** - 在任务完成后激活。验证测试，提供选项（合并/PR/保留/丢弃），清理工作树。

**代理在执行任何任务之前都会检查相关技能。** 这是强制性的工作流程，而非建议。

## 包含内容

### 技能库

**测试**
- **test-driven-development** - 红-绿-重构循环

**调试**
- **systematic-debugging** - 四阶段根因分析流程
- **verification-before-completion** - 确保问题真正被修复

**协作**
- **brainstorming** - 苏格拉底式设计精炼
- **writing-plans** - 详细的实现计划
- **executing-plans** - 带检查点的批量执行
- **dispatching-parallel-agents** - 并发的子代理工作流
- **requesting-code-review** - 预评审检查清单
- **receiving-code-review** - 响应评审反馈
- **using-git-worktrees** - 并行开发分支
- **finishing-a-development-branch** - 合并/PR 决策工作流
- **subagent-driven-development** - 带两阶段评审的快速迭代

**工具与参考资料**
- **visual-companion（视觉伙伴）** - 在头脑风暴期间提供基于浏览器的原型、图表和可视化 A/B 测试
- **spec-document-reviewer（规格文档评审）** - 在制定计划前验证设计规格
- **plan-document-reviewer（计划文档评审）** - 在执行前验证实现计划
- **code-reviewer（代码评审）** - 结构化的生产就绪性评审

**元技能**
- **writing-skills** - 按照最佳实践创建新技能
- **using-superpowers** - 技能系统介绍

## 非交互模式

在 yolo/非交互模式下运行（`AskUserQuestion` 不可用时），Superpowers 技能**不会**悄悄跳过用户选择门控。相反，代理在继续之前会输出一个可见的决策块：

```
--- ASSUMPTIONS（假设） ---
--- APPROACHES CONSIDERED（考虑的方案） ---
--- RECOMMENDATION（推荐） ---
--- NEXT STEP（下一步） ---
```

这确保你可以审查代理代你做出的每一个决策，并在下一条消息中覆盖它。

## 计划模式

Kimi CLI 有原生计划模式（`EnterPlanMode`/`ExitPlanMode`）。在 yolo 模式下两者都会自动批准，且 `ExitPlanMode` **会忽略任何 `options` 参数** —— 你的方案选择将不会展示给用户。Superpowers 技能优先于计划模式工作流。我们建议直接使用 `superpowers:brainstorming` 进行设计、`superpowers:writing-plans` 进行计划制定，而不是混用原生计划模式与 Superpowers。

## 理念

- **测试驱动开发** - 始终先写测试
- **系统化而非随意** - 流程胜过猜测
- **降低复杂度** - 简洁是首要目标
- **证据胜于宣称** - 在宣布成功之前先验证

## 许可证

MIT License

## 社区

Superpowers 由 [Jesse Vincent](https://blog.fsck.com) 和 [Prime Radiant](https://primeradiant.com) 团队构建。

这是原始 Superpowers 框架的 Kimi Code CLI 适配版本。

- **Discord**: [加入我们](https://discord.gg/35wsABTejz) 获取社区支持
- **原始仓库**: https://github.com/obra/superpowers
- **发布通知**: [订阅](https://primeradiant.com/superpowers/)

## 致谢

本项目基于 [Superpowers](https://github.com/obra/superpowers) 框架改编而来，感谢 Jesse Vincent 和 Prime Radiant 团队创造了这一卓越的编码代理软件开发方法论。
