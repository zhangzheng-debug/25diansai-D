# Debug Prompt Template

当前项目：

当前阶段：

本次任务类型：调试纠错

现象：

已知输入：

实际输出：

期望输出：

本次只做：

必须产出：

禁止做：

1. 不要直接重写大模块。
2. 不要同时修改多个无关部分。
3. 不要把偶然成功当成修复完成。

执行要求：

1. 读取 AGENTS.md、docs/project_status.md、docs/failure_log.md。
2. 使用 debug_diagnoser Skill。
3. 先复述现象。
4. 判断错误类型。
5. 给出最可能原因排序。
6. 每个原因给验证方法。
7. 优先最小修改。
8. 修复后要求复测。
9. 更新 failure_log.md。

完成标准：

完成后更新：
