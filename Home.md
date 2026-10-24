# LIMO 网站更新指南

本 Wiki 面向所有 LIMO 成员，说明如何提交网站更新请求，以及请求提交后的审核与发布流程。成员无需掌握 Git、Jekyll 或 al-folio。

> 网站内容不会因提交请求而自动发布。网站维护者会核实事实、统一格式，并决定接受、要求补充或拒绝。

## 快速入口

- [提交网站更新请求](https://github.com/limo-sjtu/limo-sjtu.github.io/issues/new/choose)
- [如何提交网站更新](Submit-a-Website-Update)
- [五类请求的资料格式](Request-Formats)
- [审核、状态与处理时限](Review-Process)
- [常见问题](FAQ)

## 可提交的更新

| 类型 | 适用内容 |
| --- | --- |
| Member profile | 新成员、身份变化、毕业、照片、个人主页、研究方向 |
| Publication | 新论文、卷期页码、DOI、预印本转正式发表、论文纠错 |
| News | 获奖、毕业、访问、项目、重要活动和精选论文动态 |
| Website correction | 错字、过期信息、失效链接、事实错误和显示异常 |
| Activity | 组织会议、邀请报告、编辑服务和审稿服务 |

## 基本流程

1. 在 **New issue** 页面选择正确的表单。
2. 提供明确事实、公开来源和必要授权。
3. 维护者审核并通过标签记录状态。
4. 请求被接受后，由维护者创建分支和 Pull Request。
5. 自动检查及人工复核通过后合并并部署。
6. 线上确认无误后，Issue 标记为 `status: deployed` 并关闭。

常规状态流转：

`needs review → revision requested → needs review → accepted → in progress → review → deployed`

## 重要规则

- 请先检查[当前网站](https://limo-sjtu.github.io)，避免提交重复或已经完成的更新。
- 请提交事实和来源，不要只写“请更新一下”。
- 涉及姓名、身份、日期、作者顺序和链接时，请在提交前核对。
- 个人信息、照片或个人经历必须取得本人许可后再提交。
- 首页论文展示由维护者统一策划；提名不代表自动入选。
- 普通成员不直接修改或发布网站，也不要直接向 `master` 推送。

## 隐私提醒

公开 Issue 中不得包含私人手机号、家庭地址、未公开录取信息、账号密码、内部评审材料，或没有公开许可的图片。确需处理敏感信息时，请先通过私下渠道联系网站维护者，再在 Issue 中仅记录可公开部分。

## 维护者文档

本 Wiki 只解释成员需要遵循的提交格式。仓库结构、内容标准、审核、测试、分支和发布规则以版本化的[维护指南](https://github.com/limo-sjtu/limo-sjtu.github.io/blob/master/WEBSITE_UPDATE_WORKFLOW.md)和[内容更新指南](https://github.com/limo-sjtu/limo-sjtu.github.io/blob/master/update.md)为准。

_Last reviewed: 2026-10-24_
