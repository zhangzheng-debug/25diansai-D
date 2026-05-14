# Next Actions

当前阶段：P3 V0 软件 Mock 准备阶段。

当前状态：P3 V0 Mock 文档级接口收口已经完成。

当前证据等级：E2 文档完成。已有 `docs/v0_mock_plan.md` 和 `docs/firmware_interface_contract.md`，但尚未创建固件工程、未编译、未运行、未接真实硬件。

下一步：用户确认允许写代码后，进入 P3 最小 V0 Mock 固件实现。

## 下一步最小可执行任务

只在用户明确允许写代码后执行：

1. 创建最小 `firmware/` mock 工程或工程骨架。
2. 实现菜单和状态机，覆盖 BOOT、IDLE、MODE_SELECT、DUAL/SINGLE READY、RUNNING、RESULT、ERROR、TIMEOUT。
3. 实现 `mock_measurement` 数据，覆盖直连 UTP、交叉 SFTP、线序异常、单端长度、单端短路、超时、接触异常样本。
4. 实现 `display` 输出，所有真实测量字段必须标注为 mock。
5. 实现 `uart_log` 输出，字段对齐 `firmware_interface_contract.md`。
6. 保持不接真实硬件，只验证 V0 Mock 流程闭环。

## 本轮不要做

- 不写固件代码，除非用户明确进入下一轮并允许写代码。
- 不接真实硬件。
- 不做 30MHz 衰减。
- 不做 V1 线序真实检测。
- 不做 ADC、定时器、继电器或 RJ45 切换真实驱动。
- 不重做 P0 读题、P1 三套方案、P2 硬件框图与通道表。
- 不把 mock 运行写成真实测量完成。

## 下一轮启动时必须读取

1. `docs/project_status.md`
2. `docs/v0_mock_plan.md`
3. `docs/firmware_interface_contract.md`
4. `skills/firmware_builder/SKILL.md`

## 下一轮完成标准

- 最小 mock 工程能体现菜单、状态机、mock 数据、显示输出和串口日志。
- 运行结果只证明 mock 流程可跑，不证明真实测量完成。
- P3 状态最高只能按实际结果标为 E3 代码完成或 E4 运行验证；未接真实硬件前不得写成实物验证。
