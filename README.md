# Team Workflow Skill

面向多人项目的 AI 协作 Skill。用同一份周任务表记录分工、逐人成果和验收结果。更换会话或工具后，AI 能从项目记录查清依据、进度和下一步。

An agent skill for weekly team tracking, evidence-based handoffs, and owner-led acceptance across AI sessions.

## 试用

1. 把 [team-workflow](team-workflow/SKILL.md) 目录放到团队可共享的位置。工具支持 Skill 时，按工具的加载方式安装整个目录。也可以在项目规则中指向 `SKILL.md`，或在新会话中明确要求读取它。
2. 复制[项目配置模板](team-workflow/assets/project-config.md)到项目的协作入口，填写实际正式资料、成员进度、验收标准和验证记录的入口。已有记录可直接沿用。
3. 确认本周计划后，复制[周任务表模板](team-workflow/assets/weekly-tracker.md)，为每项交付填写发起人、执行人和验收标准。周中发现的新任务补在同一份表里。
4. 开工时给 AI 本次任务或编号。例如「读取团队 Skill 和项目配置，查 W07-003 的正式依据、周任务和相关成员进度，完成我负责的部分。更新实际成果与验证结果。」

有文稿复核或联测任务时，用[审查与验证模板](team-workflow/assets/review-and-verification.md)记录实际证据，并在周表链接原记录。

## 看一个完整例子

[报表导出示例](examples/report-export.md)演示多人任务如何记录进展、跨周引用原成果，以及何时通知发起人验收。示例的任务、人员、时间和结果均为虚构。

本 Skill 以 Markdown 约定描述流程。团队可用仓库、共享文档或任务平台记录相同字段。自动加载、提交和消息发送取决于工具支持与项目授权。
