# 数据库设计规范（MySQL / PostgreSQL + GORM）

> 本文件与 [general.md](../01-constitution/general.md) 和 [backend.md](./backend.md) 配合使用。
> 凡数据库相关设计，一律以本文件为准。

---

## 1. 绝对禁令（Hard Constraints）

1. **严禁外键**：不在 DDL 定义 `FOREIGN KEY`。关联完整性由 Logic 层事务维护
2. **严禁触发器、存储过程、视图**
3. **严禁物理删除**：必须使用 `delete_time` 软删除
4. **严禁自增 ID 作为业务主键**：必须 `BIGINT UNSIGNED` + Snowflake
5. **严禁金额使用 `FLOAT/DOUBLE/DECIMAL`**：必须 `BIGINT` 存"分"
6. **严禁字段可空**（除 `delete_time`）：必须 `NOT NULL + DEFAULT`
7. **严禁使用关键字**作为表名/字段名（`order`、`key`、`desc` 等）
8. **严禁拼音、中英文混合**命名
9. **严禁在数据库存储**大文件、Base64 图片、加密后大串
10. **严禁使用 VARCHAR** 存储状态/枚举（必须 `TINYINT`）

---

## 2. 命名规范

### 2.1 库/表

- 统一：小写英文 + 下划线（`snake_case`）
- 长度：≤ 32 字符
- 业务表：`业务_模块_表` → `user_account`、`order_pay_refund`
- 关联表：`表A_表B_rel` → `user_role_rel`
- 历史表：`表名_hist` → `order_main_hist`
- 临时表：`tmp_业务_日期` → `tmp_order_20260427`

### 2.2 字段

- 统一 `snake_case`（全链路直通 JSON）
- 含义清晰，禁止歧义缩写（`uid` → `user_id`）
- 必须有 `COMMENT`，说明含义、取值范围、枚举映射

### 2.3 索引

| 类型 | 命名 | 示例 |
|---|---|---|
| 唯一索引 | `uk_字段名` | `uk_user_phone` |
| 普通索引 | `idx_字段名` | `idx_order_create_time` |
| 联合索引 | `idx_字段1_字段2` | `idx_user_id_status` |

---

## 3. 字段类型字典（11 类，强制）

### 3.1 主键 ID

| 项 | 值 |
|---|---|
| 命名 | `id` |
| 类型 | `BIGINT UNSIGNED NOT NULL` |
| 默认值 | 无（由应用层 Snowflake 填充） |
| 约束 | 主键，每张表必须有 |
| 禁止 | `INT`、`AUTO_INCREMENT` 作业务主键、GUID |

### 3.2 外键/关联 ID

| 项 | 值 |
|---|---|
| 命名 | `关联表名_id`，如 `user_id`、`order_id`、`sku_id` |
| 类型 | `BIGINT UNSIGNED NOT NULL DEFAULT 0` |
| 禁止 | 字符串做关联键、非 `UNSIGNED` |

### 3.3 状态 / 枚举字段

| 项 | 值 |
|---|---|
| 命名 | `xxx_status` 或 `xxx_type` |
| 类型 | `TINYINT UNSIGNED NOT NULL DEFAULT 0` |
| 取值 | `0=未设置/占位`、`1=成功/启用/通过`、`2=失败/禁用/驳回`、`3+=业务扩展` |
| 示例 | `pay_status`、`order_type`、`audit_status` |
| 禁止 | `VARCHAR` 存储状态；`0` 作为业务含义值 |

### 3.4 布尔字段

| 项 | 值 |
|---|---|
| 命名 | `is_行为`，如 `is_deleted`、`is_vip`、`is_default` |
| 类型 | `TINYINT UNSIGNED NOT NULL DEFAULT 0` |
| 取值 | `0=未设置`、`1=是`、`2=否` |
| 禁止 | `CHAR/VARCHAR/字符串`、`BOOLEAN` 原生类型 |

> **重要**：为彻底规避 PATCH 场景"传 0 还是没传"的歧义，布尔字段统一用 `1=是 / 2=否`，`0` 仅作占位。

### 3.5 时间字段（审计必备）

| 字段 | 类型 | 语义 |
|---|---|---|
| `create_time` | `DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)` | 插入时写入 |
| `update_time` | `DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3)` | 每次更新自动刷新 |
| `delete_time` | `DATETIME(3) NULL DEFAULT NULL` | 软删除：`NULL`=未删，有值=已删 |

**强制**：所有业务表**必须**包含上述三个字段。

### 3.6 金额字段

| 项 | 值 |
|---|---|
| 命名 | `xxx_amount`、`xxx_price`、`xxx_fee` |
| 类型 | `BIGINT NOT NULL DEFAULT 0` |
| 单位 | 分（`1元 = 100`） |
| 禁止 | `FLOAT/DOUBLE/DECIMAL` |

### 3.7 比率/百分比

| 项 | 值 |
|---|---|
| 命名 | `xxx_rate` |
| 类型 | `INT NOT NULL DEFAULT 0` |
| 单位 | 万分之一（`100% = 10000`） |
| 示例 | `discount_rate = 8000` 表示 80% |

### 3.8 定长字符串

| 项 | 值 |
|---|---|
| 命名 | 语义化 |
| 类型 | `CHAR(N)` |
| 示例 | `phone CHAR(11)`、`id_card CHAR(18)`、`country_code CHAR(2)` |
| 禁止 | 用 `VARCHAR` 存定长 |

### 3.9 可变长字符串

| 项 | 值 |
|---|---|
| 命名 | `xxx_name`、`xxx_title`、`xxx_code` |
| 类型 | `VARCHAR(N)`，按需分配（32/64/128/256） |
| 约束 | `NOT NULL DEFAULT ''` |
| 禁止 | 滥用 `VARCHAR(255)`、存长文本 |

### 3.10 长文本

| 项 | 值 |
|---|---|
| 命名 | `xxx_content`、`xxx_desc`、`xxx_remark` |
| 类型 | `TEXT` / `MEDIUMTEXT` |
| 禁止 | 用 `VARCHAR` 存长文本、存富文本图片 Base64 |

### 3.11 IP / 地址

| 项 | 值 |
|---|---|
| 命名 | `login_ip`、`client_ip` |
| 类型 | `VARCHAR(45) NOT NULL DEFAULT ''`（兼容 IPv6） |

### 3.12 审计人字段

| 项 | 值 |
|---|---|
| 命名 | `create_user_id`、`update_user_id` |
| 类型 | `BIGINT UNSIGNED NOT NULL DEFAULT 0` |
| 约束 | **核心业务表必须包含** |

---

## 4. 标准建表模板

```sql
CREATE TABLE `user` (
  `id`              BIGINT UNSIGNED NOT NULL COMMENT 'Snowflake 主键',
  `user_name`       VARCHAR(64)     NOT NULL DEFAULT '' COMMENT '用户名',
  `phone`           CHAR(11)        NOT NULL DEFAULT '' COMMENT '手机号',
  `password`        VARCHAR(128)    NOT NULL DEFAULT '' COMMENT 'bcrypt 哈希',
  `user_status`     TINYINT UNSIGNED NOT NULL DEFAULT 0 COMMENT '0=未设置 1=启用 2=禁用',
  `is_vip`          TINYINT UNSIGNED NOT NULL DEFAULT 0 COMMENT '0=未设置 1=是 2=否',
  `balance`         BIGINT          NOT NULL DEFAULT 0 COMMENT '余额（分）',
  `last_login_ip`   VARCHAR(45)     NOT NULL DEFAULT '' COMMENT '最近登录 IP',
  `create_user_id`  BIGINT UNSIGNED NOT NULL DEFAULT 0 COMMENT '创建人',
  `update_user_id`  BIGINT UNSIGNED NOT NULL DEFAULT 0 COMMENT '更新人',
  `create_time`     DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3) COMMENT '创建时间',
  `update_time`     DATETIME(3)     NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3) COMMENT '更新时间',
  `delete_time`     DATETIME(3)     NULL DEFAULT NULL COMMENT '软删除时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_phone` (`phone`),
  KEY `idx_user_status` (`user_status`),
  KEY `idx_delete_time` (`delete_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='用户主表';
```

---

## 5. 索引规范

- 单表索引总数 **≤ 5** 个
- 联合索引字段数 **≤ 5** 个
- 遵循最左前缀原则：`(a, b, c)` 可用于 `a`、`(a, b)`、`(a, b, c)`
- 低基数字段（`status`、`gender`）**慎用**独立索引（可进联合索引）
- 严禁冗余索引（如有 `idx_a_b` 就不再建 `idx_a`）
- 软删除字段 `delete_time` **必须**建索引

---

## 6. GORM 模型映射

```go
package model

import "gorm.io/gorm"

// BaseModel 所有业务模型必须嵌入
type BaseModel struct {
    ID         int64          `gorm:"column:id;primaryKey"      json:"id,string"`
    CreateTime Time           `gorm:"column:create_time"        json:"create_time"`
    UpdateTime Time           `gorm:"column:update_time"        json:"update_time"`
    DeleteTime gorm.DeletedAt `gorm:"column:delete_time;index"  json:"-"`
}

// User 用户主表
type User struct {
    BaseModel
    UserName   string `gorm:"column:user_name;size:64;not null;default:''"   json:"user_name"`
    Phone      string `gorm:"column:phone;size:11;not null;default:''"       json:"phone"`
    Password   string `gorm:"column:password;size:128;not null;default:''"   json:"-"`
    UserStatus int8   `gorm:"column:user_status;not null;default:0"          json:"user_status"`
    IsVip      int8   `gorm:"column:is_vip;not null;default:0"               json:"is_vip"`
    Balance    int64  `gorm:"column:balance;not null;default:0"              json:"balance"`
}

func (User) TableName() string { return "user" }
```

**强制**：
- 嵌入 `BaseModel`（含软删除 `gorm.DeletedAt`）
- 定义 `TableName() string`
- `ID` 标 `json:"id,string"`（JS 精度）
- 敏感字段（password）标 `json:"-"`

---

## 7. 关联完整性（应用层维护）

### 7.1 禁止 DDL 外键，改用应用层事务

```go
// 级联删除示例：先删从表，再删主表
return db.Transaction(func(tx *gorm.DB) error {
    if err := tx.Where("user_id = ?", userID).Delete(&model.Order{}).Error; err != nil {
        return err
    }
    return tx.Delete(&model.User{}, userID).Error
})
```

### 7.2 强制约束

- 事务中**严禁**调用外部 HTTP/RPC/MQ（会阻塞连接池）
- 事务执行时间 **≤ 3s**
- 跨表一致性必须通过事务或消息补偿

---

## 8. 缓存 Key 规范（强制）

### 8.1 全局格式

```
项目缩写 : 业务域 : 模块 : 数据类型 : 唯一标识
```

- 分隔符：英文冒号 `:`
- 必须带项目前缀，禁止裸 Key
- 所有 Key **必须**定义在 `common/constant/cache_key.go`，禁止硬编码

### 8.2 按类型分类

| 类型 | 格式 | 示例 | 常量名 |
|---|---|---|---|
| 对象详情 | `proj:biz:mod:info:{id}` | `proj:user:account:info:1001` | `CACHE_USER_ACCOUNT_INFO` |
| 列表/分页 | `proj:biz:mod:list:{query}` | `proj:order:main:list:unpay_10` | `CACHE_ORDER_MAIN_LIST` |
| 计数 | `proj:biz:mod:count:{cond}` | `proj:user:msg:count:unread` | `CACHE_USER_MSG_UNREAD_COUNT` |
| 分布式锁 | `proj:biz:mod:lock:{key}` | `proj:goods:stock:lock:1001` | `CACHE_GOODS_STOCK_LOCK` |
| 防重/令牌 | `proj:biz:mod:token:{id}` | `proj:order:pay:token:2025001` | `CACHE_ORDER_PAY_TOKEN` |
| 配置/字典 | `proj:sys:config:dict:{type}` | `proj:sys:dict:order_status` | `CACHE_SYS_DICT_ORDER_STATUS` |
| 验证码 | `proj:biz:mod:captcha:{code}` | `proj:user:login:captcha:xxx` | `CACHE_USER_LOGIN_CAPTCHA` |

### 8.3 常量与 TTL 绑定

```go
// common/constant/cache_key.go
package constant

import "time"

const (
    CacheUserAccountInfoKey = "proj:user:account:info:%d"
    CacheUserAccountInfoTTL = 10 * time.Minute

    CacheOrderPayTokenKey = "proj:order:pay:token:%s"
    CacheOrderPayTokenTTL = 5 * time.Minute

    CacheGoodsStockLockKey = "proj:goods:stock:lock:%d"
    CacheGoodsStockLockTTL = 10 * time.Second
)
```

**禁止**：代码中直接拼接 Key 字符串、不设 TTL、TTL 与 Key 分离定义。

---

## 9. 迁移与 DDL 管理

- 所有 DDL 存放 `sql/` 目录，按时间戳命名：`20260427_001_create_user.sql`
- 严禁生产环境手动改表，必须走迁移脚本
- 重要变更前必须在预发环境验证
- 大表（≥ 1000 万行）变更必须用 pt-osc / gh-ost 在线工具

---

## 10. 代码评审清单

- [ ] 表/字段命名符合 `snake_case`，无关键字、无拼音
- [ ] 所有字段 `NOT NULL + DEFAULT`（除 `delete_time`）
- [ ] 含 `id`（Snowflake）、`create_time`、`update_time`、`delete_time`
- [ ] 金额字段 `BIGINT` 存分，非 `DECIMAL/FLOAT`
- [ ] 状态字段 `TINYINT`，`0=未设置 1=成功 2=失败`
- [ ] 无外键、无触发器、无存储过程
- [ ] 索引数量 ≤ 5，命名 `uk_` / `idx_`
- [ ] 字符集 `utf8mb4`，排序规则 `utf8mb4_unicode_ci`
- [ ] 字段 `COMMENT` 齐全，含枚举映射
- [ ] GORM 模型嵌入 `BaseModel`、定义 `TableName()`
- [ ] 敏感字段（密码）标 `json:"-"`
- [ ] 缓存 Key 通过常量定义，TTL 绑定
