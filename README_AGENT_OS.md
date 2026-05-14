# DianSai Agent OS 使用说明

这是一个面向电赛备赛的文件驱动 Agent OS。它不用数据库、不做复杂框架，主要靠 Markdown 记录题目、方案、风险、测试、故障和复盘，让每次做题都留下下一次能复用的经验。

## 每次开始一个题怎么用

1. 在 `projects/` 下新建题目目录。
2. 先填 `docs/problem_spec.md` 和 `docs/scoring_matrix.md`，不要急着写代码。
3. 让 Agent 按 `skills/problem_parser/SKILL.md` 拆题。
4. 再按 `skills/scheme_designer/SKILL.md` 做三套方案：保守完赛、均衡冲分、高分挑战。
5. 把关键取舍写进 `docs/design_decisions.md`，把风险写进 `docs/risk_register.md`。

## 出错时怎么用

出错先打开当前项目的 `docs/failure_log.md`，按模板记录现象、输入、输出、假设和验证步骤。再让 Agent 使用 `skills/debug_diagnoser/SKILL.md` 排查。不要一次改很多模块，先验证供电、接线、GND、串口、引脚复用、ADC 参考和单位换算。

## 做完阶段怎么复盘

每完成一个阶段，更新：

- `docs/lessons_learned.md`
- `docs/design_decisions.md`
- `docs/failure_log.md`
- 必要时补充 `memory/cases/` 或 `memory/patterns/`

复盘不是写感想，要写下次能执行的规则。

## 如何让 Agent 学习进化

如果经验只适用于当前题，放进 `memory/cases/`。
如果经验适用于一类题，放进 `memory/patterns/`。
如果它会改变 Agent 未来的工作方式，先写到 `memory/skill_update_proposals/`，不要直接改 Skill。只有你明确要求更新 Skill 时，才修改 `skills/*/SKILL.md`。

## 如何生成下一步提示词

当你知道大方向但不知道怎么让 Agent 精准执行时，使用 `skills/prompt_generator/SKILL.md`。

它只生成可复制给 Codex/Agent 的提示词，不直接执行工程任务。生成前应读取当前项目的 `docs/project_status.md`，避免重复已完成阶段。

适合这样问：

```text
请用 prompt_generator，把“我想让它进入 P2 硬件规划”变成正式阶段执行提示词。
```

如果你的需求太模糊，prompt_generator 应输出“建议确认版提示词”，先帮你补清边界。

## 人机协同规则入口

复杂协同问题、模糊输入、Checkpoint Report、GitHub diff 审查和路线切换，优先查看 `HUMAN_AI_COLLABORATION_RULES.md`。

它定义了“用户 - 网页端 GPT - Codex - GitHub”的协作边界：模糊输入先收口，执行前要有短任务卡，任何“完成”都必须说明证据等级。

## 为什么不做复杂框架

电赛现场最怕系统本身变成负担。Markdown 文件能直接读、直接改、直接打印，断网也可用。这个系统追求稳定、清楚、可复盘，不追求炫技。

## 典型提示词

```text
请按 AGENTS.md 启动流程，读取 2025_D 项目上下文，然后用 problem_parser 拆题。
```

```text
请基于 problem_spec 和 scoring_matrix，使用 scheme_designer 给出保守、均衡、冲分三套方案。
```

```text
现在 ADC 测量值偏高 15%，请使用 debug_diagnoser，先列验证步骤，不要直接重写代码。
```

```text
本阶段完成了线序检测和 UTP/SFTP 识别，请使用 meta_learner 做复盘，并提出 pattern 或 skill 更新建议。
```

```text
请用 prompt_generator，把“现在进入 P2，不要重复拆题和方案”改写成可直接发给 Codex 的阶段执行提示词。
```
