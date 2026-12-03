# Title Editorial Skill · 标题拟定与编辑审校

面向学位论文、学术期刊论文、研究报告与技术写作。根据稿件内容和作者确定的核心概念拟题、校核标题，默认在对话中列明有依据的改法。技能入口为 [SKILL.md](SKILL.md)，其中的场景规则按需加载。[Agent Skills 规范](https://agentskills.io/specification) · [官方编写指南](https://agentskills.io/skill-creation/best-practices)

## 安装与调用

- **Codex**　解压后，把完整的 `title-editorial` 文件夹放入个人的 `.agents/skills/` 目录。Windows 的入口路径为 `%USERPROFILE%\.agents\skills\title-editorial\SKILL.md`。也可将技能放入项目目录下的 `.agents/skills/`，在该项目中使用。通过技能选择器选中 `title-editorial`，或在支持 `$` 调用的 Codex 输入框使用 `$title-editorial`。[OpenAI 技能文档](https://learn.chatgpt.com/docs/build-skills)
- **ChatGPT**　如果工作区开放了技能上传，在「插件 → 技能 → 添加 → 从电脑上传」按界面导入。提供 ZIP 选项时，选择 `title-editorial.zip`。安装后在输入框用 `@` 选择技能。[ChatGPT 技能帮助](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [OpenAI 调用说明](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills)

> $title-editorial 审校这篇硕士论文的题名和各级标题。核心对象是桥面裂缝，沿用「识别召回率」这一术语。学校模板随附。请先在对话中给建议。

> $title-editorial 根据这份摘要为学术期刊稿件拟一个首选题名，说明它如何覆盖本文的研究对象和证据范围。

## 目录与加载顺序

| 文件 | 用途 |
| --- | --- |
| [SKILL.md](SKILL.md) | 唯一技能入口，负责场景识别、流程、输出和文件规则 |
| `README.md` | 安装、调用和维护说明 |
| [references/TITLE_GUIDELINES.md](references/TITLE_GUIDELINES.md) | 每次启用必读的通用原则 |
| [references/ACADEMIC_PAPERS.md](references/ACADEMIC_PAPERS.md) | 学术期刊论文 |
| [references/DEGREE_THESIS.md](references/DEGREE_THESIS.md) | 硕士和博士学位论文 |
| [references/RESEARCH_REPORTS.md](references/RESEARCH_REPORTS.md) | 研究报告和专题报告 |
| [references/TECHNICAL_BLOGS.md](references/TECHNICAL_BLOGS.md) | 技术博客、文章和文档 |
| [references/EXAMPLES.md](references/EXAMPLES.md) | 按场景或问题按需查找的构造案例 |

入口先识别写作场景。通用原则始终适用，每份文档只追加读取匹配的场景规范。其他文体按通用原则审校。回写时由作者确认具体改法并明确要求，修改结果另存为副本。

## 扩展

新增场景时，在 `references/` 写入该场景独有的判断规则，在 [SKILL.md](SKILL.md) 增加匹配条件及相对路径。共用判断规则集中维护在通用原则中。新增案例时，沿用案例库的字段与来源标注。
