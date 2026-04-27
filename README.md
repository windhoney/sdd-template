# SDD 模板库（AI-Ready · 企业级范本）

> 一套可直接喂给 AI IDE（Cursor / Qoder / Claude Code / Cline 等）的**规范驱动开发（Spec-Driven Development）模板**。
> 目标：AI 按本模板规范生成的代码，可直接指导团队完成一个项目从 DDL 到前端联调的完整开发，避免返工。

---

## 📁 目录结构

```
sdd-template/
├── README.md                       # 本说明文件
│
├── 01-constitution/                # 宪法：红线 / 技术栈 / 质量硬指标
│   └── general.md                  # 第一上下文（AI 必读）
│
├── 02-specs/                       # 专项规范
│   ├── api-contract.md             # 🔥 前后端接口契约（单一事实源）
│   ├── comment-standard.md         # 🔥 注释规范（多语言通用）
│   ├── backend.md                  # Go-Zero + GORM 规范
│   ├── frontend.md                 # React + TypeScript 规范
│   ├── database.md                 # MySQL/PG 设计规范
│   └── ai-behavior-guide.md        # AI 工作流与审计清单
│
├── 03-requirements/                # 项目需求（唯一需修改的目录）
│   └── project-brief.md            # 项目简报
│
├── 00-inbox/                       # 原始需求收集
│   └── raw-requirements.md
│
└── 原始开发标准/                    # 溯源文档（只读，请勿修改）
    ├── CLAUDE.md
    ├── 代码编码标准化规范.md
    ├── 前端开发规范指南.md
    └── 🚀 AI 项目开发标准指令集 (Go-Zero + GORM 版).md
```

---

## 🎯 核心契约锁定（一眼对齐）

| 项 | 约定 | 备注 |
|---|---|---|
| **字段命名** | `snake_case` 全链路 | DB → Go json tag → API → TS interface 直通 |
| **业务状态码** | `code = 200` 成功，其他为错误码 | HTTP 始终 200 |
| **状态/布尔** | `0=未设置`、`1=成功/是`、`2=失败/否` | 杜绝 PATCH 歧义 |
| **ID** | Snowflake `int64`，JSON 传 `string` | 避免 JS 精度丢失 |
| **时间** | ISO 8601 字符串 | 禁 Unix 时间戳 |
| **金额** | `BIGINT` 存分 | 禁 `FLOAT/DECIMAL` |
| **软删除** | `delete_time` | 禁物理删除 |
| **外键** | 禁止 DDL 外键 | 由应用层事务维护 |

---

## 🔀 AI 使用流程

```
┌─────────────────────────────────────────────────────┐
│ 1. 读 01-constitution/general.md  ← 第一上下文      │
│    └── 红线、技术栈、质量硬指标                     │
├─────────────────────────────────────────────────────┤
│ 2. 读 02-specs/api-contract.md   ← 前后端契约       │
│    └── snake_case、code=200、错误码                 │
├─────────────────────────────────────────────────────┤
│ 3. 读 02-specs/comment-standard.md ← 注释规范       │
│    └── 覆盖率 100%、@param/@return                  │
├─────────────────────────────────────────────────────┤
│ 4. 按需加载专项规范：                               │
│    ├── backend.md  （写后端代码时）                 │
│    ├── frontend.md （写前端代码时）                 │
│    └── database.md （写 DDL 时）                    │
├─────────────────────────────────────────────────────┤
│ 5. 参考 ai-behavior-guide.md                        │
│    └── 工作流 7 步 + 自我安全审计报告               │
├─────────────────────────────────────────────────────┤
│ 6. 读 03-requirements/project-brief.md              │
│    └── 本项目的具体业务需求                         │
└─────────────────────────────────────────────────────┘
```

---

## 🚀 使用说明

### 1. 初始化
将 `sdd-template/` 复制到新项目根目录（可重命名为 `docs/` 或 `.sdd/`）。

### 2. 填写需求
编辑 `03-requirements/project-brief.md`，描述本项目的业务目标、关键实体、核心功能。

### 3. 启动 AI 会话
在 AI IDE 中将以下内容作为**系统提示词 / 上下文**注入：

```
【角色】
你是精通 Go 1.24 + go-zero + GORM v2 的资深后端架构师，
同时熟练 React 18 + TypeScript 5 + Ant Design 5 + Axios 的前端工程实践。

【强制遵守的规范文件】（按优先级）
1. 01-constitution/general.md        —— 宪法，不可违反
2. 02-specs/api-contract.md          —— 前后端接口契约
3. 02-specs/comment-standard.md      —— 注释规范
4. 02-specs/ai-behavior-guide.md     —— 工作流与审计
5. 02-specs/backend.md               —— 后端规范
6. 02-specs/frontend.md              —— 前端规范
7. 02-specs/database.md              —— 数据库规范

【核心契约（不可协商）】
- 字段命名：snake_case 全链路
- 业务状态码：code=200 成功
- 状态/布尔：0=未设置 / 1=成功/是 / 2=失败/否
- 金额 BIGINT 存分；ID 用 Snowflake；软删除 delete_time
- 无外键；无物理删除；无 panic；无 SQL 拼接

【工作流】
按 ai-behavior-guide.md §6 的 7 步执行：
DDL → API → Model → Logic → Handler → 单元测试 → 安全审计报告

【本次项目需求】
参见 03-requirements/project-brief.md

如果你已理解，请回复："SDD 架构师已就绪，请下达指令。"
```

### 4. 生成与验收
AI 每轮产出必须：
- 按工作流顺序交付
- 附带自我安全审计报告
- 符合命名/目录/注释三规范

---

## 🧰 团队协作建议

- **规范版本化**：将 `sdd-template/` 纳入 Git，规范变更走 PR 评审
- **CI 集成**：配置 lint、test、注释覆盖率检查，不达标阻断合并
- **双人评审**：核心模块必须双人评审，命名/注释/安全为必查项
- **压测报告**：上线前必须提交压测报告（QPS、P95、内存、Goroutine）
- **安全扫描**：上线前必须通过 SAST 扫描（SQL 注入、XSS、CSRF）

---

## 📚 溯源

本模板提炼自以下内部标准（见 `原始开发标准/` 目录）：
- 《代码编码标准化规范》
- 《前端开发规范指南》
- 《AI 项目开发标准指令集（Go-Zero + GORM 版）》
- 《CLAUDE.md 行为准则》

---

## 📝 版本

| 版本 | 日期 | 说明 |
|---|---|---|
| 1.0 | 2026-04-27 | 首版精简 |
| 2.0 | 2026-04-27 | 深度补全版：契约锁定 + 目录规范 + 注释规范 + 审计工作流 |
