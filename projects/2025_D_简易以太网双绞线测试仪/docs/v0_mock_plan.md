# V0 Mock Plan

状态：P3 V0 软件 Mock 文档级接口收口。当前只定义流程、状态机、显示字段、日志字段和 mock 场景；不代表已有固件代码或真实硬件验证。

当前证据等级：E2 文档完成。

## 1. V0 Mock 目标

V0 Mock 的目标是在不接真实硬件的前提下，先验证用户交互、状态机、显示内容、串口日志、mock 数据和 5s 超时框架是否清楚。

本阶段只做：

- 不接真实硬件。
- 只验证菜单、状态机、双端/单端界面、串口日志、mock 数据、5s 超时框架。
- 不做真实测量。
- 不做 30MHz 衰减。
- 不做真实 ADC、定时器、继电器、模拟开关或 RJ45 扫描驱动。

V0 Mock 必须把所有真实测量字段明确标为 `mock`，避免把模拟结果误写成实测结果。

## 2. 范围边界

| 项目 | V0 是否包含 | 说明 |
| --- | --- | --- |
| 开机界面 | 是 | 显示项目名、版本、当前为 mock |
| 模式选择 | 是 | 双端检测、单端检测 |
| 双端检测流程 | 是 | 使用 mock 场景输出线序、类型、电阻 |
| 单端检测流程 | 是 | 使用 mock 场景输出长度、短路状态 |
| 串口日志 | 是 | 每个关键状态和结果都输出日志 |
| 5s 超时 | 是 | 用 mock 场景触发超时 |
| 真实 GPIO 扫描 | 否 | V1 才接入 |
| 真实 ADC/定时器测量 | 否 | V3/V4 后再接入 |
| 真实 RJ45 切换硬件 | 否 | V0 不绑定具体引脚 |
| 30MHz 交流衰减 | 否 | 只保留冲分占位，不进入 V0 流程 |

## 3. 用户交互流程

```text
开机界面
  -> IDLE
  -> 模式选择
       -> 双端检测
            -> DUAL_READY
            -> 一键启动
            -> DUAL_RUNNING
            -> DUAL_RESULT / ERROR / TIMEOUT
       -> 单端检测
            -> SINGLE_READY
            -> 一键启动
            -> SINGLE_RUNNING
            -> SINGLE_RESULT / ERROR / TIMEOUT
```

### 开机界面

- 显示项目名：2025D Cable Tester。
- 显示当前版本：V0 Mock。
- 显示提示：请选择双端检测或单端检测。
- 串口输出 `BOOT` 日志。

### 模式选择

- 按键切换 `DUAL` 和 `SINGLE`。
- 当前模式必须在显示屏和串口日志中一致。
- 选定模式后进入对应 `READY` 状态。

### 双端检测

- `DUAL_READY` 显示“请双端接入线缆并启动”。
- `DUAL_RUNNING` 显示检测中和耗时。
- `DUAL_RESULT` 显示线序、线缆类型、直流电阻 mock 值、错误码和耗时。
- 异常时进入 `ERROR` 或 `TIMEOUT`。

### 单端检测

- `SINGLE_READY` 显示“请单端接入线缆并启动”。
- `SINGLE_RUNNING` 显示检测中和耗时。
- `SINGLE_RESULT` 显示长度 mock 值、短路状态、错误码和耗时。
- 异常时进入 `ERROR` 或 `TIMEOUT`。

### 结果显示

- 结果页必须能停留，方便人工记录。
- 再次按启动键可回到当前模式 `READY` 或重新执行同一场景。
- 模式键可返回 `MODE_SELECT`。

### 错误状态

- 显示错误码和简短原因。
- 串口日志输出错误发生时的模式、状态、场景和耗时。
- V0 不尝试自动修复硬件错误，只验证错误路径是否可见。

### 超时状态

- 任一 `RUNNING` 状态超过 5s 应进入 `TIMEOUT`。
- 超时样本必须在 mock 场景中可触发。
- 超时不是测量失败的唯一原因，必须和接触异常、未知类型等错误区分。

## 4. V0 状态机

| 状态 | 作用 | 入口动作 | 主要事件 | 下一状态 |
| --- | --- | --- | --- | --- |
| BOOT | 系统启动 | 初始化 mock 数据、显示和日志 | 初始化完成 | IDLE |
| IDLE | 空闲等待 | 显示当前为 V0 Mock | 模式键 | MODE_SELECT |
| MODE_SELECT | 模式选择 | 显示双端/单端选项 | 选择双端 | DUAL_READY |
| MODE_SELECT | 模式选择 | 显示双端/单端选项 | 选择单端 | SINGLE_READY |
| DUAL_READY | 双端待启动 | 显示接线提示 | 启动键 | DUAL_RUNNING |
| DUAL_RUNNING | 双端 mock 检测 | 记录开始时间、读取双端场景 | 场景完成 | DUAL_RESULT |
| DUAL_RUNNING | 双端 mock 检测 | 记录开始时间、读取双端场景 | 超过 5s | TIMEOUT |
| DUAL_RUNNING | 双端 mock 检测 | 记录开始时间、读取双端场景 | 场景错误 | ERROR |
| DUAL_RESULT | 双端结果 | 显示线序、类型、电阻、耗时 | 启动键 | DUAL_READY |
| SINGLE_READY | 单端待启动 | 显示接线提示 | 启动键 | SINGLE_RUNNING |
| SINGLE_RUNNING | 单端 mock 检测 | 记录开始时间、读取单端场景 | 场景完成 | SINGLE_RESULT |
| SINGLE_RUNNING | 单端 mock 检测 | 记录开始时间、读取单端场景 | 超过 5s | TIMEOUT |
| SINGLE_RUNNING | 单端 mock 检测 | 记录开始时间、读取单端场景 | 场景错误 | ERROR |
| SINGLE_RESULT | 单端结果 | 显示长度、短路状态、耗时 | 启动键 | SINGLE_READY |
| ERROR | 错误状态 | 显示错误码、输出日志 | 确认键 | MODE_SELECT |
| TIMEOUT | 超时状态 | 显示超时、输出日志 | 确认键 | MODE_SELECT |

## 5. Mock 数据场景

| scenario_id | 模式 | 场景 | 线序结果 | 线缆类型 | 直流电阻 mock 值 | 长度 mock 值 | 短路状态 | 错误码 | 耗时 mock |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DUAL_UTP_STRAIGHT_OK | 双端 | 双端直连 UTP 正常样本 | 直连 | UTP | 4.8 ohm | N/A | 无短路 | OK | 1200 ms |
| DUAL_SFTP_CROSS_OK | 双端 | 双端交叉 SFTP 正常样本 | 交叉 | SFTP | 5.6 ohm | N/A | 无短路 | OK | 1400 ms |
| DUAL_WIRE_ORDER_FAULT | 双端 | 双端线序异常样本 | 错线/异常 | 未知 | N/A | N/A | 疑似短路或错线 | ERR_OPEN | 1600 ms |
| SINGLE_LENGTH_OK | 单端 | 单端长度正常样本 | N/A | 未知 | N/A | 23.5 m | 无短路 | OK | 1100 ms |
| SINGLE_SHORT_FOUND | 单端 | 单端短路存在样本 | N/A | 未知 | N/A | 18.0 m | Pair A 与 Pair B 短路 | ERR_SHORT | 1300 ms |
| MOCK_TIMEOUT | 双端/单端 | 超时样本 | N/A | N/A | N/A | N/A | 未完成 | ERR_TIMEOUT | 5200 ms |
| CONTACT_UNKNOWN | 双端/单端 | 未知/接触异常样本 | 不稳定 | 未知 | N/A | N/A | 未知 | ERR_CONTACT | 900 ms |

说明：

- `N/A` 表示 V0 当前模式不输出该项，不代表真实硬件测不到。
- 直流电阻、长度、线缆类型和短路状态均为 mock 字段。
- `MOCK_TIMEOUT` 必须能触发 `TIMEOUT` 状态，用于验证 5s 超时框架。
- `CONTACT_UNKNOWN` 用于验证接触异常不要被硬判成 UTP、SFTP 或正常线缆。

## 6. 显示字段

| 字段 | 示例 | 说明 |
| --- | --- | --- |
| 当前模式 | DUAL / SINGLE | 双端检测或单端检测 |
| 检测状态 | READY / RUNNING / RESULT / ERROR / TIMEOUT | 与状态机一致 |
| 线序结果 | 直连 / 交叉 / 错线 / 未知 | 双端模式显示 |
| 线缆类型 | UTP / SFTP / 未知 | 双端模式显示，V0 为 mock |
| 直流电阻 mock 值 | 4.8 ohm mock | 双端模式显示，必须标注 mock |
| 长度 mock 值 | 23.5 m mock | 单端模式显示，必须标注 mock |
| 短路状态 | 无短路 / 存在短路 / 未知 | 单端模式显示 |
| 错误码 | OK / ERR_TIMEOUT / ERR_CONTACT | 所有结果页显示 |
| 耗时 | 1200 ms | 从启动到结果或错误的耗时 |

显示原则：

- 屏幕空间不足时，优先显示模式、状态、核心结果、错误码。
- 所有 mock 数值要带 `mock` 或在页面标题显示 `V0 MOCK`。
- 显示结果不得暗示真实测量已完成。

## 7. 串口日志字段

每个关键状态和结果日志至少包含：

| 字段 | 含义 |
| --- | --- |
| timestamp_ms | 系统启动后的毫秒时间戳 |
| mode | `DUAL`、`SINGLE` 或 `SYSTEM` |
| state | 当前状态机状态 |
| scenario_id | 当前 mock 场景编号 |
| channel | `CH-SEQ`、`CH-SHIELD`、`CH-R-DC`、`CH-LEN-RC`、`CH-SHORT` 或 `SYSTEM` |
| raw_value | mock 原始值，可为映射表、计时值或占位 |
| computed_value | mock 换算值，如电阻、长度、类型 |
| result | `PASS`、`FAIL`、`UNKNOWN`、`TIMEOUT` |
| error_code | 错误码 |
| elapsed_ms | 本次检测耗时 |

建议日志格式：

```text
timestamp_ms=1234,mode=DUAL,state=DUAL_RESULT,scenario_id=DUAL_UTP_STRAIGHT_OK,channel=CH-SEQ,raw_value=1-1;2-2;3-3;4-4;5-5;6-6;7-7;8-8,computed_value=straight,result=PASS,error_code=OK,elapsed_ms=1200
```

## 8. V0 验收标准

V0 Mock 文档和后续最小固件实现应满足：

1. 不接真实硬件也能跑完整流程。
2. 每个 mock 场景都能显示结果。
3. 每个关键状态都有串口日志。
4. 5s 超时逻辑有 mock 验证。
5. 所有真实测量字段明确标注为 mock。
6. 双端流程至少覆盖直连 UTP、交叉 SFTP、线序异常、接触异常和超时。
7. 单端流程至少覆盖长度正常、短路存在、接触异常和超时。
8. V0 不包含 30MHz 衰减测量实现。

## 9. 下一步

用户确认允许写代码后，下一轮才可使用 `firmware_builder` 创建最小 V0 mock 固件工程。实现时必须对照本文件和 `firmware_interface_contract.md`，不得接入真实硬件驱动。
