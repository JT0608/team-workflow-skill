# Team Workflow Skill

面向软件团队的协作 Skill。从开工查资料、任务分工、写文档和写代码，到测试、审查、归档与发布，团队可以沿用同一套约定。更换 AI 会话或工具后，从正式资料和项目记录继续。

A team skill covering project coordination, technical writing, coding standards, verification, and responsible AI-assisted delivery.

## 包含哪些准则

| 工作 | 从这里读 |
| --- | --- |
| 开工、团队进度和跨组对接 | [项目协作](team-workflow/references/collaboration.md) · [周任务与验收](team-workflow/references/weekly-workflow.md) |
| 写需求、报告、审查意见和群通知 | [团队写作准则](team-workflow/references/writing-and-handoffs.md) |
| 管理版本、审稿、周文档和正式归档 | [文档交付与审查](team-workflow/references/documents.md) |
| 在现有工程中开发、联测和复验 | [代码规范](team-workflow/references/code-standards.md) · [审查与验证](team-workflow/references/review-and-verification.md) |
| 提交、PR、缺陷与 AI 使用 | [Git 与 AI 参与](team-workflow/references/git-and-ai.md) · [数据与许可](team-workflow/references/data-and-licensing.md) |

## 试用

1. 把 [team-workflow](team-workflow/SKILL.md) 目录放到团队可共享的位置。工具支持 Skill 时，按工具的加载方式安装整个目录。也可以在项目规则中指向 `SKILL.md`，或在新会话中明确要求读取它。
2. 复制[项目配置模板](team-workflow/assets/project-config.md)到项目的协作入口，填写实际正式资料、成员进度、工程规范和验证记录的入口。个人工作位置按[成员配置模板](team-workflow/assets/member-profile.md)记录。已有记录可以直接引用。
3. 确认本周计划后，复制[周任务表模板](team-workflow/assets/weekly-tracker.md)，为每项交付填写发起人、执行人和验收标准。周中发现的新任务补在同一份表里。
4. 开工时给 AI 本次任务或编号。例如「读取团队 Skill 和项目配置，查 W07-003 的正式依据、周任务和相关成员进度，完成我负责的部分。更新实际成果与验证结果。」

主文件按任务指向相应模板。团队只需在实际采用的位置保存记录，并在周表引用证据。

## 看一个完整例子

[报表导出示例](examples/report-export.md)演示接口变更如何对接、文稿如何复核、代码和测试证据怎样随任务跨周接续，以及何时通知发起人验收。示例的任务、人员、时间和结果均为虚构。

本 Skill 以 Markdown 约定描述流程。团队可用仓库、共享文档或任务平台记录相同字段。自动加载、提交和消息发送取决于工具支持与项目授权。
