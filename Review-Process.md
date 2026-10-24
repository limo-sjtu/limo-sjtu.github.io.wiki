# 审核流程、状态与处理时限

网站更新请求不会自动发布。网站维护者负责最终决定，备用审核者在维护者缺席时处理请求，并复核高影响修改。GitHub Actions 只做格式和技术检查，不替代人工判断。

## 状态流转

常规流程：

`needs review → revision requested → needs review → accepted → in progress → review → deployed`

| 状态标签 | 含义 |
| --- | --- |
| `status: needs review` | 新请求，等待审核 |
| `status: revision requested` | 信息或证据不足，等待提交者补充 |
| `status: accepted` | 内容已被接受，等待实现 |
| `status: in progress` | 已有负责人、分支或正在修改 |
| `status: review` | Pull Request 已创建，等待最终复核 |
| `status: deployed` | 已上线并完成网页核实 |
| `status: rejected` | 决定不发布，维护者会说明原因 |

被拒绝的请求从 `needs review` 转为 `rejected` 后关闭。不得通过删除 Issue 隐藏决策历史。

## 类型标签

- `type: profile`
- `type: publication`
- `type: news`
- `type: activity`
- `type: correction`
- `type: maintenance`

## 优先级

| 优先级 | 适用情况 |
| --- | --- |
| `priority: urgent` | 隐私泄露、严重事实错误、主页不可用或错误招生信息 |
| `priority: normal` | 常规成员、论文、新闻和活动更新 |
| `priority: backlog` | 非必要设计优化或长期维护事项 |

## 可能的审核决定

- **接受**：事实、来源和授权齐全，可按请求实现。
- **接受并由维护者修订**：事实成立，但需要统一语言、格式或页面组织。
- **要求补充**：缺少证据、字段、授权或存在歧义；提交者在原 Issue 回复后重新审核。
- **拒绝**：信息无法核实、不适合公开、重复、超出网站范围，或与站点标准冲突；维护者说明原因。

## 需要更严格核实的内容

以下内容通常需要本人、PI、出版方或其他可靠公开来源确认：

- 成员身份、入组、毕业和校友学位；
- 招聘、经费和项目；
- 奖项与荣誉；
- 论文题目、作者顺序、venue、年份和 DOI；
- 删除个人页面、照片或重要历史内容。

## 建议处理时限

| 请求类型 | 首次回应目标 | 处理方式 |
| --- | --- | --- |
| 隐私、严重错误、网站不可用 | 1 个工作日内 | 尽快修复并复核 |
| 普通纠错、成员身份变化 | 3 个工作日内 | 目标 5 个工作日内完成 |
| 论文、新闻、活动 | 3 个工作日内 | 可按每周批次集中发布 |
| 页面重设计、主题升级 | 5 个工作日内评估 | 单独排期，不承诺立即上线 |

以上是工作目标，不是硬性承诺。资料不完整或需要外部确认时，处理时间会延长。

## 接受后的发布流程

1. 维护者从最新 `master` 创建工作分支。
2. 按仓库内容标准修改，并关联原 Issue。
3. 创建 Pull Request，运行自动检查并进行人工复核。
4. 检查通过后合并，由 GitHub Pages 部署。
5. 在线核实相关页面、链接和响应式显示。
6. 将 Issue 标记为 `status: deployed` 并关闭。

任何 Issue 表单或 Action 都不会绕过维护者直接发布内容。

[返回提交说明](Submit-a-Website-Update) · [查看请求资料格式](Request-Formats)

_Last reviewed: 2026-10-24_