---
title: GitHub 个人主页仓库（ReachForStar/ReachForStar）
type: entity
tags: [github, profile, readme]
created: 2026-12-03
updated: 2026-12-13
status: active
---

# GitHub 个人主页仓库

`ReachForStar/ReachForStar` 是 GitHub Profile README 仓库：仓库名与用户名同名，其 `README.md` 会展示在公开主页 `github.com/ReachForStar` 顶部。仅仓库所有者登录时看到 "special repository" 提示，访客看不到。

## 结构

- `# 摘星` 标题与一句签名，与账号 bio 保持一致。
- `## 公开项目`：一行一项，格式为 `- **[仓库名](链接)** — 中文描述`；fork 项在描述后加「fork 自 <上游 owner/repo>」。
- `## 私有项目`：活跃私有仓库精选。
- `## 技术栈`：`Rust` `TypeScript` `Python` `Tauri` `Fcitx5`。

## 维护约定

- 新增公开仓库（含 fork）后同步进「公开项目」，描述以仓库实际用途为准，fork 标注上游。
- 描述以 GitHub 仓库 description 为准，保持中文一行。
- 修改后提交并推送，主页内容自动更新。

## 账号现状（2026-12-13 核对）

- 公开仓库 12 个：原创 8 个、fork 4 个（zed-ZH_CN、dsh-studio、codearts、tokendash），另有本 profile 仓库自身。
- 私有仓库 13 个，README「私有项目」列出其中 9 个。
- 资料：name 摘星、company 安徽中医药大学、location 中国安徽合肥、bio 与 README 签名一致；blog 与 twitter 为空。

### fork 上游差异

| fork | 上游 | 状态 |
| --- | --- | --- |
| zed-ZH_CN | zed-industries/zed | 分叉：领先 21、落后 256（停在 v1.32.0，上游已发 v1.33.0-pre） |
| dsh-studio | deepseek-ai/deepseek-harness | 分叉：领先 765、落后 676（自有改动为文枢论文工作台） |
| codearts | yuweihao17/codearts | 落后 15；自有 15 个提交已进入上游 PR #8（未合并） |
| tokendash | zhangferry/tokendash | 无独有提交，fork main 是上游 main 祖先，落后 34 |

## 待确认

- 「私有项目」清单口径：当前列 9 个，实际私有 13 个；未列出的 4 个为 ChineseMedical-QA、docker_images_pusher、GPT-0-code-train、task。是否补入或维持精选需人工决定。
- 「摘星输入法」条目对应仓库名为 `reachforstar-ime`，条目名与仓库名不一致。
- dsh-studio 的 GitHub 仓库 description 仍为上游文案「DeepSeek Harness: Everything is a Plugin.」，与仓库实际的文枢定制 fork 定位不符，是否改 description 需人工决定。
