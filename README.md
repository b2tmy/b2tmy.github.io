# 我的技术博客

基于 [Hexo](https://hexo.io/) + GitHub Pages 搭建的个人技术博客。

**博客地址**: [http://b2tmy.top/](http://b2tmy.top/)

## 本地开发

```bash
# 安装依赖
npm install

# 启动本地服务器（http://localhost:4000）
hexo server

# 或者
npx hexo server
```

## 创建新文章

```bash
hexo new "文章标题"
```

文章会在 `source/_posts/` 目录下生成，使用 Markdown 格式编写。

## 部署到 GitHub Pages

```bash
# 清理并生成静态文件
hexo clean && hexo generate

# 部署到 GitHub Pages
hexo deploy
```

## 域名配置

本博客绑定域名为 **b2tmy.top**，`source/CNAME` 文件中已配置。

## 文章格式

```markdown
---
title: 文章标题
date: 2026-07-21 10:00:00
tags:
  - 标签1
  - 标签2
categories:
  - 分类名
description: 文章摘要
---

文章正文...
```
