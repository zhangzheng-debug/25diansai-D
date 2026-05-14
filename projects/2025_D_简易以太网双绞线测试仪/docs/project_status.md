# Project Status

状态更新时间：2026-05-14

## 当前项目阶段

当前阶段：P3 V0 软件 Mock 准备阶段，V0 Mock 接口收口已完成（文档级）。

当前证据等级：E2 文档完成。已有 V0 mock 计划和固件接口契约，但尚未创建固件工程、未编译、未运行、未接真实硬件。

下一步：在用户确认允许后，才创建最小 firmware mock 工程。

判断依据：

- P0 读题与评分表已由 `problem_ocr.md`、`problem_spec.md`、`scoring_matrix.md` 基本完成。
- P1 三套方案设计已由 `scheme_design.md` 和 `design_decisions.md` 基本完成。
- P2 已形成 `hardware_block_diagram.md`、`rj45_pin_and_pairs.md`、`measurement_channel_table.md`。
- P2 仍需后续实物选型和原理图审查，但 P3 V0 Mock 可以先按抽象接口推进。
- P3 已形成 `v0_mock_plan.md` 和 `firmware_interface_contract.md`，当前只完成文档级接口收口。

## Agent OS 辅助能力

- `prompt_generator` 已可用：当下一步需求模糊时，可先生成阶段执行、调试纠错、审查验收或复盘学习提示词。
- 使用 prompt_generator 不改变当前工程阶段；当前工程阶段以本文件“当前项目阶段”为准。
- prompt_generator 必须读取本文件，避免重复 P0/P1。

## 已完成阶段

| 阶段 | 状态 | 依据文件 | 说明 |
| --- | --- | --- | --- |
| P0 读题与评分表 | 基本完成 | `problem_ocr.md`、`problem_spec.md`、`scoring_matrix.md` | 已完成 OCR、基本/发挥要求、评分矩阵、风险和降级拆解 |
| P1 三套方案设计 | 基本完成 | `scheme_design.md`、`design_decisions.md` | 已给出保守完赛版、均衡冲分版、高分挑战版，并确定“均衡规划，保守顺序实现” |
| P2 硬件框图与通道表 | 基本完成 | `hardware_block_diagram.md`、`rj45_pin_and_pairs.md`、`measurement_channel_table.md` | 已定义硬件结构、RJ45 pin/线对、测量通道和高频隔离边界 |

## 正在进行阶段

| 阶段 | 当前目标 | 产物 |
| --- | --- | --- |
| P3 V0 软件 Mock | 不接真实硬件，先完成状态机、mock 场景、显示字段、日志字段和接口边界收口；下一步再写最小固件 mock | `v0_mock_plan.md`、`firmware_interface_contract.md`、后续最小固件 mock |

## 下一阶段

| 阶段 | 启动条件 |
| --- | --- |
| P4 V1 线序检测 | P3 V0 软件 Mock 能稳定跑通状态机、界面、日志和 mock 数据 |

## 阶段列表与完成标准

| 阶段 | 名称 | 完成标准 |
| --- | --- | --- |
| P0 | 读题与评分表 | `problem_ocr.md`、`problem_spec.md`、`scoring_matrix.md` 已完成；基本要求、发挥要求、限制条件、评分点、风险点、降级方案明确 |
| P1 | 三套方案设计 | `scheme_design.md` 已完成保守完赛版、均衡冲分版、高分挑战版；`design_decisions.md` 已记录推荐主线 |
| P2 | 硬件框图与通道表 | 完成系统硬件框图、RJ45 pin/线对表、测量通道表、电源/地/保护/切换/ADC 路径说明；高频模块必须隔离标注 |
| P3 | V0 软件 Mock | 不接真实硬件，完成按键、双端/单端界面、状态机、串口日志、mock 测量结果；5s 超时框架可运行 |
| P4 | V1 线序检测 | 双端连接下能输出 pin-to-pin 映射表，并正确识别直连/交叉；记录原始扫描表 |
| P5 | V2 类型识别 | 能区分 UTP/SFTP 或在接触异常时显示未知；记录屏蔽外壳检测原始值 |
| P6 | V3 直流电阻测量 | 完成路径电阻扣除、ADC 原始值记录、标准电阻/已知线缆误差表；目标为 1m~50m、误差不大于 10% |
| P7 | V4 长度估算 | 单端 10m~50m 长度估算误差不大于 5%；保留冲击 1m~50m、1% 的标定数据 |
| P8 | V5 短路定位 | 先稳定检测线对间短路存在；再尝试 1m~50m 短路位置估算和误差表 |
| P9 | V6 交流衰减测量 | 高频模块独立验证 30MHz `UiPP`、`UoPP`、dB 和重复性；失败不得影响基础功能 |
| P10 | 报告与复盘 | 报告包含方案、原理、硬件、软件、算法、测试数据、误差分析、问题改进；更新 `lessons_learned.md`、`failure_log.md` 和必要 pattern |

## 当前阻塞点

- 尚未确定实际 MCU、显示屏、按键、电源和 RJ45 座型号。
- V0 mock 的状态机、显示字段、日志字段和 mock 场景已文档化，但尚未写固件代码。
- 尚未确认 P3 使用的开发板、显示屏、工具链和串口日志实现方式。
- 尚未创建最小 firmware mock 工程，不能写成 E3/E4。
- 低阻测量后续仍需在 P6 前确认采用继电器、模拟开关还是手动跳线验证路径。
- 高频 30MHz 衰减仍是隔离冲分项，不应进入 P2 基础链路。

## 下一次启动时应该执行的任务

优先执行 P3，不要重复 P0/P1/P2，除非用户明确要求重做或审查。

下一次启动时应读取：

1. `docs/project_status.md`
2. `docs/hardware_block_diagram.md`
3. `docs/rj45_pin_and_pairs.md`
4. `docs/measurement_channel_table.md`
5. `docs/test_plan.md`
6. `skills/firmware_builder/SKILL.md`

下一次应做：

1. 先由用户确认是否允许创建最小 firmware mock 工程。
2. 若允许写代码，使用 `firmware_builder` 按 `v0_mock_plan.md` 和 `firmware_interface_contract.md` 实现最小 V0 mock。
3. 若不允许写代码，只做 P3 文档审查，不推进 V1 线序检测。

## 禁止重复规则

- 禁止无用户要求重复执行 P0 读题与评分表。
- 禁止无用户要求重复执行 P1 三套方案设计。
- 禁止无用户要求重复执行 P2 硬件框图与通道表。
- 若必须回看 P0/P1/P2，只允许读取并引用已有文档，不重新生成整套拆题、方案或硬件规划。
- 新输出必须推动 P3 或后续阶段。
