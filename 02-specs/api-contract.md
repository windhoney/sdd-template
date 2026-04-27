# 前后端接口契约（API Contract）

> 本文件是前后端协作的**单一事实源**。凡接口相关争议，一律以本文件为准。
> 后端生成代码、前端消费接口，均必须严格遵守，避免"后端驼峰前端蛇形"、"code 0/200 不一致"等返工问题。

---

## 1. 统一响应结构（Response Envelope）

所有 HTTP 接口**必须**返回以下 JSON 结构（HTTP 状态码始终为 200，业务错误由 `code` 区分）：

```json
{
  "code": 200,
  "msg": "ok",
  "data": { },
  "trace": "7f3a9b8c-2d1e-4f5a-8b9c-0d1e2f3a4b5c"
}
```

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `code` | int | 是 | 业务状态码，**200 = 成功**，其他为错误码 |
| `msg` | string | 是 | 提示信息：成功为 `"ok"`，失败为面向用户的错误描述 |
| `data` | object / array / null | 是 | 业务数据载荷；无数据时为 `{}` 或 `[]` |
| `trace` | string | 是 | 全链路追踪 ID（由 `logx.WithContext(ctx)` 从 context 提取） |

**禁止**：
- 不同接口返回结构不一致
- 成功但无数据时 `data: null`（必须 `{}` / `[]`）
- 省略 `trace` 字段
- 用 HTTP 状态码 4xx/5xx 代替业务错误（除框架级异常外）

---

## 2. 字段命名（Naming）

### 2.1 全链路 snake_case

| 层 | 示例 |
|---|---|
| MySQL 字段 | `user_id`, `create_time`, `pay_status` |
| Go struct tag | `` `json:"user_id" gorm:"column:user_id"` `` |
| JSON 响应 | `{ "user_id": "1234", "create_time": "..." }` |
| TypeScript 接口 | `interface User { user_id: string; create_time: string; }` |

**禁止**：前端自行 `camelCase(data)` 或后端 `json:"userId"`，全链路直通。

### 2.2 Go struct 标准写法

```go
type UserInfo struct {
    UserID     string `json:"user_id"`     // Snowflake 转字符串
    UserName   string `json:"user_name"`
    PayStatus  int    `json:"pay_status"`  // 0=未设置 1=成功 2=失败
    CreateTime string `json:"create_time"` // ISO 8601
}
```

### 2.3 TypeScript 接口标准写法

```typescript
/** 用户信息 */
interface UserInfo {
  /** 用户 ID（Snowflake 转字符串） */
  user_id: string;
  /** 用户名 */
  user_name: string;
  /** 支付状态：0=未设置 1=成功 2=失败 */
  pay_status: 0 | 1 | 2;
  /** 创建时间（ISO 8601） */
  create_time: string;
}
```

---

## 3. 数据类型约定

| 业务类型 | 后端存储 | JSON 传输 | TS 类型 | 备注 |
|---|---|---|---|---|
| ID | `int64`（Snowflake） | `string` | `string` | 避免 JS 53 位精度丢失 |
| 金额 | `BIGINT`（分） | `number` | `number` | 前端展示时 `amount / 100` |
| 时间 | `DATETIME(3)` | `string`（ISO 8601） | `string` | `2026-04-27T10:30:00+08:00` |
| 布尔 | `TINYINT`（0/1/2） | `number` | `0 \| 1 \| 2` | 0=未设置 1=是 2=否 |
| 状态 | `TINYINT`（0/1/2/3+） | `number` | `0 \| 1 \| 2 \| 3` | 0=未设置 1=成功 2=失败 |
| 枚举 | `TINYINT` | `number` | `enum` / 联合类型 | 禁用字符串枚举存储 |
| 列表 | - | `array` | `T[]` | 空列表返 `[]`，禁 `null` |
| 对象 | - | `object` | `interface` | 空对象返 `{}`，禁 `null` |

**禁止**：
- 时间用 Unix 秒/毫秒时间戳
- ID 用 `number`（JS 精度问题）
- 列表/对象返回 `null`

---

## 4. 分页规范（Pagination）

### 4.1 请求

```json
{
  "page": 1,
  "page_size": 20,
  "keyword": "xxx"
}
```

| 字段 | 类型 | 约束 | 默认 |
|---|---|---|---|
| `page` | int | ≥ 1 | 1 |
| `page_size` | int | 1 ~ 100 | 20 |

### 4.2 响应

```json
{
  "code": 200,
  "msg": "ok",
  "data": {
    "list": [ { ... }, { ... } ],
    "total": 128,
    "page": 1,
    "page_size": 20
  },
  "trace": "..."
}
```

**禁止**：`total` 用字符串、`list` 返 `null`、游标分页与页码分页混用。

---

## 5. 业务状态码字典（errno）

### 5.1 分段约定

| 段 | 含义 |
|---|---|
| `200` | 成功 |
| `1xxxx` | 通用错误（参数、鉴权、限流） |
| `2xxxx` | 用户域错误 |
| `3xxxx` | 订单域错误 |
| `4xxxx` | 商品域错误 |
| `9xxxx` | 系统错误（DB、RPC、内部异常） |

### 5.2 标准错误码

| code | msg | 说明 |
|---|---|---|
| 200 | ok | 成功 |
| 10001 | 参数不合法 | 参数校验失败 |
| 10401 | 未登录或登录已过期 | **前端拦截器必须跳转登录** |
| 10403 | 无权限访问 | |
| 10404 | 资源不存在 | |
| 10429 | 请求过于频繁 | 限流触发 |
| 20001 | 用户不存在 | |
| 20002 | 密码错误 | |
| 90001 | 系统内部错误 | 不对外暴露细节 |
| 90002 | 依赖服务异常 | |

> 项目启动时，后端在 `internal/errorx/codes.go`、前端在 `src/config/errno.ts` 各维护一份，保持同步。

---

## 6. 前端消费标准模板

```typescript
// utils/request.ts 响应拦截器片段
service.interceptors.response.use((response) => {
  const res = response.data;

  if (res.code === 200) {
    return res; // 成功，透传
  }

  if (res.code === 10401) {
    message.error('登录已过期，请重新登录');
    window.location.href = `/login?redirect=${encodeURIComponent(location.pathname)}`;
    return Promise.reject(res);
  }

  message.error(res.msg || '请求失败');
  return Promise.reject(res);
});
```

```typescript
// API 层标准写法
export function getUserInfo(user_id: string): Promise<ApiResponse<UserInfo>> {
  return request({ url: '/user/info', method: 'get', params: { user_id } });
}
```

---

## 7. 后端生产标准模板

```go
// common/response/response.go
type CommonResponse struct {
    Code  int         `json:"code"`
    Msg   string      `json:"msg"`
    Data  interface{} `json:"data"`
    Trace string      `json:"trace"`
}

// Success 成功响应
func Success(ctx context.Context, w http.ResponseWriter, data interface{}) {
    httpx.OkJson(w, CommonResponse{
        Code:  200,
        Msg:   "ok",
        Data:  data,
        Trace: trace.TraceIDFromContext(ctx),
    })
}

// Error 失败响应（业务异常）
func Error(ctx context.Context, w http.ResponseWriter, err error) {
    code, msg := errorx.Parse(err)
    httpx.OkJson(w, CommonResponse{
        Code:  code,
        Msg:   msg,
        Data:  struct{}{},
        Trace: trace.TraceIDFromContext(ctx),
    })
}
```

---

## 8. 接口命名与路径

- RESTful 风格：`GET /user/{user_id}`、`POST /order/create`、`PUT /user/update`
- 路径全部 `kebab-case` 或 `snake_case`，禁 `camelCase`
- API 版本前缀：`/api/v1/...`
- 资源名复数（`/users`）或单数（`/user/info`）在项目内保持统一，不混用

---

## 9. 安全与鉴权

- 认证方式：`Authorization: Bearer <jwt_token>`
- Token 由前端 `sessionStorage` 存储，请求拦截器注入
- 敏感接口强制 HTTPS
- 写接口强制 CSRF Token（`X-XSRF-TOKEN` header）
- 涉及金额/变更的接口强制幂等（`Idempotency-Key` header）

---

## 10. 校验与契约测试

- 后端：请求 DTO 所有字段加 `validate` tag（`required`、`min`、`max`、`email` 等）
- 前端：基于 TS 类型做编译期检查，运行时用 AntD Form 校验
- 集成测试：前后端联调前，必须由后端生成 OpenAPI/Swagger 文档并由前端消费
- 契约变更：字段**禁止删除**，只能标 `deprecated`；字段类型**禁止变更**，只能新增字段
