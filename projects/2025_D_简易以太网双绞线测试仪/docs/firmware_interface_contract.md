# Firmware Interface Contract

状态：P3 V0 软件 Mock 文档级接口契约。当前只定义模块边界、数据字段、抽象接口和错误码；不写具体代码，不绑定真实硬件。

当前证据等级：E2 文档完成。

## 1. 固件模块边界

| 模块 | 职责 | V0 Mock 要求 | 后续替换点 |
| --- | --- | --- | --- |
| main | 系统入口、初始化、主循环调度 | 只调度状态机和 mock 模块 | 后续接入真实 board init |
| board_config | 板级配置占位 | V0 只保存版本、mock 标志、显示/日志开关 | V1 后加入 MCU、GPIO、ADC、Timer 配置 |
| key_menu | 按键事件和模式菜单 | 产生模式切换、启动、确认事件 | 后续替换真实按键扫描 |
| display | 显示当前模式、状态、结果、错误码 | 显示 mock 字段并标注 V0 MOCK | 后续保持接口，替换显示驱动细节 |
| uart_log | 输出状态机和测量结果日志 | 输出固定字段日志 | 后续增加真实原始值 |
| state_machine | 管理 BOOT、IDLE、MODE_SELECT、RUNNING、RESULT、ERROR、TIMEOUT | 所有流程由状态机统一推进 | 后续接入真实测量完成事件 |
| mock_measurement | 提供 V0 mock 场景和结果 | 唯一测量数据来源 | V1/V2/V3 后逐步被真实 driver 替换 |
| measurement_interface | 测量抽象接口 | 对上层隐藏 mock 或真实 driver | 后续切换为真实 `measurement` |
| error_handler | 错误码、错误状态、超时处理 | 区分超时、开路、短路、接触异常、mock-only | 后续扩展硬件错误和标定错误 |

边界原则：

- `state_machine` 不直接读取具体硬件引脚。
- `display` 和 `uart_log` 只消费结果结构，不重新计算测量值。
- `mock_measurement` 只能返回 mock 数据，不声明实测。
- `measurement_interface` 是未来从 mock 切换到真实测量的唯一入口。

## 2. MeasurementResult 数据结构草案

只定义字段和含义，不写具体代码。

| 字段 | 含义 | V0 来源 |
| --- | --- | --- |
| mode | 当前模式：双端、单端或系统 | 状态机 |
| state | 当前状态机状态 | 状态机 |
| scenario_id | mock 场景编号 | `mock_measurement` |
| connection_result | 线序结果：直连、交叉、错线、未知、N/A | mock |
| cable_type | 线缆类型：UTP、SFTP、未知、N/A | mock |
| dc_resistance_ohm | 直流电阻值，单位 ohm | mock，双端模式 |
| length_m | 线缆长度，单位 m | mock，单端模式 |
| short_status | 短路状态：无短路、存在短路、未知、N/A | mock |
| short_location_m | 短路位置，单位 m | V0 不使用，默认 N/A |
| hf30_attenuation_db | 30MHz 衰减，单位 dB | V0 不使用，默认 N/A |
| raw_value | 原始值文本或原始值占位 | mock |
| computed_value | 换算值文本或结果摘要 | mock |
| elapsed_ms | 本次检测耗时 | mock 或状态机计时 |
| error_code | 错误码 | `error_handler` |
| is_mock | 是否为 mock 数据 | V0 必须为 true |
| evidence_level | 证据等级 | V0 固定为 E2/E3，不得写 E4 |

约定：

- V0 所有测量值必须带 `is_mock=true`。
- V0 不输出真实 `hf30_attenuation_db`。
- 不适用字段使用 `N/A`，不要使用看似真实的默认数值。

## 3. MockScenario 数据结构草案

只定义字段和含义，不写具体代码。

| 字段 | 含义 |
| --- | --- |
| scenario_id | 场景唯一编号 |
| name | 场景名称 |
| mode | 支持的模式：双端、单端或通用 |
| target_state | 场景期望进入的结果状态：RESULT、ERROR、TIMEOUT |
| channel_mask | 涉及通道，如 `CH-SEQ`、`CH-SHIELD`、`CH-R-DC` |
| mock_elapsed_ms | 模拟耗时 |
| raw_value | 模拟原始值 |
| result | 预期结果：PASS、FAIL、UNKNOWN、TIMEOUT |
| error_code | 场景错误码 |
| measurement_result | 对应的 MeasurementResult 字段集合 |
| display_hint | 显示层需要强调的信息 |
| log_hint | 串口日志需要保留的补充信息 |

V0 至少应内置这些场景：

- `DUAL_UTP_STRAIGHT_OK`
- `DUAL_SFTP_CROSS_OK`
- `DUAL_WIRE_ORDER_FAULT`
- `SINGLE_LENGTH_OK`
- `SINGLE_SHORT_FOUND`
- `MOCK_TIMEOUT`
- `CONTACT_UNKNOWN`

## 4. 测量接口约定

当前只定义抽象接口用途、输入、输出和错误码，不写具体代码。

### measurement_run_dual_mock

| 项目 | 约定 |
| --- | --- |
| 用途 | 执行双端检测 mock，返回线序、类型、直流电阻等结果 |
| 输入 | `scenario_id`、启动时间、当前模式 |
| 输出 | `MeasurementResult` |
| 可能错误码 | `OK`、`ERR_TIMEOUT`、`ERR_OPEN`、`ERR_SHORT`、`ERR_UNKNOWN_TYPE`、`ERR_CONTACT`、`ERR_MOCK_ONLY` |
| 备注 | 不读取真实 RJ45、GPIO、ADC 或继电器状态 |

### measurement_run_single_mock

| 项目 | 约定 |
| --- | --- |
| 用途 | 执行单端检测 mock，返回长度、短路状态和错误状态 |
| 输入 | `scenario_id`、启动时间、当前模式 |
| 输出 | `MeasurementResult` |
| 可能错误码 | `OK`、`ERR_TIMEOUT`、`ERR_SHORT`、`ERR_CONTACT`、`ERR_UNSUPPORTED`、`ERR_MOCK_ONLY` |
| 备注 | 不执行真实长度估算和短路定位 |

### measurement_get_scenario

| 项目 | 约定 |
| --- | --- |
| 用途 | 根据场景编号获取 mock 场景 |
| 输入 | `scenario_id` |
| 输出 | `MockScenario` |
| 可能错误码 | `OK`、`ERR_UNSUPPORTED` |
| 备注 | 场景不存在时不得返回正常测量结果 |

### display_show_result

| 项目 | 约定 |
| --- | --- |
| 用途 | 将 `MeasurementResult` 显示到屏幕 |
| 输入 | `MeasurementResult` |
| 输出 | 显示刷新结果或错误码 |
| 可能错误码 | `OK`、`ERR_UNSUPPORTED` |
| 备注 | V0 必须显示 `V0 MOCK` 或等价标记 |

### uart_log_result

| 项目 | 约定 |
| --- | --- |
| 用途 | 输出状态机和测量结果日志 |
| 输入 | `MeasurementResult`、当前时间戳 |
| 输出 | 一行固定字段串口日志 |
| 可能错误码 | `OK`、`ERR_UNSUPPORTED` |
| 备注 | 日志字段必须覆盖 `timestamp_ms`、`mode`、`state`、`scenario_id`、`channel`、`raw_value`、`computed_value`、`result`、`error_code`、`elapsed_ms` |

### state_machine_tick

| 项目 | 约定 |
| --- | --- |
| 用途 | 推进状态机，处理按键事件、mock 测量完成、错误和超时 |
| 输入 | 当前状态、按键事件、系统时间、当前场景 |
| 输出 | 新状态、可选 `MeasurementResult`、可选显示/日志事件 |
| 可能错误码 | `OK`、`ERR_TIMEOUT`、`ERR_UNSUPPORTED` |
| 备注 | 所有阻塞等待都必须通过超时退出，不允许无限等待 |

## 5. 错误码约定

| 错误码 | 含义 | V0 使用场景 |
| --- | --- | --- |
| OK | 正常完成 | 所有正常 mock 场景 |
| ERR_TIMEOUT | 检测超过 5s | `MOCK_TIMEOUT` |
| ERR_OPEN | 开路或线序响应缺失 | 双端线序异常样本 |
| ERR_SHORT | 检测到短路 | 单端短路存在样本或双端多线响应 |
| ERR_UNKNOWN_TYPE | 无法可靠判断线缆类型 | 屏蔽检测不稳定 |
| ERR_CONTACT | 接触异常或插拔不稳定 | `CONTACT_UNKNOWN` |
| ERR_UNSUPPORTED | 当前模式或场景不支持 | 场景编号非法、V0 不支持的功能 |
| ERR_MOCK_ONLY | 请求真实测量但当前只允许 mock | V0 防越界保护 |

错误处理原则：

- `ERR_TIMEOUT` 必须进入 `TIMEOUT` 状态。
- `ERR_CONTACT` 和 `ERR_UNKNOWN_TYPE` 不应被强行归类为 UTP、SFTP 或正常结果。
- `ERR_MOCK_ONLY` 用于防止 V0 误接真实硬件接口。

## 6. 真实硬件接口预留

V0 只用 `mock_measurement`，未来 V1/V2/V3 再替换为真实 measurement driver。

明确边界：

- V0 不绑定具体 MCU 引脚。
- V0 不绑定具体 ADC 通道。
- V0 不绑定真实 RJ45 切换硬件。
- V0 不绑定具体继电器或模拟开关。
- V0 不实现 30MHz 交流衰减。
- V0 不生成真实标定参数。

未来替换顺序建议：

| 阶段 | 替换内容 | 保持不变的接口 |
| --- | --- | --- |
| V1 线序检测 | `measurement_run_dual_mock` 内部替换为 GPIO pin-to-pin 扫描 | `MeasurementResult`、display、uart_log |
| V2 类型识别 | 增加真实屏蔽外壳检测 | `cable_type` 字段 |
| V3 直流电阻 | 增加 ADC 原始值、电阻换算、路径电阻扣除 | `dc_resistance_ohm`、`raw_value` |
| V4 长度估算 | 增加真实 RC/计时测量 | `length_m`、`raw_value` |
| V5 短路定位 | 增加短路检测和位置估算 | `short_status`、`short_location_m` |

## 7. V0 接口验收

- 模块边界清楚，后续不会把所有逻辑堆进 `main`。
- `state_machine`、`display`、`uart_log` 不依赖真实硬件。
- mock 场景能覆盖双端、单端、异常和超时。
- 错误码能支持 `ERROR` 和 `TIMEOUT` 状态。
- 所有结果结构都能标记 mock，不把未实测内容写成已验证。
