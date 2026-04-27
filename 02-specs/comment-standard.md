# 注释规范（Comment Standard · 多语言通用）

> 本文件是所有语言/所有层代码**注释的单一事实源**，由 [backend.md](./backend.md)、[frontend.md](./frontend.md)、[general.md](../01-constitution/general.md) 共同引用。
> 代码评审时，注释不达标一律驳回。

---

## 1. 定量覆盖指标（Hard Metrics）

| 对象 | 覆盖率要求 |
|---|---|
| 类 / 接口 / 枚举 / 公共组件 | **100%** |
| 对外接口、公共函数/方法 | **100%** |
| 核心业务逻辑、复杂算法、临界代码 | **100%** |
| DTO / VO / Entity / Bean / TS Interface 字段 | **100%** |
| 私有函数/方法 | 可简化，但**关键逻辑、特殊处理、魔法数、业务假设**必须标注 |

---

## 2. 强制注释内容

### 2.1 类 / 组件 / 接口

必须包含：
- **核心功能说明**：业务职责、使用场景、适用范围
- **`@author 姓名`**（必填）
- **`@date YYYY-MM-DD`**（必填，首次创建日期）
- **版本变更记录**：重大修改、迭代说明（可选，重大重构时补充）

### 2.2 函数 / 方法

必须包含：
- **功能描述**：一句话精准说明用途，禁止模糊表述（如"处理业务"）
- **`@param 参数名 含义 + 约束条件 + 取值范围`**（每个参数一行）
- **`@return 返回数据 + 格式 + 含义`**
- **`@throws` / `@error`**：可能触发的异常类型、场景
- **特殊备注**：复杂逻辑、边界条件、注意事项、关联依赖

### 2.3 字段 / 变量 / 常量

必须包含：
- 核心含义、业务用途
- 取值范围、单位、**枚举映射**（例：`1=启用 2=禁用`）
- 约束条件、默认值、特殊说明

---

## 3. 多语言格式

### 3.1 Go 注释格式（godoc 规范）

```go
// UserLogic 处理用户相关业务逻辑
// @author zhanghw
// @date   2026-04-27
type UserLogic struct {
    ctx    context.Context
    svcCtx *svc.ServiceContext
}

// GetByID 按主键查询用户
//
// @param  ctx    请求上下文（携带 traceId）
// @param  userID Snowflake 用户 ID，必须 > 0
// @return *User  用户信息，软删除记录返回 ErrUserNotFound
// @return error  errorx.CodeError，调用方按 Code 分流
//
// 注：本方法命中 Redis 缓存，未命中时回源 DB 并回填，TTL 10 分钟
func (l *UserLogic) GetByID(ctx context.Context, userID int64) (*User, error) {
    // ...
}

// MaxRetryCount 最大重试次数（网络类异常）
const MaxRetryCount = 3
```

**要点**：
- 包/结构体/公开函数注释首词为标识符名（godoc 规范）
- 使用 `//` 单行注释
- 关键业务逻辑补充行内注释解释**"为什么"**而非"是什么"

### 3.2 TypeScript / React 注释格式（JSDoc / TSDoc）

```typescript
/**
 * 用户信息
 * @description 登录成功后后端返回的用户基础数据
 */
interface User {
  /** 用户 ID（Snowflake，JSON 传字符串避免精度丢失） */
  user_id: string;
  /** 用户名 */
  user_name: string;
  /** 用户状态：0=未设置 1=启用 2=禁用 */
  user_status: 0 | 1 | 2;
}

/**
 * 用户信息卡片
 * @author zhanghw
 * @date   2026-04-27
 */
interface UserCardProps {
  /** 用户信息（来自接口 /user/info） */
  user: User;
  /** 点击卡片回调 */
  onClick?: (id: string) => void;
}

const UserCard: React.FC<UserCardProps> = ({ user, onClick }) => {
  // ...
};

/**
 * 格式化金额（分 → 元，保留 2 位小数）
 * @param  amount 金额（分）
 * @return 格式化字符串，如 `¥123.45`
 */
export function formatAmount(amount: number): string {
  return `¥${(amount / 100).toFixed(2)}`;
}
```

**要点**：
- 组件/类/接口使用 `/** */` JSDoc 块注释
- 方法/变量/行内使用 `//` 或 `/** */`
- TS 类型定义每字段**必须**有 `/** */` 说明
- 枚举值映射必须写明（`0=未设置 1=启用 2=禁用`）

### 3.3 Less / CSS 注释

```less
/* ==========================================================================
   卡片组件
   ========================================================================== */

.card {
  padding: @spacing-lg;

  &__title {
    font-size: 18px;
  }
}

/* 主题变体：优先级 */
.card--primary {
  background: @primary-color;
}
```

### 3.4 SQL 注释

```sql
-- 用户主表：存储所有注册用户的基础信息
CREATE TABLE `user` (
  `id` BIGINT UNSIGNED NOT NULL COMMENT 'Snowflake 主键',
  `user_status` TINYINT UNSIGNED NOT NULL DEFAULT 0 COMMENT '0=未设置 1=启用 2=禁用',
  -- ...
);
```

**要点**：字段 `COMMENT` 必填，含枚举映射。

---

## 4. 禁止项（Anti-Patterns）

- ❌ 无意义注释（`// 循环逻辑`、`// 获取数据`、`// TODO`）
- ❌ 注释与代码不一致（**改码必须同步改注释**）
- ❌ 拼音注释（`// huoqu yonghu xinxi`）
- ❌ 口语化注释（`// 这里很奇怪不知道为什么，先这样`）
- ❌ 冗余重复注释（`// 用户 ID` 放在 `userID` 后面）
- ❌ 注释屏蔽代码（废弃代码**必须删除**，不得以注释留存）
- ❌ `TODO` / `FIXME` 无责任人 / 无日期
- ❌ 注释堆砌版权声明、个人心情

---

## 5. TODO / FIXME 规范

格式：`// TODO(@责任人 日期): 待办事项描述`

```go
// TODO(@zhanghw 2026-04-27): 当前使用内存锁，下一版改为 Redis 分布式锁
// FIXME(@zhanghw 2026-04-27): 高并发下有竞态，需验证压测
```

**强制**：
- 必须带责任人（`@name`）
- 必须带提出日期
- 必须描述清楚待办事项
- 超过 30 天未处理的 TODO 视为违规，必须清理或转需求

---

## 6. 注释密度建议

| 代码类型 | 注释密度 |
|---|---|
| 纯技术工具类、框架胶水 | 仅公开函数必注释 |
| 业务逻辑代码 | 复杂分支、边界条件必注释"为什么" |
| 算法/状态机 | 每个步骤/状态必注释 |
| 对外 API | 完整 JSDoc/godoc，含参数/返回/异常 |

**原则**：注释说明 **WHY（为什么这么做）**，不重复 **WHAT（代码本身已经说明的事）**。

---

## 7. 落地管控

### 7.1 代码评审

- 注释缺失 → 直接驳回
- 注释与代码不一致 → 直接驳回
- 发现 TODO 无责任人/无日期 → 直接驳回

### 7.2 自查清单（交付前）

- [ ] 所有类/接口/组件含 `@author` `@date`
- [ ] 所有公开函数含 `@param` `@return` `@throws`
- [ ] 所有 DTO/VO/Interface 字段含单行注释
- [ ] 枚举字段注释含完整映射（`0=未设置 1=启用 2=禁用`）
- [ ] 无拼音/口语化/无意义注释
- [ ] 无被注释屏蔽的代码
- [ ] 所有 TODO/FIXME 格式合规

### 7.3 工具辅助

- Go：`golint`、`revive` 检测导出符号注释
- TS：ESLint `jsdoc/require-jsdoc` 规则
- CI 流水线应集成注释覆盖率检测，不达标阻断合并
