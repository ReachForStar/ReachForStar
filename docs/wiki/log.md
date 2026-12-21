# Wiki 操作日志

> 只追加、不修改历史。可用 `grep "^## \[" docs/wiki/log.md | tail -5` 看最近记录。
> 前缀格式：`## [YYYY-MM-DD] <init|feat|fix|query|lint|chore> | <简述>`

## [2026-12-03] init | wiki-memory hook 自动创建知识库骨架

## [2026-12-03] feat | 维护 GitHub 个人主页 README

- 核对账号仓库：公开原创 7 个、公开 fork 2 个、活跃私有 9 个。
- README 补 pi-qqbot，新增「Fork 项目」节（zed-ZH_CN、dsh-studio），同步私有项目清单。
- 提交 362095a、b483f39 并推送。

## [2026-12-03] feat | Fork 项目并入公开项目

- 按用户要求，将 zed-ZH_CN、dsh-studio 从「Fork 项目」节移入「公开项目」。
- 提交 cff2e3f 并推送。

## [2026-12-13] feat | 核对 GitHub 账户并同步个人主页

- 审计账号：公开 12（原创 8 + fork 4）、私有 13；资料字段完整，无硬编码密钥。
- README「公开项目」补 codearts、tokendash，并为 4 个 fork 标注上游来源；修正 dsh-studio 描述为文枢论文工作台。
- 记录 fork 上游差异：zed-ZH_CN 落后 256、dsh-studio 分叉、codearts 落后 15（自有提交在上游 PR #8）、tokendash 已完全并入上游且落后 34。
- 待确认项见 entities/github-profile.md。

## [2026-12-13] feat | 修正 dsh-studio 仓库定位

- dsh-studio GitHub description 由上游 tagline 改为文枢（Wenshu）论文工作台定位。
- 「私有项目」清单按用户决定维持精选，未补入其余 4 个私有仓库。

## [2026-12-21] feat | 核对 GitHub 账户并同步个人主页

- 新增公开仓库 actiondna-symbolic-skeletal-alignment（ActionDNA 论文实验代码与数据，12-16 推送），已补入 README「公开项目」。
- 同步三条与仓库 description 不一致的条目：dsh-studio 补「同一会话内完成论文阅读、实验与写作」；摘星输入法补「可选本地大模型增强」；a2a-bridge 补任务调用、多轮会话、skill 包与文件传输。
- fork 差异更新：zed-ZH_CN 已合并上游 main 并发布 v1.33.0（领先 266、落后 1）；dsh-studio 已合并上游至 0.3.0-rc.4 并打 dsh-v0.3.0 标签（领先 662、落后 0，Release 为草稿）；codearts 领先 15、落后 0，PR #8 仍未合并；tokendash 已同步上游并提交 3 个修复（领先 3、落后 0）。
- 待确认：actiondna 仓库已公开，README 仍写「This private repository」，且含 54 MB 论文实验数据，需决定改文案或转私有。

## [2026-12-21] fix | 更正 dsh-studio 定位与 actiondna 可见性描述

- 更正上一条：dsh-studio 仓库内无「文枢/Wenshu」代码、文档或提交，原「论文工作台」定位不成立；description 改为「DeepSeek Harness 定制分支：星域多智能体路由（启明/天权/瑶光/天梁）、A2A 网关与本地栈、Pi 后端与 Web UI 增强」，README 条目同步。
- actiondna-symbolic-skeletal-alignment README 的「This private repository」改为「This repository」，与公开可见性一致（提交 07eb65a）。
