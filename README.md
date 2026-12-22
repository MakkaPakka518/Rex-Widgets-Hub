# Widgets For Rex

一个部署在 **Cloudflare Workers** 上的 Rex 播放器模块管理面板。用于存放、管理 Rex 的 JS 模块，并支持把模块组合成「合集」生成订阅链接，供 Rex 客户端拉取使用。

> 单人可维护、零服务器成本、基于 Cloudflare D1 持久化。UI 简洁适配移动端。

---
## 预览图
预览网页：https://test.fwd.ccwu.cc 密码：test
![网页预览图](HOME.JPEG)![网页预览图](SET.JPEG)

## 功能特性

### 模块管理（管理员面板）
- **上传模块**：本地上传 `.js` 模块文件（自动解析 `WidgetMetadata` 元数据）
- **链接导入**：通过远程 URL 导入模块
- **在线编辑**：直接在浏览器编辑模块源码
- **替换文件**：用新文件替换已有模块
- **远程刷新**：对来源为 URL 的模块一键拉取最新版
- **编辑信息**：修改标题 / 版本 / 作者 / 备注
- **删除模块**：删除时自动从所有合集中移除引用

### 合集订阅
- 把任意模块挑选组合成「合集」，生成 `.rex` 订阅链接
- 链接格式：`https://你的域名/api/collections/{合集名}.rex`

### 一键添加到 Rex
- 模块卡片与合集卡片上的红色 **+Rex** 按钮，点击直接跳转 `rex://widget?url=<订阅链接>`，在 Rex 中一键添加该模块或订阅整个合集
- 模块：`rex://widget?url=https://你的域名/api/modules/{id}/raw`
- 合集：`rex://widget?url=https://你的域名/api/collections/{合集名}.rex`

### 订阅用户模式（订阅用户面板）
- 管理员可**发放订阅者密码**，并管理每个订阅者的可生成次数
- 订阅者用密码登录后进入**只读模式**：
  - 不能上传 / 管理模块，只能浏览模块池
  - 只能挑选模块创建自己的合集（合集名**仅限数字或英文**）
  - 每人默认最多生成 **2 次**合集，剩余次数会在界面明确提醒
- 订阅者只能看到和管理自己创建的合集

### 公共用户模式（普通公共用户组）
- 管理员设置环境变量 `PUBLIC_SECRET` 即开启公共用户组（不设置则关闭）
- 所有公共用户共用这一个密码登录，进入**只读模式**：
  - 不能上传 / 管理模块，只能浏览模块池
  - 只能挑选模块创建自己的合集（合集名**仅限数字或英文**）
  - **生成合集次数不限**（无配额限制）
- 公共用户之间共享一个合集池（互相可见），管理员可见全部

### 其它
- **数据备份与恢复**：一键导出 / 导入全部模块 + 合集（JSON 备份）
- **明暗主题**：跟随系统 / 手动切换
- **管理员密码修改**：面板内直接修改
- **防止滥用**：同一 IP 5 次密码失败后会暂时限制登录（10 分钟窗口，内存计数，不写数据库）；订阅用户生成模块合集的数量受管理员限制，公共用户不限次数

---

## ⭐️部署教程（Cloudflare）

> 全程在 [dash.cloudflare.com](https://dash.cloudflare.com) 完成，无需本地环境。

### 0. 前置条件
- 一个 Cloudflare 账号（免费）
- 一个 **D1 数据库**（面板所有模块、合集、订阅者和设置都保存在 D1）

### 1. 创建 D1 数据库并建表
1. 登录 Cloudflare 控制台
2. 左侧进入 **Storage & Databases** → **D1 SQL Database**
3. 点击 **创建**，名称例如 `rex-db`，创建
4. 打开刚创建的数据库 → 进入 **Console / 查询**，执行下面全部 SQL 建表：

```sql
CREATE TABLE IF NOT EXISTS settings (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS modules (
  id TEXT PRIMARY KEY,
  sort_order INTEGER,
  filename TEXT,
  widget_id TEXT,
  title TEXT,
  version TEXT,
  author TEXT,
  note TEXT,
  file_size INTEGER,
  is_encrypted INTEGER,
  source_url TEXT,
  official INTEGER,
  created_at INTEGER,
  updated_at INTEGER
);

CREATE TABLE IF NOT EXISTS module_files (
  module_id TEXT NOT NULL,
  chunk_index INTEGER NOT NULL,
  data BLOB NOT NULL,
  PRIMARY KEY (module_id, chunk_index)
);

CREATE TABLE IF NOT EXISTS collections (
  id TEXT PRIMARY KEY,
  sort_order INTEGER,
  slug TEXT UNIQUE,
  title TEXT,
  description TEXT,
  icon_url TEXT,
  module_ids TEXT,
  auto_all INTEGER,
  official INTEGER,
  owner TEXT,
  created_at INTEGER,
  updated_at INTEGER
);

CREATE TABLE IF NOT EXISTS subscribers (
  id TEXT PRIMARY KEY,
  sort_order INTEGER,
  label TEXT,
  password TEXT UNIQUE,
  quota INTEGER,
  used INTEGER,
  created_at INTEGER
);
```

> 模块源码以二进制分块存入 `module_files`：每块最大 1,000,000 字节，按 `chunk_index` 顺序读取后自动拼接。单个模块超过 1 MB 也能正常保存和读取。

### 2. 创建 Worker
1. 左侧菜单进入 **Workers & Pages**
2. 点击 **创建** → **创建 Worker**
3. 输入一个名称（如 `rex-panel`），选择 **Hello World** 模板，点击 **部署**

### 3. 粘贴代码
1. 进入刚创建的 Worker
2. 点击 **编辑代码** 进入编辑器
3. 全选并删除编辑器中的默认代码
4. 将本项目仓库中的 [index.js](index.js) 里的完整代码粘贴进去
5. 先点击 **保存并部署** 完成首轮部署

### 4. 绑定 D1 数据库
代码使用 D1 存储数据，必须绑定刚创建的数据库，**绑定变量名必须为 `REX_DB`**（大小写敏感）。

1. 回到 Worker → 点击 Worker 名称进入详情
2. 进入 **设置** → **变量与机密**（或「绑定」） → **D1 数据库绑定**
3. 点击 **添加绑定**：
   - 变量名称：`REX_DB`
   - D1 数据库：选择第 1 步创建的 `rex-db`
4. 点击 **保存**

> 本版本不再需要 KV 绑定，也不需要 `REX_KV` 变量。

### 5. 设置密码（环境变量）
1. 仍在 **设置** → **变量与机密** 页面，找到 **环境变量 / 明文变量**
2. 点击 **添加变量**：
   - 变量名称：`ADMIN_SECRET`
   - 值：你想要的**管理员密码**（至少 4 位）
3. （可选）再加一个变量开启**公共用户组**：
   - 变量名称：`PUBLIC_SECRET`
   - 值：给普通访客共用的**公共密码**（不设置则公共用户组关闭）
4. 点击 **保存**

### 6. 完成部署
1. 回到 Worker **部署** 页面（或触发一次重新部署）
2. 访问 `https://{你的子域}.workers.dev` 即可打开面板
3. 用 `ADMIN_SECRET` 设置的密码登录

### 7.（可选）绑定自定义域名
1. Worker 详情 → **设置** → **域和路由**
2. 点击 **添加自定义域**，选择你已接入 Cloudflare 的域名并指定子域，将路由的 `*.你的域名/*` 改成自定义前缀格式，例如 `rex.example.com/*`。
3. 去到 Cloudflare 域名概览界面，选择刚添加到 Worker 的域名，点击 DNS 记录，添加一条 CNAME 记录，前缀填自定义前缀，关闭小黄云，目标填：`saas.sin.fan`
4. 此后，就可以通过自定义域名访问面板和相关文件链接了。

---

## 配置说明

| 配置项 | 类型 | 变量名 | 说明 |
|---|---|---|---|
| D1 绑定 | D1 database | `REX_DB` | 必须与代码一致，存储所有数据（无需 KV） |
| 管理员密码 | 环境变量 | `ADMIN_SECRET` | 管理员登录密码（优先级：D1 `settings.admin_password` > 该变量） |
| 公共用户密码 | 环境变量 | `PUBLIC_SECRET` | 公共用户组登录密码，未设置则该用户组关闭 |
| D1 内管理员密码 | D1 `settings` 表 | `admin_password` | 面板内修改管理员密码后写入的 SHA-256 哈希 |

### D1 存储结构

| 表 | 内容 |
|---|---|
| `modules` | 模块元数据（标题、版本、作者、备注、官方标记、来源 URL 等） |
| `module_files` | 模块源码二进制，按 `module_id + chunk_index` 分块保存，读取时自动合并 |
| `collections` | 全部合集（`owner` 区分管理员 / 订阅者，`module_ids` 保存模块 ID 数组） |
| `subscribers` | 订阅者密码、配额与已使用次数 |
| `settings` | 面板设置（如 `defaultTheme`、`admin_password`） |

> 模块列表、合集列表、订阅者列表都按 `sort_order` 排序，保持原有展示顺序。
> 登录失败限流保存在 Worker 内存中（10 分钟窗口），不写 D1，避免错误密码消耗数据库写入额度。

---

## 使用方法

### 管理员
1. 用 `ADMIN_SECRET` 密码登录
2. **模块**页：上传 / 导入 / 编辑 / 删除模块
3. **合集**页：新建合集 → 从模块池挑选模块 → 复制 `.rex` 订阅链接
4. **设置**页：
   - 在「订阅者密码管理」添加订阅者密码、调整每个订阅者的生成次数、删除订阅者
   - 修改管理员密码、备份 / 恢复数据

### 订阅者
1. 在登录页输入管理员下发的**订阅者密码**进入订阅者模式
2. 只读浏览模块池，不能上传 / 管理模块
3. **合集**页新建合集（名称仅限数字或英文），从模块池挑选模块并保存
4. 剩余可生成次数会明确提醒，达到上限后无法再创建

---

## 订阅链接 / API

### 合集订阅链接
```
GET /api/collections/{slug}.rex
GET /api/collections/{slug}.fwd      # 兼容旧格式
```
返回（公开，无需登录）：
```json
{
  "title": "合集名",
  "description": "描述",
  "icon": "图标URL",
  "widgets": [
    {
      "id": "模块id",
      "title": "模块名",
      "description": "备注",
      "requiredVersion": "0.0.1",
      "version": "1.0.0",
      "author": "作者",
      "url": "https://你的域名/api/modules/{id}/raw"
    }
  ]
}
```

### 模块文件直链
```
GET /api/modules/{id}/raw
```
直接返回模块源码（`application/javascript`），供客户端下载。模块 ID、合集 slug 与路径格式保持不变。

### 管理 / 认证接口（均需对应登录态 Cookie）
| 方法 | 路径 | 说明 | 权限 |
|---|---|---|---|
| POST | `/api/admin/auth` | 管理员登录 | 公开 |
| POST | `/api/auth/subscriber` | 订阅者登录 | 公开 |
| GET | `/api/admin/modules` | 模块列表 | 管理员 / 订阅者 |
| POST/PATCH/PUT/DELETE | `/api/admin/modules` | 上传 / 编辑 / 替换 / 删除模块 | 仅管理员 |
| GET/POST/PATCH/DELETE | `/api/admin/collections` | 合集读写（订阅者仅限自己的） | 管理员 / 订阅者 |
| GET/POST/PATCH/DELETE | `/api/admin/subscribers` | 订阅者密码管理 | 仅管理员 |

---

## 模块格式说明

Rex 模块是普通的 JavaScript 脚本，可在文件头部声明元数据（可选），面板会自动解析：

```js
/* WidgetMetadata {
  "id": "com.example.widget",
  "title": "测试模块",
  "version": "1.0.0",
  "author": "你的名字"
} */
// ...模块代码
```

也支持 `WidgetMetadata = { ... }` 的写法。上传时会自动读取 `id / title / version / author` 作为模块信息；未声明的字段会用文件名兜底。加密模块（文件内检测到特殊字节）会被识别并锁定为只读。

---

## 技术栈

- **运行时**：Cloudflare Workers（JavaScript）
- **存储**：Cloudflare D1（`REX_DB`）
- **前端**：原生 HTML + JS（内嵌于 Worker，iOS 风格，无外部依赖）

---
