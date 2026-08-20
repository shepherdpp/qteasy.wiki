> 教程与 API 以 [Read the Docs](https://qteasy.readthedocs.io/zh-cn/latest/) 为准。本 Wiki 是导航门户与社区配方，不是第二套手册。

完整流程见 [CONTRIBUTING](https://qteasy.readthedocs.io/zh-cn/latest/CONTRIBUTING.html)。本页只告诉您「该点哪里」。

## 报问题 / 提需求

- **Bug**：用 [bug 报告模板](https://github.com/shepherdpp/qteasy/issues/new?assignees=&labels=&projects=&template=bug-report---bug报告.md&title=) 开 Issue。请写清期望结果、实际结果、环境与复现步骤。
- **正式功能需求**：用 [功能需求模板](https://github.com/shepherdpp/qteasy/issues/new?assignees=&labels=&projects=&template=feature-request--功能需求.md&title=) 开 Issue。
- **先聊清楚**：去 [Discussions](https://github.com/shepherdpp/qteasy/discussions)。Wiki 的 [想法索引](Ideas-Index) 只做看板，请不要在 Wiki 页底下对线。

## 分享配方

在 [Discussions](https://github.com/shepherdpp/qteasy/discussions) 发帖，**标题请加上 `[Recipe]`**，并写清：场景、前置、可复制代码、适用版本。维护者润色后会收入 [Cookbook](Cookbook-Home)。

仓库尚未单独建立 Recipes 分类时，请仍发到讨论区首页，用标题前缀区分即可。

## 改代码或官方文档

请走 GitHub 标准的 Fork → 本地修改 → Pull Request。教程长文、`examples/` 脚本、API 文档都在主仓，经 PR 审查后进入 Read the Docs。

## 请不要

- 在 Wiki 上直接改门户页来「提需求」或讨论功能
- 在 Issue / Discussion / 配方里粘贴 Tushare Token、数据库密码或其他 secrets
- 把 Wiki 当成第二套教程手册来提交长文（长文请 PR 到 `docs/source/`）
