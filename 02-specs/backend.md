# 后端开发规范（Go-Zero + GORM）

> 本文件与 [general.md](../01-constitution/general.md) 和 [api-contract.md](./api-contract.md) 配合使用。
> AI 生成后端代码时必须严格遵守本文件的目录结构、命名、工作流、质量红线。

---

## 1. 技术栈与版本锁定

| 类别 | 技术 | 版本 | 说明 |
|---|---|---|---|
| 语言 | Go | 1.24+ | `go.mod` 必须锁定 |
| 框架 | go-zero | 最新稳定版 | 微服务 + HTTP |
| 代码生成 | goctl | 1.4.4+ | **强制使用，禁止手写 handler/types** |
| ORM | GORM | v2 | 禁止使用 v1 |
| RPC | gRPC + Protobuf | 3 | 服务间通信 |
| 配置 | YAML + go-zero `conf` | - | 分环境配置 |
| 日志 | `logx` | - | 结构化日志 |
| 追踪 | OpenTelemetry | - | traceId 贯穿全链路 |
| 分布式 ID | Snowflake | - | `int64`，JSON 转 string |
| 密码哈希 | bcrypt | - | 禁止 MD5/SHA1 |
| 参数校验 | `go-playground/validator` | - | 依托 go-zero 内置 |

**禁止引入** 未列入此表的框架/库，如需新增必须先更新 [general.md](../01-constitution/general.md) §2.1。

---

## 2. goctl 工作流（强制）

所有 API/Model 代码**必须**通过 `goctl` 生成，禁止手写：

```bash
# 1. 生成 HTTP API 骨架
goctl api go -api api/user.api -dir . --style=go_zero

# 2. 生成 GORM 模型（基于 DDL）
goctl model mysql ddl -src="sql/user.sql" -dir="./internal/model" --style=go_zero

# 3. 生成 RPC 代码
goctl rpc protoc api/user.proto --go_out=./pb --go-grpc_out=./pb --zrpc_out=.
```

**禁止**：
- 手写 `internal/handler/*.go`（由 `.api` 生成）
- 手写 `internal/types/*.go`（由 `.api` 生成）
- 在生成文件中直接写业务逻辑（会被下次生成覆盖）
- 修改 `.api` 后不重新 `goctl generate`

---

## 3. 强制目录结构

每个 go-zero 服务**必须**遵循以下目录结构（新项目必须一致）：

```
service-name/
├── api/                      # API/RPC 定义文件
│   ├── user.api              # .api 文件
│   └── user.proto            # .proto 文件（RPC 服务）
├── etc/                      # YAML 配置
│   ├── user-api.yaml
│   └── user-api-prod.yaml
├── internal/
│   ├── config/               # 配置结构体
│   │   └── config.go
│   ├── handler/              # goctl 生成，仅参数绑定+调用 logic
│   │   └── user/
│   ├── logic/                # 业务逻辑层（核心）
│   │   └── user/
│   ├── middleware/           # 鉴权、限流、CORS、日志
│   │   ├── auth.go
│   │   └── rate_limit.go
│   ├── svc/                  # ServiceContext 依赖注入中心
│   │   └── service_context.go
│   ├── types/                # goctl 生成，请求/响应 DTO
│   ├── model/                # GORM 模型 + DAO
│   │   ├── base_model.go
│   │   └── user_model.go
│   └── errorx/               # 业务错误码
│       ├── codes.go          # 错误码常量
│       └── errors.go         # CodeError 封装
├── pkg/                      # 可跨服务复用的包
│   ├── snowflake/
│   ├── crypto/
│   └── jwt/
├── common/                   # 项目内复用
│   ├── constant/             # 全局常量、缓存 Key 常量
│   │   ├── cache_key.go      # 缓存 Key 常量
│   │   └── biz.go            # 业务常量
│   ├── response/             # CommonResponse 统一封装
│   │   └── response.go
│   └── util/                 # 工具方法
│       └── mask.go           # 敏感字段脱敏
├── test/                     # 集成测试、压测脚本
├── sql/                      # DDL 文件
├── go.mod
├── go.sum
├── Dockerfile
├── Makefile
└── main.go
```

**关键约束**：
- 单目录文件 > 30 个必须按业务模块拆二级子目录（如 `logic/user/`、`logic/order/`）
- 常量**只能**放 `common/constant/`，禁止散落在业务代码中
- 工具方法**只能**放 `common/util/` 或 `pkg/`，禁止业务层直接写工具函数
- Model **只能**放 `internal/model/`，禁止在 logic 层直接写 SQL

---

## 4. 分层架构（严格四层）

| 层 | 职责 | 禁止 |
|---|---|---|
| **Handler** | 参数绑定、调用 Logic、封装响应 | 写业务逻辑、直接操作 DB、处理事务 |
| **Logic** | 核心业务、事务控制、组合调用 Model/RPC | 处理 HTTP 细节、写 SQL |
| **Model/DAO** | GORM 模型、基础 CRUD、单表查询 | 业务判断、事务控制（事务由 Logic 发起） |
| **SVC** | 依赖注入（DB、Redis、RPC Client） | 写任何业务代码 |

**禁止**：Handler 跨层直调 Model、Logic 返回 `*http.Response`、Model 调用其他 Model。

---

## 5. 统一响应与 Trace（强制）

所有接口**必须**通过 `common/response` 返回，**必须**携带 `trace`：

```go
// common/response/response.go
package response

import (
    "context"
    "net/http"

    "github.com/zeromicro/go-zero/core/logx"
    "github.com/zeromicro/go-zero/rest/httpx"
)

type CommonResponse struct {
    Code  int         `json:"code"`
    Msg   string      `json:"msg"`
    Data  interface{} `json:"data"`
    Trace string      `json:"trace"`
}

func Success(ctx context.Context, w http.ResponseWriter, data interface{}) {
    if data == nil {
        data = struct{}{}
    }
    httpx.OkJson(w, CommonResponse{
        Code:  200,
        Msg:   "ok",
        Data:  data,
        Trace: logx.WithContext(ctx).GetTraceID(),
    })
}

func Error(ctx context.Context, w http.ResponseWriter, err error) {
    code, msg := errorx.Parse(err)
    httpx.OkJson(w, CommonResponse{
        Code:  code,
        Msg:   msg,
        Data:  struct{}{},
        Trace: logx.WithContext(ctx).GetTraceID(),
    })
}
```

Handler 标准写法：

```go
func UserInfoHandler(svcCtx *svc.ServiceContext) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        var req types.UserInfoReq
        if err := httpx.Parse(r, &req); err != nil {
            response.Error(r.Context(), w, errorx.NewCodeError(10001, err.Error()))
            return
        }

        l := logic.NewUserInfoLogic(r.Context(), svcCtx)
        resp, err := l.UserInfo(&req)
        if err != nil {
            response.Error(r.Context(), w, err)
            return
        }
        response.Success(r.Context(), w, resp)
    }
}
```

---

## 6. 错误码与错误处理

### 6.1 错误码定义

```go
// internal/errorx/codes.go
package errorx

const (
    CodeSuccess = 200

    // 通用 1xxxx
    CodeParamInvalid  = 10001
    CodeUnauthorized  = 10401
    CodeForbidden     = 10403
    CodeNotFound      = 10404
    CodeRateLimit     = 10429

    // 用户 2xxxx
    CodeUserNotFound  = 20001
    CodePwdWrong      = 20002

    // 系统 9xxxx
    CodeInternalError = 90001
    CodeDependError   = 90002
)
```

### 6.2 CodeError 封装

```go
// internal/errorx/errors.go
package errorx

type CodeError struct {
    Code int
    Msg  string
}

func (e *CodeError) Error() string { return e.Msg }

func NewCodeError(code int, msg string) *CodeError {
    return &CodeError{Code: code, Msg: msg}
}

func Parse(err error) (int, string) {
    if ce, ok := err.(*CodeError); ok {
        return ce.Code, ce.Msg
    }
    return CodeInternalError, "系统内部错误"
}
```

### 6.3 强制约束

- **严禁** `panic`，业务错误一律 `return err`
- **严禁** 吞异常（`_ = err`、`defer recover()` 不记录日志）
- **严禁** 错误信息直接暴露 SQL/堆栈给前端（用统一 `msg`）
- 非核心异常必须降级处理并记录日志

---

## 7. GORM 规范

### 7.1 BaseModel（全表嵌入）

```go
// internal/model/base_model.go
package model

import "gorm.io/gorm"

type BaseModel struct {
    ID         int64          `gorm:"column:id;primaryKey"      json:"id,string"`
    CreateTime Time           `gorm:"column:create_time"        json:"create_time"`
    UpdateTime Time           `gorm:"column:update_time"        json:"update_time"`
    DeleteTime gorm.DeletedAt `gorm:"column:delete_time;index"  json:"-"`
}
```

### 7.2 模型示例

```go
// internal/model/user_model.go
package model

// User 用户主表
// @author zhanghw
// @date   2026-04-27
type User struct {
    BaseModel
    UserName   string `gorm:"column:user_name;size:64;not null;default:''"  json:"user_name"`
    Phone      string `gorm:"column:phone;size:11;not null;default:''"      json:"phone"`
    Password   string `gorm:"column:password;size:128;not null;default:''"  json:"-"`
    UserStatus int8   `gorm:"column:user_status;not null;default:0"         json:"user_status"` // 0=未设置 1=启用 2=禁用
}

func (User) TableName() string { return "user" }
```

### 7.3 强制约束

- **必须** 定义 `TableName()` 方法
- **必须** 使用参数化查询（`?` 占位）
- **严禁** `fmt.Sprintf` 拼接 SQL
- **严禁** 在 Model 层写业务判断
- 事务**必须**用 `db.Transaction(func(tx *gorm.DB) error { ... })`
- 金额字段**必须** `BIGINT` 存分：`Amount int64 \`gorm:"column:amount;not null;default:0"\``
- ID 必须在创建时由 Snowflake 生成，不依赖 `AUTO_INCREMENT`

### 7.4 事务示例

```go
func (l *CreateOrderLogic) CreateOrder(req *types.CreateOrderReq) error {
    return l.svcCtx.DB.Transaction(func(tx *gorm.DB) error {
        // 1. 扣库存
        if err := tx.Model(&model.Stock{}).
            Where("sku_id = ? AND stock_qty >= ?", req.SkuID, req.Qty).
            Update("stock_qty", gorm.Expr("stock_qty - ?", req.Qty)).Error; err != nil {
            return err
        }
        // 2. 创建订单
        order := &model.Order{ /* ... */ }
        return tx.Create(order).Error
    })
}
```

**禁止**：在事务中调用外部 HTTP/RPC/MQ。

---

## 8. TDD 工作流（强制）

### 8.1 循环

```
红（Red）→ 绿（Green）→ 重构（Refactor）
```

1. **红**：先写 `xxx_test.go`，run 后失败
2. **绿**：写最小实现让测试通过
3. **重构**：优化代码结构，测试保持通过

### 8.2 覆盖率要求

- Logic 层核心业务：**≥ 80%**
- Model 层 DAO：**≥ 60%**
- Handler 层：通过集成测试覆盖
- 覆盖率命令：`go test -cover ./... -coverprofile=coverage.out`
- CI 必须卡覆盖率阈值，未达标不允许合并

### 8.3 测试文件组织

```
internal/logic/user/
├── user_info_logic.go
├── user_info_logic_test.go     # 单元测试
├── register_logic.go
└── register_logic_test.go
```

### 8.4 测试示例

```go
func TestUserInfoLogic_UserInfo(t *testing.T) {
    // Given
    svcCtx := &svc.ServiceContext{DB: mockDB()}
    logic := NewUserInfoLogic(context.Background(), svcCtx)

    // When
    resp, err := logic.UserInfo(&types.UserInfoReq{UserID: "1001"})

    // Then
    assert.NoError(t, err)
    assert.Equal(t, "1001", resp.UserID)
}
```

---

## 9. 性能红线

| 指标 | 阈值 |
|---|---|
| 单接口 P95 延迟 | < 500ms |
| 单接口 P99 延迟 | < 1s |
| 单实例目标 QPS | ≥ 500 |
| 单请求 Goroutine 数 | ≤ 10 |
| Context 超时 | 必设，默认 3s |
| 压测 1000 并发 | 无异常、无卡死、无 OOM |

### 9.1 Goroutine 管控

```go
// ✅ 推荐：WaitGroup + 超时
var wg sync.WaitGroup
for _, task := range tasks {
    wg.Add(1)
    go func(t Task) {
        defer wg.Done()
        ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
        defer cancel()
        t.Run(ctx)
    }(task)
}
wg.Wait()

// ❌ 禁止：裸 goroutine、无超时、无错误处理
go doSomething()
```

### 9.2 压测报告

项目上线前**必须**提供压测报告，包含：
- 接口 QPS、P50/P95/P99
- CPU/内存/goroutine 数曲线
- 异常数、超时数
- 瓶颈分析与优化记录

---

## 10. 日志规范

### 10.1 强制字段

- `traceId`：全链路唯一（`logx.WithContext(ctx)` 自动注入）
- `req_path`、`req_method`、`req_time`、脱敏后的参数
- 异常：类型、位置、堆栈、处理结果

### 10.2 级别

- `ERROR`：业务异常、系统错误（必须上报告警）
- `WARN`：可降级的异常、非关键超时
- `INFO`：关键业务节点（下单、支付、注销）
- `DEBUG`：仅开发环境，生产禁用

### 10.3 敏感脱敏

```go
// common/util/mask.go
func MaskPhone(phone string) string {
    if len(phone) != 11 { return "***" }
    return phone[:3] + "****" + phone[7:]
}
```

**禁止**：打印明文密码、完整身份证号、完整银行卡号、完整 Token、SQL 原语。

---

## 11. 安全审计清单（AI 生成代码后必须输出）

AI 产出代码后**必须**附一份自我审计报告，逐项打勾：

```markdown
## 安全审计报告

- [ ] SQL 全部使用 GORM 参数化查询，无字符串拼接
- [ ] 所有请求 DTO 含 `validate` tag（required、max、min、email 等）
- [ ] 密码字段使用 bcrypt 哈希，JSON 响应中标 `json:"-"`
- [ ] 日志中无明文敏感信息（已调用脱敏工具）
- [ ] 所有接口响应含 `trace` 字段
- [ ] 业务错误使用 errorx.CodeError，未直接 panic
- [ ] Goroutine 均有超时/WaitGroup 管控，无泄漏风险
- [ ] 事务中未调用外部 HTTP/RPC/MQ
- [ ] 核心 Logic 已写单元测试，覆盖率 ≥ 80%
- [ ] Handler 仅做参数绑定，未包含业务逻辑
- [ ] 文件命名 snake_case，无驼峰/拼音
- [ ] 公共函数注释覆盖率 100%
```

---

## 12. 命名规范

| 对象 | 规范 | 示例 |
|---|---|---|
| 文件 | `snake_case` | `user_handler.go`、`order_logic.go` |
| 测试文件 | `xxx_test.go` | `user_logic_test.go` |
| 包 | 小写单词 | `package user`、`package errorx` |
| 变量（私有） | `lowerCamelCase` | `userID`、`orderAmount` |
| 变量（公开） | `UpperCamelCase` | `UserID`、`OrderAmount` |
| 常量 | `UPPER_SNAKE_CASE` | `MAX_PAGE_SIZE`、`TOKEN_EXPIRE_TIME` |
| 接口 | `I` 前缀 + `PascalCase` | `IUserService`、`IOrderRepository` |
| 错误变量 | `Err` 前缀 | `ErrUserNotFound` |

---

## 13. 函数规范

- 单函数有效行数 **≤ 50**（不含注释、空行）
- 入参数量 **≤ 5**，超过必须封装 DTO
- 单一职责，禁止多功能耦合
- 公共函数注释覆盖率 **100%**（含 `@param` `@return` `@throws`，格式见 [comment-standard.md](./comment-standard.md)）

---

## 14. 配置管理

```yaml
# etc/user-api.yaml
Name: user-api
Host: 0.0.0.0
Port: 8888

Mysql:
  DataSource: ${MYSQL_DSN}  # 从环境变量读取，禁硬编码

Redis:
  Host: ${REDIS_HOST}
  Type: node
  Pass: ${REDIS_PASS}

Jwt:
  AccessSecret: ${JWT_SECRET}
  AccessExpire: 86400
```

**禁止**：在 YAML 中硬编码密码、密钥、生产 DSN。**必须**通过环境变量注入。

---

## 15. 代码评审清单

- [ ] 遵循目录结构（§3）
- [ ] 通过 goctl 生成而非手写（§2）
- [ ] 统一响应与 trace（§5）
- [ ] 错误码规范（§6）
- [ ] GORM 参数化查询（§7）
- [ ] 单元测试覆盖率达标（§8）
- [ ] Goroutine 管控（§9.1）
- [ ] 日志脱敏（§10.3）
- [ ] 安全审计报告（§11）
- [ ] 命名规范（§12）
- [ ] 函数行数/参数达标（§13）
- [ ] 配置无硬编码（§14）
- [ ] 注释规范（见 comment-standard.md）
