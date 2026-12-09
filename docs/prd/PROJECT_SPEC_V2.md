# 辰光Agent平台 — RBAC 模块需求说明书（PRD V2）

> 本文档是在 `docs/PROJECT_SPEC.md`（V1）基础上，针对 **RBAC（基于角色的访问控制）模块** 编写的 V2 版产品需求文档。
> 覆盖两块能力：**认证（登录）** 与 **授权（菜单过滤 + 按钮级控制）**。
> 本文档是后续开发、评审与验收的依据。

---

## 0. 文档信息

| 项 | 内容 |
|---|---|
| 文档名称 | 辰光Agent平台 RBAC 模块需求说明书（V2） |
| 版本 | V2.0 |
| 状态 | 待评审 |
| 依据 | `docs/PROJECT_SPEC.md`（V1） |
| 关联模块 | `auth` / `captcha` / `user` / `role` / `permission`（后端）；`Login` / `DashboardLayout` / `AuthGuard` / `services/auth`（前端） |

---

## 1. 需求背景与目标

### 1.1 背景

辰光Agent平台已具备基础 RBAC 能力，但存在明显缺口：

- **认证侧**：账号 + 密码 + 验证码登录已实现（JWT + Redis 验证码 + bcrypt），基本可用。
- **授权侧**：目前是空白。左侧菜单为前端硬编码、对所有登录用户一视同仁；页面按钮无任何权限控制；后端接口仅校验"是否登录"，未做任何"需要什么权限"的校验。

即：**当前任何登录用户都能看到全部菜单、操作全部按钮、调用全部接口**。这不符合"基于角色的访问控制"的定位。

### 1.2 目标

1. **认证**：账号 + 密码 + 验证码登录，登录成功后返回用户身份 + 角色 + 权限码集合，供前端做授权。
2. **授权——菜单过滤**：左侧导航菜单根据当前用户权限动态显示/隐藏。
3. **授权——按钮级控制**：页面内操作按钮根据当前用户权限动态显示/隐藏（或禁用）。
4. **授权——后端兜底**：系统管理类写接口在后端强制校验权限，前端隐藏只是体验、后端校验才是安全底线。

### 1.3 成功标准

- 不同角色登录后，看到/看不到的菜单与按钮符合其角色配置。
- 超管（`is_superuser`）始终拥有全部权限，不受过滤影响。
- 未授权用户即使绕过前端直接调用受保护接口，后端也会拒绝。

---

## 2. 范围

### 2.1 本次范围（In Scope）

| 模块 | 内容 |
|---|---|
| 权限模型 | `permissions` 表新增 `type` 字段（`menu` / `button` / `api`） |
| 认证 | 登录返回体扩展为「token + 用户信息 + 角色 + 权限码」 |
| 授权-菜单 | 前端菜单挂权限码，按用户权限码过滤 |
| 授权-按钮 | 前端 `usePermission()` + `<Permission>` 组件 |
| 授权-后端 | `require_permission(code)` 依赖，挂系统管理写接口 |
| 权限数据 | 预置菜单权限 + 按钮权限的种子数据 |

### 2.2 本次范围外（Out of Scope）

- 多租户、组织/部门级数据隔离。
- 后端动态菜单表 + 菜单树下发接口（菜单定义保留在前端，见 4.2）。
- SSO / OAuth2 / 第三方登录、MFA、找回密码、登录日志审计。
- 业务模块（Agent/模型/Prompt/知识库/工具/对话/统计）的完整后端实现——不在 RBAC 范围内。

---

## 3. 现状与差距分析

| 能力 | 现状（V1） | 差距 | V2 动作 |
|---|---|---|---|
| 登录 | `POST /api/v1/auth/login`，验证码→bcrypt→JWT(30min) | 登录返回体只有 token，前端拿不到用户角色与权限 | 扩展返回体 |
| 验证码 | `GET /api/v1/captcha`（Redis，5min） | 无 | 维持 |
| 用户/角色/权限 CRUD | 已实现，含分配角色/分配权限 | 权限无类型区分 | 加 `type` 字段 |
| 菜单过滤 | 前端硬编码，全量展示 | 无按权限过滤 | 前端按权限码过滤 |
| 按钮控制 | 无 | 按钮全量展示 | `usePermission` + `<Permission>` |
| 后端接口鉴权 | 仅 `get_current_user`（校验登录） | 无权限校验 | 新增 `require_permission` |
| 超管 | `User.is_superuser` 字段已存在 | 前端/后端均未使用 | 超管跳过一切过滤 |

---

## 4. 总体设计

### 4.1 权限模型

`permissions` 表新增 `type` 字段：

| 字段 | 类型 | 取值 | 说明 |
|---|---|---|---|
| `type` | String | `menu` / `button` / `api` | 权限类型 |

- `menu`：菜单权限，控制左侧菜单项是否可见。
- `button`：按钮权限，控制页面内操作按钮是否可见。
- `api`：接口权限，预留；V2 后端兜底复用 `button` 类型权限码（见 4.5）。

### 4.2 权限码规范（code 约定）

| 类型 | 规范 | 示例 |
|---|---|---|
| 菜单 | `menu:<模块>` / `menu:<模块>:<子模块>` | `menu:agent`、`menu:system:user` |
| 按钮 | `<模块>:<资源>:<动作>` | `system:user:create`、`agent:delete` |

> **菜单定义留在前端**：菜单项仍由前端维护（沿用 `DashboardLayout` 现有结构），每项新增 `permission` 字段指向一个 `menu` 权限码。渲染时用「用户权限码集合」过滤。
> 理由：本项目为单系统自用，菜单结构稳定，后端动态菜单表 + 菜单树接口属于过度设计。

### 4.3 权限码集合的获取

登录成功后，后端返回当前用户**所有角色权限码去重后的集合** `permissions: string[]`。前端将其持久化，作为菜单过滤与按钮控制的唯一依据。

超管（`is_superuser=true`）返回全部权限码（或前端按超管标记直接放行，见 6.4）。

### 4.4 菜单过滤方案

- `DashboardLayout` 的 `menuItems` / `systemMenuItems` 每项新增 `permission` 字段。
- 渲染前执行 `items.filter(i => hasPermission(i.permission))`。
- 无权限的菜单项直接不渲染；「系统管理」父菜单在其所有子项均无权限时整体隐藏。

### 4.5 按钮控制方案

- 前端提供 `usePermission()` hook 与 `<Permission code="...">` 组件。
- 有权限：正常渲染；无权限：不渲染（默认）或按需禁用。
- 系统管理页（用户/角色/权限）的"新建/编辑/删除/分配"按钮全部套用。

### 4.6 后端接口兜底方案

- 新增 `require_permission(code)` 依赖：从 `get_current_user` 取当前用户，汇总其权限码，校验是否包含 `code`，不包含则抛业务异常（拒绝）。
- 挂在系统管理类**写接口**：用户/角色/权限的创建、更新、删除、分配。
- 读接口（列表/详情/搜索）维持"仅登录"即可。

---

## 5. 认证需求（登录）

### 5.1 登录流程（维持 V1，微调返回）

1. 前端先 `GET /api/v1/captcha` 获取验证码（`key` + base64 `image`）。
2. 前端 `POST /api/v1/auth/login` 提交 `{ username, password, captcha_key, captcha_code }`。
3. 后端依次：校验验证码（Redis，5 分钟过期）→ 查用户 → 校验 `is_active` → 校验密码（bcrypt）→ 更新 `last_login`。
4. 生成 JWT（30 分钟，HS256，payload：`sub`/`username`/`email`）。
5. **返回体扩展**（见 7.1）。

### 5.2 登录返回体（变更点）

> V1 仅返回 `{ access_token, token_type }`，V2 扩展为：

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "access_token": "<jwt>",
    "token_type": "bearer",
    "user": {
      "id": 1,
      "username": "admin",
      "email": "admin@example.com",
      "is_active": true,
      "is_superuser": true,
      "roles": [ { "id": 1, "code": "admin", "name": "管理员" } ]
    },
    "permissions": [ "menu:dashboard", "menu:agent", "system:user:create", "..." ]
  }
}
```

### 5.3 登出

- 前端清除本地 token、用户信息、权限码缓存，跳转 `/login`（维持现状，纯前端）。

### 5.4 异常码（沿用现有 BizException 约定）

| code | 含义 |
|---|---|
| 401 | 未登录或 token 过期 |
| 10001 | 验证码不存在或已过期 |
| 10002 | 用户不存在 |
| 10003 | 密码错误 |
| 10004 | 用户已被禁用 |
| 10005（新增） | 无权限（`require_permission` 拒绝时） |

---

## 6. 授权需求

### 6.1 菜单过滤

**菜单权限码全量清单（与现有菜单一一对应）：**

| 菜单 | 路由 | 权限码 |
|---|---|---|
| 工作台 | `/` | `menu:dashboard` |
| Agent管理 | `/agents` | `menu:agent` |
| 模型管理 | `/models` | `menu:model` |
| Prompt管理 | `/prompts` | `menu:prompt` |
| 知识库 | `/knowledge` | `menu:knowledge` |
| 工具管理 | `/tools` | `menu:tool` |
| 对话日志 | `/conversations` | `menu:conversation` |
| 数据统计 | `/analytics` | `menu:analytics` |
| 系统管理 | `/system` | （父菜单，子项全无权限则隐藏） |
| ├ 用户管理 | `/system/users` | `menu:system:user` |
| ├ 角色管理 | `/system/roles` | `menu:system:role` |
| ├ 权限管理 | `/system/permissions` | `menu:system:permission` |
| ├ API密钥 | `/system/api-keys` | `menu:system:apikey` |
| ├ 审计日志 | `/system/audit` | `menu:system:audit` |
| ├ 告警规则 | `/system/alerts` | `menu:system:alert` |
| └ 系统配置 | `/system/settings` | `menu:system:setting` |

### 6.2 按钮级控制

**系统管理页按钮权限码（RBAC 核心，全量）：**

| 页面 | 按钮 | 权限码 |
|---|---|---|
| 用户管理 | 新建用户 | `system:user:create` |
| 用户管理 | 删除用户 | `system:user:delete` |
| 用户管理 | 分配角色 | `system:user:assign` |
| 角色管理 | 新建角色 | `system:role:create` |
| 角色管理 | 编辑角色 | `system:role:update` |
| 角色管理 | 删除角色 | `system:role:delete` |
| 角色管理 | 分配权限 | `system:role:assign` |
| 权限管理 | 新建权限 | `system:permission:create` |
| 权限管理 | 编辑权限 | `system:permission:update` |
| 权限管理 | 删除权限 | `system:permission:delete` |

> 注：用户管理当前无"编辑用户"功能，也无对应 `PUT /users/{id}` 接口，故暂不设 `system:user:update` 权限码；如后续补充编辑功能，再一并增加。

**业务模块按钮**遵循同一规范 `<模块>:<资源>:<动作>`，如 `agent:create` / `agent:update` / `agent:delete`、`prompt:publish` 等，随各业务模块实现时补充。

### 6.3 后端接口鉴权（兜底）

| 接口 | 所需权限码 |
|---|---|
| `POST /api/v1/users` | `system:user:create` |
| `DELETE /api/v1/users/{id}` | `system:user:delete` |
| `PUT /api/v1/users/{id}/roles` | `system:user:assign` |
| `POST /api/v1/roles` | `system:role:create` |
| `PUT /api/v1/roles/{id}` | `system:role:update` |
| `DELETE /api/v1/roles/{id}` | `system:role:delete` |
| `PUT /api/v1/roles/{id}/permissions` | `system:role:assign` |
| `POST /api/v1/permissions` | `system:permission:create` |
| `PUT /api/v1/permissions/{id}` | `system:permission:update` |
| `DELETE /api/v1/permissions/{id}` | `system:permission:delete` |

### 6.4 超管规则

- `is_superuser=true` 的用户：菜单不过滤、按钮不隐藏、后端 `require_permission` 一律放行。
- 实现方式二选一（推荐前端 + 后端都判）：
  - 后端 `require_permission` 首行判断 `current_user.is_superuser` 则直接放行；
  - 前端 `usePermission` 遇超管直接返回 `true`。

---

## 7. 数据模型变更

### 7.1 `permissions` 表

| 变更 | 说明 |
|---|---|
| 新增字段 | `type: String(20)`，取值 `menu` / `button` / `api`，默认 `button` |
| 新增字段 | （可选）`sort: Integer`，排序，预留 |

> 通过 Alembic 迁移：`alembic revision --autogenerate -m "permissions 增加 type 字段"`。

### 7.2 `TokenResponse`（Pydantic，后端）

```python
class TokenResponse(BaseModel):
    access_token: str
    token_type: str = "bearer"
    user: UserInfoRead          # 新增：id/username/email/is_active/is_superuser/roles
    permissions: list[str] = [] # 新增：权限码集合（去重）
```

---

## 8. 接口定义

### 8.1 变更接口

| 接口 | 变更 |
|---|---|
| `POST /api/v1/auth/login` | 返回体扩展（user + permissions） |

### 8.2 新增依赖（后端）

`src/core/deps.py` 新增：

```python
def require_permission(code: str):
    async def checker(current_user: User = Depends(get_current_user),
                      db: AsyncSession = Depends(get_db)) -> User:
        if current_user.is_superuser:
            return current_user
        # 汇总 current_user.roles → permissions，取 code 集合
        codes = {p.code for r in current_user.roles for p in r.permissions}
        if code not in codes:
            raise BizException(code=10005, message="无权限")
        return current_user
    return checker
```

用法：

```python
@router.post("", ...)
async def create_user(data: UserCreate,
                      svc: UserService = Depends(get_user_service),
                      _: User = Depends(require_permission("system:user:create"))):
    ...
```

---

## 9. 前端设计

### 9.1 权限存储

- 登录成功后，将 `user` 与 `permissions` 存入本地（推荐 `localStorage` + React Context，随页面刷新仍可用）。
- 新增 `permissionStorage` 工具（仿 `tokenStorage`），提供 `get/set/remove`。

### 9.2 `usePermission()` hook

```tsx
// 返回当前用户权限码集合 + 判断方法
const { has, isSuperUser } = usePermission()
has('system:user:create')   // boolean
```

### 9.3 `<Permission>` 组件

```tsx
<Permission code="system:user:delete">
  <Button>删除</Button>
</Permission>
// 无权限时渲染 null
```

### 9.4 菜单改造（`DashboardLayout`）

```ts
const menuItems = [
  { path: '/', icon: LayoutDashboard, label: '工作台', permission: 'menu:dashboard' },
  { path: '/agents', icon: Bot, label: 'Agent管理', permission: 'menu:agent' },
  // ...
]
// 渲染前：menuItems.filter(i => has(i.permission))
```

### 9.5 `AuthGuard` 增强（可选）

- 除登录校验外，可对路由追加 `permission` 校验（直接访问无权限 URL 时重定向或提示无权限）。V2 建议：菜单已隐藏，路由级校验作为兜底体验项，非必做。

---

## 10. 种子数据（预置）

| 角色 | 权限 |
|---|---|
| `admin`（管理员，超管） | 全部（靠 `is_superuser` 放行，无需逐条授权） |
| `viewer`（只读，示例） | 全部 `menu:*` + 无任何 `*:create/update/delete` |

菜单权限 16 条 + 系统管理按钮权限 11 条，作为 `init_data.py` 幂等种子数据补充。

---

## 11. 验收标准

- [ ] 登录成功后返回 `user`（含角色）与 `permissions` 权限码集合。
- [ ] 不同角色登录，左侧菜单按权限正确显示/隐藏；「系统管理」父菜单在无子权限时隐藏。
- [ ] 系统管理页的"新建/编辑/删除/分配"按钮按权限正确显示/隐藏。
- [ ] 未授权用户直接调用受保护写接口，后端返回 `10005 无权限`。
- [ ] 超管始终看到全部菜单与按钮，且后端放行。
- [ ] 权限管理页可按 `type`（菜单/按钮/接口）筛选与展示。
- [ ] 前端 Mock 模式与真实后端模式行为一致。

---

## 12. 变更记录

| 版本 | 日期 | 说明 |
|---|---|---|
| V2.0 | 2026-12-09 | 基于 V1 编写 RBAC 模块 V2：新增授权（菜单过滤 + 按钮控制 + 后端兜底）、权限 `type` 字段、登录返回体扩展 |
