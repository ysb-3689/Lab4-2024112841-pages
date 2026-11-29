# 课程实践记录

## GitHub Actions 持续集成

在 `Lab4-2024112841` 仓库中建立 Maven 项目，使用 JUnit 4.13.1 编写单元测试，并通过 GitHub Actions 在每次推送后自动执行测试。

实践过程中先提交了一个预期值错误的测试，观察工作流失败及错误日志；随后修正测试并再次推送，工作流执行成功。

## GitHub Pages 持续部署

本仓库使用 MkDocs Material 维护静态文档。修改 `docs/` 或 `mkdocs.yml` 并推送到 `main` 分支后，GitHub Actions 会自动完成以下操作：

1. 安装 Python 和 MkDocs Material；
2. 构建静态网站；
3. 将生成的 `site/` 内容部署到 `gh-pages` 分支；
4. 由 GitHub Pages 对外发布网站。

[返回首页](index.md)

