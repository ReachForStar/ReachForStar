---
title: GitHub 个人主页仓库（ReachForStar/ReachForStar）
type: entity
tags: [github, profile, readme]
created: 2026-12-03
updated: 2026-12-21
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

## 账号现状（2026-12-21 核对）

- 公开仓库 13 个（含本 profile 仓库）：原创 8 个、fork 4 个。原创为 pi-weixin-bridge、pi-qqbot、excalidraw-tools-mcp、dsh-client-ui-polish、reachforstar-llm-wiki、amax、dnsopt-swift、actiondna-symbolic-skeletal-alignment；fork 为 zed-ZH_CN、dsh-studio、codearts、tokendash。
- 私有仓库 13 个，README「私有项目」维持精选 9 个。
- README「公开项目」12 条，与 GitHub 公开仓库一一对应（不含 profile 自身）。
- 资料：name 摘星、company 安徽中医药大学、location 中国，安徽，合肥、bio 与 README 签名一致；blog、twitter、hireable 为空；followers 3、following 6。

### fork 上游差异

| fork | 上游 | 状态 |
| --- | --- | --- |
| zed-ZH_CN | zed-industries/zed | 领先 266、落后 1；已合并上游 main（53 提交）并发布 v1.33.0（12-20） |
| dsh-studio | deepseek-ai/deepseek-harness | 领先 662、落后 0；已合并上游至 0.3.0-rc.4，打 dsh-v0.3.0 标签（12-20），Release 仍为草稿 |
| codearts | yuweihao17/codearts | 领先 15、落后 0；自有 15 个提交对应上游 PR #8，仍未合并 |
| tokendash | zhangferry/tokendash | 领先 3、落后 0；已同步上游并提交 3 个修复（12-20） |

## 决策

- 「私有项目」维持精选：README 列 9 个，未列出的 ChineseMedical-QA、docker_images_pusher、GPT-0-code-train、task 不补入（2026-12-13 用户决定）。
- dsh-studio 仓库 description 已于 2026-12-13 改为文枢定位文案，不再沿用上游 tagline。

## 待确认

- actiondna-symbolic-skeletal-alignment 已公开，但 README 的 Data availability 仍写「This private repository includes…」，与公开可见性矛盾；仓库含 54 MB 论文实验数据（骨骼关键点、专家评分），是否改为公开说明或转回私有需人工决定。
- 「摘星输入法」条目对应仓库名为 `reachforstar-ime`，条目名与仓库名不一致。
