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
