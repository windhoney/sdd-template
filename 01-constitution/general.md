# 项目通用规范（宪法 / Constitution）

> 本文件是所有 AI 代码生成与团队协作的**第一上下文**，其他规范文件均以本文件为根基。
> 任何违反"绝对红线"的代码一律驳回，不得例外。

---

## 1. 绝对红线（Hard Constraints · 违反必驳回）

### 1.1 安全
- 严禁硬编码密钥/数据库密码/第三方 Token（必须走配置文件 + 环境变量）
- 严禁 SQL 字符串拼接，必须使用 ORM 参数化查询（`?` 占位）
- 严禁日志打印明文密码、完整手机号、完整身份证号、Token（必须脱敏）
- 严禁在前端 `localStorage` 存储 Token（必须 `sessionStorage`）
- 严禁使用未经转义的用户输入渲染 HTML（必须 `DOMPurify`）

### 1.2 数据
- 严禁物理删除，必须 `delete_time` 软删除
- 严禁使用数据库外键、触发器、存储过程（关联完整性由应用层事务维护）
- 严禁使用自增 ID 作为业务主键，必须 `BIGINT UNSIGNED + Snowflake`
- 严禁金额用 `FLOAT/DOUBLE/DECIMAL`，必须 `BIGINT` 存"分"
- 严禁字段为 `NULL`（除 `delete_time`），必须 `NOT NULL + DEFAULT`
- 严禁 `0` 作为有业务含义的状态值（`0` 仅保留为"未设置/占位"）

### 1.3 架构
- 严禁跨层调用（Handler→Model 绕开 Logic、Page→API 绕开 Service 等）
- 严禁在数据库事务中调用外部 API（网络、RPC、MQ）
- 严禁引入未在本文件 §2 技术栈锁定表内的框架/库

### 1.4 追踪与契约
- 所有 HTTP 响应必须包含 `trace` 字段（贯穿全链路）
- 所有 JSON 字段必须 `snake_case`（前后端一致）
- 业务状态码：`code = 200` 成功，其他为错误码（HTTP 始终返回 200，业务错误由 `code` 区分）
- 所有 ID 类字段 JSON 传字符串（避免 JS 53 位精度丢失）

### 1.5 注释
- 类/接口/DTO/公共函数注释覆盖率 **100%**
- 函数注释必含 `@param` / `@return` / `@throws`
- 严禁拼音、口语化、无意义注释（细节见 [comment-standard.md](../02-specs/comment-standard.md)）

---

## 2. 技术栈锁定（Tech Stack Lock）

### 2.1 后端
| 类别 | 技术 | 版本 |
|---|---|---|
| 语言 | Go | 1.24+ |
| 框架 | go-zero | 最新稳定版 |
| 代码生成 | goctl | 1.4.4+（强制使用） |
| ORM | GORM | v2 |
| RPC | gRPC + Protobuf | 3 |
| 分布式 ID | Snowflake | `int64` |
| 配置 | YAML + go-zero `conf` | - |
| 日志 | `logx`（结构化） | - |
| 追踪 | OpenTelemetry | - |

### 2.2 前端
| 类别 | 技术 | 版本 |
|---|---|---|
| 框架 | React | 18+ |
| 语言 | TypeScript | 5+（strict mode） |
| 构建 | Vite | 5+ |
| UI 库 | Ant Design | 5+ |
| HTTP | Axios | 1+ |
| 样式 | Less + BEM | - |
| 路由 | React Router DOM | 6+ |
| Cookie | js-cookie | 3+ |
| 工具 | Lodash | 4.17+ |

### 2.3 数据与中间件
| 类别 | 技术 | 版本 |
|---|---|---|
| 关系库 | MySQL / PostgreSQL | 8.0+ / 15+ |
| 缓存 | Redis | 6+ |
| 消息 | Kafka / RabbitMQ | 按项目定 |

> 任何新增依赖必须先更新本表并通过评审。

---

## 3. 接口契约硬约束（API Contract）

详见 [api-contract.md](../02-specs/api-contract.md)，核心要点：

- **响应结构**：`{ code: 200, msg: "ok", data: T, trace: "xxx" }`
- **字段命名**：snake_case（前后端一致，禁驼/蛇混用）
- **时间格式**：ISO 8601（`2026-04-27T10:30:00+08:00`），禁 Unix 时间戳
- **分页**：请求 `{ page, page_size }`，响应 `{ list, total, page, page_size }`
- **ID 类型**：Snowflake `int64` → JSON `string`
- **空值**：后端返回 `[]` / `""` / `0`，禁 `null`

---

## 4. 状态/布尔值统一约定

```
0  = 未设置 / 占位 / 默认（禁止作为业务值）
1  = 成功 / 是 / 启用 / 通过
2  = 失败 / 否 / 禁用 / 驳回
3+ = 业务扩展状态
```

**理由**：PATCH 场景下 JSON 的 `0` 和"未传字段"无法区分，强制 `0` 占位可彻底规避该类 bug。

---

## 5. 质量硬指标（Quality Gates）

| 指标 | 阈值 |
|---|---|
| 核心逻辑单元测试覆盖率 | ≥ 80% |
| API P95 延迟 | < 500ms |
| 目标 QPS（单实例） | ≥ 500 |
| 单请求 Goroutine 数 | ≤ 10 |
| 压测（1000 并发） | 无异常、无卡死、无 OOM |
| 命名合规率（抽检） | ≥ 98% |
| 代码评审通过率 | ≥ 95% 方可合并 |
| 注释覆盖率（公共 API） | 100% |

---

## 6. AI 协作四准则（摘要，详见 ai-behavior-guide.md）

1. **Think Before Coding** — 动手前陈述假设；有歧义必须提问
2. **Simplicity First** — 拒绝过度设计、未请求的"灵活性"
3. **Surgical Changes** — 仅改需求涉及的行，禁止顺手重构
4. **Goal-Driven Execution** — 任务转化为可验证目标，TDD 循环

---

## 7. Git 提交规范（Conventional Commits）

| 类型 | 说明 |
|---|---|
| `feat` | 新功能 |
| `fix` | 修复 bug |
| `docs` | 文档更新 |
| `style` | 代码格式（不影响运行） |
| `refactor` | 重构（非新功能/修复） |
| `test` | 测试相关 |
| `chore` | 构建/辅助工具变动 |
| `perf` | 性能优化 |

示例：`feat(user): 新增用户登录接口`、`fix(order): 修复金额计算精度问题`

禁止空 commit message、禁止 `update`、`1`、`tmp` 等无意义描述。

---

## 8. 违规分级处置

| 等级 | 情形 | 处置 |
|---|---|---|
| 轻微 | 命名/注释不规范 | 口头警示 + 限期整改 |
| 一般 | 跨层调用、函数超标 | 书面整改 + 绩效扣分 |
| 重大 | 安全漏洞、吞异常、违反红线 | 暂停开发权限 + 复盘整改 |
