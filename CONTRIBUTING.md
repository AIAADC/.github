# AIAADC 贡献指南

感谢你愿意把认真整理的资料留给下一届同学！提交前请花 2 分钟核对以下规范，可大幅降低维护成本、避免仓库臃肿或断链。

## 1. 我应该提交到哪个仓库？

| 内容类型 | 目标仓库 |
| --- | --- |
| 某门课程的课件、真题、答案解析、章节习题 | 对应的**独立课程仓** |
| 通识课（思修、马原、习概、英语）或暂无独立仓的课程 | 对应**年级总仓**（`Resources-for-freshman/sophomore/junior-in-AIA`） |
| 个人完整课堂笔记、复习汇编、实验报告 | [`Note-Sharing`](https://github.com/AIAADC/Note-Sharing)（目录：`班级-姓名/课程名/`） |
| 期中/期末学业分享会 PPT 与讲稿 | `Midterm-Presentation` / `Final-Exam-Presentation` |
| 个人小工具、网页、AI/硬件/仿真项目 | [`student-projects`](https://github.com/AIAADC/student-projects)（目录：`projects/项目名-GitHub用户名/`） |

> **单源真相原则**：独立课程仓已收录的文件，请勿重复复制进年级总仓；在总仓 README 中放链接即可。

## 2. 文件体积与格式规范

- **可读文档优先直接解压入库**：请勿直接上传 `.zip` / `.rar` / `.7z` 资料合集包，方便大家在线预览与检索。
- **大文件与软件安装包走 GitHub Releases**：单文件 `>= 25 MiB` 的扫描合集、`setup.exe` 安装包、运行库补丁等请提交 Issue 请维护者上传到对应仓库 Releases，并在 `DOWNLOADS.md` / `README.md` 留下下载链接。
- **统一命名**：避免 `xxx (1).pdf`、`a3k9F-文件名.pdf`、`文件 .pdf`（尾随空格）等下载残留；Markdown 链接含括号或中文空格时请做 URL 编码（如 `%28`、`%29`、`%20`）。
- **Markdown 规范**：使用 UTF-8 编码与 LF 换行；图片一律使用**相对路径**放在同级 `assets/` 或 `Attachments/` 目录，**禁止**引用本机绝对路径（如 `C:\Users\...`）。

## 3. 安全、隐私与版权底线（必查）

- [ ] **不含**个人敏感信息（手机号、身份证号、学号表、密码、API Key、Token、本机用户名路径）。
- [ ] **不含**商业付费课程盗版材料（如标有禁止转载/商业培训机构的讲义）或明确标注「勿传播 / 请勿上传公共平台」的文档。
- [ ] 已保留原作者、授课教师与资料分享学长学姐的署名来源。

## 4. 两种提交方式

1. **网页上传（新手推荐）**：进入目标仓库 → Fork → `Add file → Upload files` → 提交 PR 并简要说明来源、年份与版本。
2. **Git 命令行**：克隆你的 Fork → 新建分支（如 `feat/add-2026-exam`）→ 提交清晰 commit message（避免默认模板文本）→ 发起 PR。
