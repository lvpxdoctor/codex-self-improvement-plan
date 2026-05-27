# codex-self-improvement-plan

一个用于 Codex 的自我改进工作流 skill：回顾近期工作历史，找出重复、耗时、容易出错或依赖大量上下文的流程，先列出候选清单，再由用户决定是否沉淀成 skill、subagent 或 automation。

它的重点不是自动创建资产，而是帮助你避免“看到一个重复动作就立刻打包”的冲动：先收集证据、检查已有覆盖、判断价值，再用最小合适形式沉淀。

## 适合什么时候用

- 你想复盘最近一段时间 Codex 帮你做过的工作。
- 你感觉某些流程反复出现，但不确定是否值得做成 skill。
- 你想整理自己的 Codex skills、custom agents、automations，避免重复和膨胀。
- 你希望 Codex 在创建新资产前，先给出候选、证据、已有覆盖和推荐形态。

## 它会做什么

这个 skill 会按固定流程工作：

1. 收集最近 Codex 会话、任务摘要、memories、rollout 摘要等证据。
2. 识别重复出现、耗时、容易出错或上下文重的工作流。
3. 对照已有 skills、custom agents 和 automations。
4. 输出短名单，说明证据、频率、已有覆盖和推荐形态。
5. 等待用户选择。
6. 用户选择后，先梳理流程草案并询问补充。
7. 融合用户想法后，再创建或扩展资产。

## 设计原则

- 没有用户明确选择，不创建或修改任何资产。
- 优先扩展已有资产，而不是重复新建。
- 只沉淀范围窄、可重复、可验证、来源可追踪的流程。
- 跳过一次性、模糊、证据弱、敏感或维护成本高的想法。
- 输出必须让用户能判断“值得做、不值得做、还是需要更多证据”。

## 安装

把仓库放到你的 Codex skills 目录中，目录名保持为 `codex-self-improvement-plan`：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/lvpxdoctor/codex-self-improvement-plan.git ~/.codex/skills/codex-self-improvement-plan
```

如果你已经把仓库 clone 到其他位置，也可以复制或同步整个目录到：

```text
~/.codex/skills/codex-self-improvement-plan
```

目录结构应类似：

```text
codex-self-improvement-plan/
├── SKILL.md
├── README.md
├── LICENSE
└── agents/
    └── openai.yaml
```

## 使用方式

在 Codex 对话中可以直接说：

```text
codex自我提升计划
```

或更具体一点：

```text
用 codex-self-improvement-plan 回顾我最近 30 天的 Codex 工作，找出值得沉淀的重复流程。
```

skill 会先输出候选清单，并在你明确选择前停止，不会直接创建新的 skill、subagent 或 automation。

## 输出示例

它会倾向于输出类似这样的短名单：

```markdown
| 工作流 | 证据和日期 | 频率/置信度 | 已有覆盖 | 推荐形态 | 理由 |
|---|---|---|---|---|---|
| 发布小型 skill 到 GitHub | 2026-05-27 等 | 中 | 缺失 | skill | 步骤稳定，输出可验证 |
| 每周整理自动化状态 | 多次运维会话 | 高 | 可扩展 | extend existing | 已有 automation 相关规则，只需补状态检查 |
```

然后询问：

```text
你想把哪个流程沉淀成资产？
可以选择一个、多个，或回复“都不做”。
在你选择前，我不会创建或修改任何 skill、subagent 或 automation。
```

## 文件说明

- `SKILL.md`：skill 主体说明和强制流程。
- `agents/openai.yaml`：OpenAI/Codex 侧展示信息和默认提示词。
- `README.md`：公开仓库说明。
- `LICENSE`：MIT 许可证。

## 许可证

MIT
