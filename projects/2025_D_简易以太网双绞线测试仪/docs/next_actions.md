# Next Actions

当前阶段：P2 硬件框图与通道表基本完成。

下一阶段：P3 V0 软件 Mock。

## 下一步 3 个最小可执行任务

1. 创建 `docs/v0_mock_plan.md`
   - 定义双端检测、单端检测的 mock 状态机。
   - 定义显示字段、串口日志字段、5s 超时和错误状态。
   - mock 数据必须覆盖 `CH-SEQ`、`CH-SHIELD`、`CH-R-DC`、`CH-LEN-RC`、`CH-SHORT`。

2. 创建 `docs/firmware_interface_contract.md`
   - 把 `measurement_channel_table.md` 中的通道转成固件接口约定。
   - 只定义函数名、输入输出、mock 数据结构和日志字段，不写具体驱动代码。

3. 使用 prompt_generator 生成 P3 执行提示词
   - 明确是否允许写固件代码。
   - 若允许写代码，只做 V0 mock，不接真实硬件。
   - 完成后更新 `project_status.md`、`design_decisions.md`、`lessons_learned.md`。

## 本轮不要做

- 不写固件代码。
- 不重做 P0 读题。
- 不重做 P1 三套方案。
- 不重做 P2 硬件框图与通道表，除非明确要求审查或补充。
- 不把任何未实测指标写成已验证。
