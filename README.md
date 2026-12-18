# GoldHouse DAO Data · 治理数据存证仓库

GoldHouse DAO 平台的**公开数据存证库**：所有提案、任务、投票意见、审核留痕、积分台账、账号相关申请与复核记录，均以 Markdown（YAML frontmatter + 正文）由平台自动推送至此仓库。**本仓库只存可公开内容**：钱包地址可公开，邮箱 / GA 密钥 / 会话 / 积分账本明细一律只留服务器本地 SQLite，永不入库。

- 软件代码仓库：`github.com/Tarqila/GANA-TOOL` 分支 `GoldHouse_DAO`（路径 `GoldHouse_DAO/`）
- 制度与规划：本仓库 `governance/`
- 平台自动推送配置：服务器 `.env` 设 `GITHUB_REPO=Tarqila/GoldHouse_DAO_Data` + fine-grained PAT（仅 Contents 读写）

## 目录规则（路径即规则，与平台 `record()` 的 repo_path 一一对应）

```
GoldHouse_DAO_Data/
├── README.md                  # 本规则总纲
├── governance/                # 制度与规划：平台需求与系统架构、制度体系介绍
├── proposals/<YYYY>/          # 提案存卷：GH-AIP-<YYYY>-<NNN>.md（含正文、审核留痕、投票意见汇总）
├── tasks/<YYYY>/              # 任务存卷：GH-TASK-<YYYY>-<NNN>.md（含接取与验收记录）
├── ledger/<YYYY-MM>.md       # 积分台账（按月一卷，全量流水）
├── accounts/
│   ├── applications/          # 职位/部门申请与审核结论（加入部门 / 常任 P1 / 负责人 P0）
│   ├── remarks/               # 管理员备注（YYYY-MM-DD-<地址>.md，事实记录）
│   ├── roles/                 # 管理员直设职位/标签与任免留痕（role_set / admin_kind_set，YYYY-MM-DD-<地址>.md，任免追加 -adminkind）
│   └── rebind/                # 钱包找回复核记录（旧地址 → 新地址，GA 验证标记）
├── reviews/<YYYY-MM-DD>/      # 审核留痕（提案/任务每次通过、驳回、归档）
├── config/                    # 公开配置快照（投票参数、主页文案；不含密钥）
└── media/                     # 图片：内容图片 media/<类别>/<YYYY>/ ；平台界面主题插画 media/ui-theme/
```

## 规则要点

1. **一事件一文件**：每个提案/任务/申请/备注独立 MD，命名含编号或日期+地址；公示记录永不下线、永不改写（修改生成新留痕文件，Git 历史即审计链）。
2. **台账按月滚动**：积分流水聚合成 `ledger/<YYYY-MM>.md`，每月覆盖更新（同路径新 commit，历史在 Git 里）。
3. **地址可公开，邮箱与 GA 不可**：存证 MD 只出现钱包地址（链上公开身份）；邮箱、GA 绑定状态、session、积分余额等留在服务器 SQLite（`dao.db`）。
4. **密钥永不入库**：GitHub PAT 只存服务器 `.env`；服务器备份走加密通道而非 Git。

## 写入方

本仓库的唯一写入者是 GoldHouse DAO 平台服务（`server/github.js` 的 outbox 管道）：事件发生时立即推送，失败进入 `md_outbox` 队列由管理台一键重推。人工直接提交仅限 `governance/` 的规划文档更新。

—— 2026-12-17 初始化（v1.1 存储架构拍板）
