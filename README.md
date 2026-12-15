# Agent 学习笔记

从零手搓私有化 Agent 的实录。本地 Ollama + LangChain，不调云端 API。

在线站点：**https://ryzhang-dev.github.io/agent-notes/**

> 站点由 GitHub Actions 自动构建，每次提交后几分钟内更新。

## 仓库结构

```
docs/           每篇学习笔记的 markdown 原文
  index.md      站点首页（进度表）
  notes/        按天归档的笔记
mkdocs.yml      站点配置（MkDocs Material）
.github/        提交后自动构建并发布 Pages
```

## 新增一篇笔记的流程

1. 把 md 放进 `docs/notes/`，文件名带天数和主题。
2. 在 `docs/index.md` 的进度表里补一行。
3. 在 `mkdocs.yml` 的 `nav` 里加一条。
4. 提交后 Actions 自动重新构建，几分钟后站点更新。

仓库里只放笔记，代码和数据不往这里提交。
