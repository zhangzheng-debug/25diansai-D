# Memory Index

本目录保存可复用经验，不保存随手聊天结论。

## 目录

- `cases/`：单个题目的复盘、坑点和特定实现经验。
- `patterns/`：可迁移到一类题的工程模式、检查表和降级方案。
- `skill_update_proposals/`：可能需要修改 Skill 的建议，修改前必须由用户确认。
- `../prompts/`：保存可复用提示词草稿；正式经验仍应沉淀到 `patterns/` 或项目 `lessons_learned.md`。

## 写入规则

- 已实测的数据写清设备、接线、版本和日期。
- 推测必须标为“推测”。
- 失败经验必须能指导下一次排查。
- 不把临时灵感直接写进 Skill。

## 当前主线

- 仪器测量
- 线缆测试
- LCR/阻抗
- 信号采集
- MSPM0/STM32 嵌入式模板
- 标定与测试报告

## Prompt Generator

`skills/prompt_generator/SKILL.md` 可把模糊需求转成阶段执行、调试纠错、审查验收、复盘学习四类提示词。

使用原则：

- 先读项目 `docs/project_status.md`。
- 不重复已完成阶段。
- 不生成没有产出文件的泛提示词。
- 如果信息不足，生成“建议确认版提示词”。
