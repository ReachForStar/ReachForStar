---
title: GitHub 个人主页仓库（ReachForStar/ReachForStar）
type: entity
tags: [github, profile, readme]
created: 2026-12-03
updated: 2026-12-03
status: active
---

# GitHub 个人主页仓库

`ReachForStar/ReachForStar` 是 GitHub Profile README 仓库：仓库名与用户名同名，其 `README.md` 会展示在公开主页 `github.com/ReachForStar` 顶部。仅仓库所有者登录时看到 "special repository" 提示，访客看不到。

## 结构

- `# 摘星` 标题与一句签名。
- `## 公开项目`：公开原创仓库，一行一项，格式为 `- **[仓库名](链接)** — 中文描述`。
- `## Fork 项目`：公开 fork，与原创项目分节展示。
- `## 私有项目`：活跃私有仓库精选。
- `## 技术栈`：`Rust` `TypeScript` `Python` `Tauri` `Fcitx5`。

## 维护约定

- 新增公开仓库后同步进「公开项目」，fork 进「Fork 项目」。
- 描述以 GitHub 仓库 description 为准，保持中文一行。
- 修改后提交并推送，主页内容自动更新。

## 待确认

- 私有项目清单是否为精选子集：当前列出全部活跃私有仓库，如需精简需人工决定。
