# 编辑主页和发布新文章

- 修改自我介绍和 NEWS，编辑 `_pages/home.md`。
- 修改名字、照片、简介和联系方式，编辑 `_config.yml`。
- 修改导航，编辑 `_data/navigation.yml`。CV 链接直接打开 `files/cv.pdf`。
- 调整主页和博客列表的页宽、字号和颜色，编辑 `assets/css/site.css`。
- 调整文章页布局，编辑 `assets/css/reading.css`。正文排版来自 Obsidian 同步的 `assets/css/border.css`。

## 用 Obsidian 发布

1. 用 Templater 的 `website-note` 模板写新笔记，填写 `title`、`date` 和摘要 `excerpt`。发布前将 `publish` 改为 `true`。
2. 首次同步前可填写英文 `web_slug`，例如 `pid-control`，使文章网址成为 `/notes/pid-control/`。
3. 在 Obsidian 命令面板运行 `Website Note Sync: 预览并同步当前笔记`，检查结果并同步。
4. 检查网站预览后提交并推送到 GitHub。Pages 部署完成后，文章会按 `date` 自动出现在 **Blog Posts** 对应的年份中。

现有笔记和附件的同步规则见 [Obsidian 同步指南](note-sync.md)。

## 直接添加 Markdown

也可以在仓库中新建 `_notes/pid-control.md`。文件名决定网址，`date` 决定归档年份与排序。

```markdown
---
title: PID 控制笔记
date: 2026-11-16
publish: true
excerpt: 记录 PID 控制器的基本原理与调参过程。
---

从这里开始写正文。
```

文章含公式时，可添加 `mathjax: true`。直接在仓库新建的纯 Markdown 不需要填写 `rendered_body` 或 `rendered_source_hash`。已由 Obsidian 导出的旧文章请在 Obsidian 更新并重新同步。
