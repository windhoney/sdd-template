# 前端开发规范（React + TypeScript）

> 本文件与 [general.md](../01-constitution/general.md) 和 [api-contract.md](./api-contract.md) 配合使用。
> AI 生成前端代码时必须严格遵守本文件的目录结构、组件分层、拦截器、样式规范。

---

## 1. 技术栈与版本锁定

| 类别 | 技术 | 版本 | 说明 |
|---|---|---|---|
| 框架 | React | 18+ | 函数式组件 + Hooks |
| 语言 | TypeScript | 5+ | 严格模式，禁 `any` |
| 构建 | Vite | 5+ | 默认构建工具 |
| UI 库 | Ant Design | 5+ | 企业级组件 |
| 图标 | @ant-design/icons | 5+ | 与 AntD 配套 |
| HTTP | Axios | 1+ | 统一拦截器封装 |
| 样式 | Less | - | 预处理器 + BEM 命名 |
| 路由 | React Router DOM | 6+ | `createBrowserRouter` |
| Cookie | js-cookie | 3+ | Cookie 操作 |
| 工具库 | Lodash | 4.17+ | 按需引入 |
| XSS 清理 | DOMPurify | 3+ | 渲染 HTML 必用 |
| SEO | react-helmet-async | 1+ | 文档头管理 |

**禁止引入** 未列入此表的库，如需新增先走评审。

---

## 2. TypeScript 严格模式（强制）

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUncheckedIndexedAccess": true,
    "noFallthroughCasesInSwitch": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "jsx": "react-jsx",
    "moduleResolution": "bundler",
    "esModuleInterop": true
  }
}
```

**禁止**：
- 使用 `any`（必要时用 `unknown` + 类型守卫）
- `// @ts-ignore` / `// @ts-nocheck`（必要时用 `@ts-expect-error` 并写理由）
- 隐式 any（函数参数必须标类型）

**必须**：
- API 响应使用泛型 `ApiResponse<T>`
- 组件 Props 定义 `interface XxxProps`
- 枚举状态用字面量联合 `0 | 1 | 2` 或 TS `enum`

---

## 3. 强制目录结构

```
src/
├── api/                      # API 层
│   ├── types/                # 接口类型定义
│   │   ├── user.ts
│   │   ├── order.ts
│   │   └── common.ts
│   ├── user.ts               # 用户模块 API
│   ├── order.ts              # 订单模块 API
│   └── index.ts              # 统一导出
│
├── components/               # 公共组件
│   ├── ui/                   # 基础 UI（Button/Input/Card）
│   ├── Layout/               # 布局组件（Header/Footer/Sidebar）
│   │   ├── Header/
│   │   ├── Footer/
│   │   └── MainLayout/       # 全局统一框架，所有页面必须包裹
│   └── business/             # 业务组件（ResumeForm/OrderTable）
│
├── containers/               # 页面容器
│   ├── home/
│   ├── login/
│   └── user/
│       ├── components/       # 页面级组件
│       ├── hooks/            # 页面级 Hook
│       └── index.tsx
│
├── hooks/                    # 全局自定义 Hook
│   ├── useAuth.ts
│   └── useMediaQuery.ts
│
├── store/                    # 状态管理
│   ├── user.ts
│   └── index.ts
│
├── router/                   # 路由配置
│   ├── modules/
│   ├── AuthGuard.tsx
│   └── index.tsx
│
├── styles/                   # 全局样式
│   ├── variables.less        # 颜色、间距、圆角变量
│   ├── theme.less            # AntD 主题覆盖
│   ├── mixins.less           # 通用 mixin
│   └── global.less           # 全局重置
│
├── utils/                    # 工具函数
│   ├── request.ts            # Axios 封装（唯一）
│   ├── auth.ts               # Token 读写
│   ├── storage.ts            # 存储封装
│   └── format.ts             # 格式化（日期、金额）
│
├── config/                   # 配置
│   ├── env.ts
│   ├── constants.ts          # 全局常量
│   └── errno.ts              # 错误码字典（与后端同步）
│
├── assets/                   # 静态资源
│   ├── images/
│   ├── icons/
│   └── fonts/
│
├── i18n/                     # 国际化（可选）
│   └── locales/
│
├── App.tsx
└── main.tsx
```

**关键约束**：
- Axios 封装**只能**有一份（`utils/request.ts`），禁止业务层直接 `import axios`
- 所有接口**必须**通过 `api/` 层调用，页面/组件严禁直接 `fetch`
- 布局组件（Header/Footer）**必须**复用 `components/Layout/`，**禁止**每个页面自写底部（正面解决"企业网站页面底部不一致"问题）

---

## 4. 组件分层与设计原则

### 4.1 四类组件

| 类别 | 位置 | 职责 | 示例 |
|---|---|---|---|
| 基础 UI | `components/ui/` | 纯展示，无业务 | `Button`、`Input`、`Card` |
| 布局 | `components/Layout/` | 页面框架，全局统一 | `Header`、`Footer`、`MainLayout` |
| 业务 | `components/business/` | 结合业务数据 | `UserCard`、`OrderTable` |
| 页面 | `containers/` | 完整页面容器 | `Login`、`UserDashboard` |

### 4.2 设计原则

- **单一职责**：一个组件只做一件事
- **行数限制**：单个组件文件 **≤ 300 行**，超出必须拆分
- **函数行数**：单个函数 **≤ 50 行**
- **Props 类型**：必须 `interface`，禁 `any`
- **逻辑抽离**：复杂逻辑抽 `useXxx` 自定义 Hook

### 4.3 组件拆分示例

```
components/Header/
├── index.tsx              # 主组件（< 200 行）
├── Header.less            # 样式
├── HeaderLogo.tsx         # 子组件
├── HeaderNav.tsx          # 子组件
├── HeaderUserMenu.tsx     # 子组件
└── types.ts               # 类型定义
```

### 4.4 函数式组件标准写法

```typescript
/**
 * 头部导航组件
 * @author zhanghw
 * @date   2026-04-27
 */
interface HeaderProps {
  /** 布局变体：default=完整 simple=简化 */
  variant?: 'default' | 'simple';
  /** 退出登录回调 */
  onLogout?: () => void;
}

const Header: React.FC<HeaderProps> = ({ variant = 'default', onLogout }) => {
  const [active, setActive] = useState<string>('');

  return (
    <header className={`header header--${variant}`}>
      {/* ... */}
    </header>
  );
};

export default Header;
```

---

## 5. Axios 完整封装（唯一事实源）

### 5.1 `utils/request.ts`

```typescript
import axios, { AxiosRequestConfig, AxiosResponse } from 'axios';
import { message } from 'antd';
import Cookies from 'js-cookie';

/** 统一响应结构（与后端 api-contract.md 对齐） */
export interface ApiResponse<T = unknown> {
  code: number;
  msg: string;
  data: T;
  trace: string;
}

const service = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 10000,
  withCredentials: true,
  xsrfCookieName: 'XSRF-TOKEN',
  xsrfHeaderName: 'X-XSRF-TOKEN',
});

/* ----- 请求拦截器 ----- */
service.interceptors.request.use(
  (config) => {
    const token = sessionStorage.getItem('access_token') || Cookies.get('access_token');
    if (token && config.headers) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

/* ----- 响应拦截器 ----- */
service.interceptors.response.use(
  (response: AxiosResponse<ApiResponse>) => {
    const res = response.data;

    // 成功
    if (res.code === 200) {
      return res as unknown as AxiosResponse;
    }

    // 登录态失效
    if (res.code === 10401) {
      message.error('登录已过期，请重新登录');
      const redirect = encodeURIComponent(location.pathname + location.search);
      window.location.href = `/login?redirect=${redirect}`;
      return Promise.reject(res);
    }

    // 其他业务错误，统一弹窗
    message.error(res.msg || '请求失败');
    return Promise.reject(res);
  },
  (error) => {
    // 网络/HTTP 异常
    if (error.response) {
      const status = error.response.status;
      const map: Record<number, string> = {
        401: '请先登录',
        403: '无权访问',
        404: '请求的资源不存在',
        429: '请求过于频繁',
        500: '服务器错误，请稍后重试',
        502: '网关异常',
        503: '服务不可用',
      };
      message.error(map[status] || '请求失败，请稍后重试');
    } else {
      message.error('网络连接异常，请稍后再试');
    }
    return Promise.reject(error.response?.data || null);
  }
);

export default function request<T = unknown>(config: AxiosRequestConfig): Promise<ApiResponse<T>> {
  return service(config) as unknown as Promise<ApiResponse<T>>;
}
```

### 5.2 API 模块标准写法

```typescript
// src/api/user.ts
import request from '@/utils/request';
import type { UserInfo, LoginReq, LoginResp } from './types/user';

/**
 * 用户登录
 * @param data 登录表单
 * @returns   登录响应（含 token）
 */
export function login(data: LoginReq) {
  return request<LoginResp>({ url: '/user/login', method: 'post', data });
}

/**
 * 获取用户信息
 * @param user_id 用户 ID
 */
export function getUserInfo(user_id: string) {
  return request<UserInfo>({ url: '/user/info', method: 'get', params: { user_id } });
}
```

### 5.3 类型定义

```typescript
// src/api/types/user.ts

/** 登录请求 */
export interface LoginReq {
  /** 用户名/手机号 */
  user_name: string;
  /** 密码（前端不存储） */
  password: string;
}

/** 登录响应 */
export interface LoginResp {
  token: string;
  token_type: string;
  user: UserInfo;
}

/** 用户信息 */
export interface UserInfo {
  /** 用户 ID（Snowflake string） */
  user_id: string;
  user_name: string;
  phone: string;
  /** 0=未设置 1=启用 2=禁用 */
  user_status: 0 | 1 | 2;
  create_time: string;
}
```

---

## 6. 样式规范（Less + BEM）

### 6.1 变量集（必须在 `styles/variables.less` 定义）

```less
// 品牌色
@primary-color: #2F86FF;
@primary-color-bg: #f2f9ff;
@success-color: #69D500;
@warning-color: #FF9023;
@error-color: #CD1918;

// 文字
@text-color: #333;
@text-color-secondary: #999;
@text-color-disabled: #ccc;

// 背景/边框
@bg-color: #fff;
@border-color: #e8e8e8;

// 间距
@spacing-xs: 4px;
@spacing-sm: 8px;
@spacing-md: 16px;
@spacing-lg: 24px;
@spacing-xl: 32px;
@spacing-xxl: 48px;

// 圆角
@border-radius-sm: 2px;
@border-radius-base: 4px;
@border-radius-lg: 8px;

// 断点
@screen-xs: 480px;
@screen-sm: 640px;
@screen-md: 768px;
@screen-lg: 1024px;
@screen-xl: 1280px;
@screen-xxl: 1536px;

// 层级
@z-header: 1000;
@z-modal: 2000;
@z-message: 3000;
```

### 6.2 BEM 命名规范（强制）

```less
// 语法：.block__element--modifier
.card {
  padding: @spacing-lg;

  &__title {
    font-size: 18px;
    font-weight: 600;
  }

  &__content {
    margin-top: @spacing-md;
  }

  &--primary {
    background: @primary-color;
    color: #fff;
  }
}
```

**禁止**：
- 深度嵌套 > 3 层
- 使用魔法数（必须引用变量）
- 全局样式覆盖 AntD 类名不加限定作用域
- 行内样式（`style={{ ... }}`）除非动态计算

### 6.3 响应式

```less
.container {
  padding: 0 @spacing-md;

  @media (min-width: @screen-md) { padding: 0 @spacing-lg; }
  @media (min-width: @screen-lg) { max-width: 1024px; margin: 0 auto; }
  @media (min-width: @screen-xl) { max-width: 1280px; }
}
```

---

## 7. 状态管理决策表

| 场景 | 推荐方案 |
|---|---|
| 简单全局状态（用户信息、主题） | React Context + `useReducer` |
| 复杂全局状态（多模块、跨页面） | Zustand |
| 超大规模企业应用 | Redux Toolkit |
| 表单状态 | Ant Design Form / React Hook Form |
| URL 状态（筛选、分页） | React Router `useSearchParams` |
| 服务端数据缓存 | React Query / SWR |

**禁止**：
- 用 Context 管理高频更新的数据（会引发全局重渲染）
- 在多个地方维护同一份状态

---

## 8. 路由管理

### 8.1 路由配置（懒加载 + 守卫）

```typescript
// src/router/index.tsx
import { lazy, Suspense } from 'react';
import { createBrowserRouter, RouterProvider } from 'react-router-dom';
import AuthGuard from './AuthGuard';
import Loading from '@/components/ui/Loading';

const Home = lazy(() => import('@/containers/home'));
const Login = lazy(() => import('@/containers/login'));
const UserDashboard = lazy(() => import('@/containers/user'));

const router = createBrowserRouter([
  { path: '/', element: <Suspense fallback={<Loading />}><Home /></Suspense> },
  { path: '/login', element: <Suspense fallback={<Loading />}><Login /></Suspense> },
  {
    path: '/user/*',
    element: <AuthGuard><Suspense fallback={<Loading />}><UserDashboard /></Suspense></AuthGuard>,
  },
]);

export default function AppRouter() { return <RouterProvider router={router} />; }
```

### 8.2 路由常量（禁止硬编码）

```typescript
// src/config/constants.ts
export const ROUTES = {
  HOME: '/',
  LOGIN: '/login',
  USER_DASHBOARD: '/user/dashboard',
  USER_PROFILE: '/user/profile',
} as const;
```

---

## 9. 性能优化

### 9.1 代码分割

- 路由级：`React.lazy` + `Suspense`
- 大组件：动态 `import()`

### 9.2 渲染优化

```typescript
// ✅ 子组件使用 memo
const MenuItem = React.memo<MenuItemProps>(({ label, active }) => (
  <li className={active ? 'active' : ''}>{label}</li>
));

// ✅ 计算缓存
const filtered = useMemo(() => items.filter((i) => i.status === 1), [items]);

// ✅ 回调缓存
const handleClick = useCallback(() => doSomething(id), [id]);
```

### 9.3 列表 key

- **必须**使用稳定唯一 id（`user.user_id`）
- **禁止**用数组 index 作为 key

### 9.4 图片

- 优先 WebP
- `<img loading="lazy" />`
- 大图用 `<picture>` + `srcset`

---

## 10. 安全规范

### 10.1 Token 存储

```typescript
// ✅ sessionStorage（标签页关闭即清）
sessionStorage.setItem('access_token', token);

// ❌ 严禁 localStorage（长期暴露于 XSS）
localStorage.setItem('access_token', token);
```

### 10.2 XSS 防护

```typescript
import DOMPurify from 'dompurify';

const RichContent: React.FC<{ html: string }> = ({ html }) => (
  <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />
);
```

**严禁**：未经 `DOMPurify` 处理的 `dangerouslySetInnerHTML`。

### 10.3 密码处理

- 前端**禁止**存储明文密码
- 登录成功后立即清空表单 `password` 字段
- 密码强度校验（长度 ≥ 8、含大小写+数字+特殊字符）

### 10.4 CSRF

- Axios 默认已配置 `xsrfCookieName` / `xsrfHeaderName`
- 写接口必须携带 `X-XSRF-TOKEN`

---

## 11. 命名规范

| 对象 | 规则 | 示例 |
|---|---|---|
| 组件文件 | `PascalCase.tsx` | `Header.tsx`、`UserCard.tsx` |
| 工具/Hook 文件 | `kebab-case.ts` | `use-auth.ts`、`format-date.ts` |
| 样式文件 | 与组件同名 | `Header.less` |
| 常量文件 | `kebab-case.ts` | `constants.ts`、`errno.ts` |
| 组件名 | `PascalCase` | `UserMenu` |
| Hook 名 | `use` 前缀 + `camelCase` | `useAuth`、`useMediaQuery` |
| 变量/函数 | `camelCase` | `userInfo`、`handleSubmit` |
| 常量 | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| 事件处理 | `handle` 前缀 | `handleClick`、`handleChange` |
| 布尔值 | `is/has/can` 前缀 | `isActive`、`hasPermission` |
| TS 接口 | `PascalCase`（可 `I` 前缀） | `User`、`IUserService` |

---

## 12. 企业级布局统一约束

**痛点**：每个页面的 Header/Footer 各写各的，导致样式/内容不一致。

**强制方案**：
- 所有页面**必须**通过 `components/Layout/MainLayout` 包裹
- Header/Footer 维护唯一一份，页面组件只负责内容区
- 若需差异化（如登录页不要 Header），在 `Layout` 通过 `variant` prop 控制

```typescript
// components/Layout/MainLayout/index.tsx
interface MainLayoutProps {
  variant?: 'default' | 'minimal' | 'simple';
  children: React.ReactNode;
}

const MainLayout: React.FC<MainLayoutProps> = ({ variant = 'default', children }) => (
  <div className="main-layout">
    {variant !== 'minimal' && <Header variant={variant} />}
    <main className="main-layout__content">{children}</main>
    {variant !== 'minimal' && <Footer />}
  </div>
);
```

---

## 13. 代码评审清单

- [ ] TS 严格模式，无 `any`
- [ ] API 通过 `api/` 层，无直接 `fetch`/`axios`
- [ ] 使用全局 Axios 封装，响应码 `code=200` 判定
- [ ] 组件 ≤ 300 行，函数 ≤ 50 行
- [ ] Props 定义完整 `interface`
- [ ] Less 使用全局变量，BEM 命名，嵌套 ≤ 3 层
- [ ] 路由懒加载 + AuthGuard
- [ ] 列表 key 用稳定 id
- [ ] Token 存 `sessionStorage`
- [ ] 富文本用 `DOMPurify`
- [ ] 所有页面包裹 `MainLayout`（Header/Footer 统一）
- [ ] 注释覆盖率达标（见 comment-standard.md）
