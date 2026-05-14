# 2025 D 简易以太网双绞线测试仪

本项目是 2025 年 D 题复现项目。

目标不是无脑复刻，而是训练测量类题工程能力：读题、拆指标、做方案、控风险、写固件、做测试、写报告和复盘。

当前阶段先完成拆题、方案、测试计划，再做硬件和固件。

## 目录说明

- `docs/`：题目规格、评分矩阵、设计决策、风险、测试、故障和复盘。
- `firmware/`：后续放 MCU 固件工程。
- `hardware/`：后续放原理图、接线图、BOM、PCB 和夹具说明。
- `data/`：后续放测试原始数据、标定数据、误差表。
- `reports/`：后续放报告草稿、图片和最终材料。
- `scripts/`：后续放数据处理或辅助脚本。

## 下一步任务

1. 对题目图片进行 OCR 或提供题目文字。
2. 用 `skills/problem_parser/SKILL.md` 完善 `docs/problem_spec.md` 和 `docs/scoring_matrix.md`。
3. 用 `skills/scheme_designer/SKILL.md` 生成三套方案。
4. 根据方案更新 `docs/risk_register.md` 和 `docs/test_plan.md`。
