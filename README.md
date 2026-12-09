# 会话删除（dsh-session-delete）

一个 DeepSeek Harness 插件，做两件事：在**侧栏会话行的「⋯」菜单里**加 **「删除会话…」**，在**工作区行的「⋯」菜单里**加 **「归档工作空间…」**。

- **删除会话**：把该会话的**日志目录**与**投影缓存**移到**操作系统自己的回收站**（Windows 的「回收站」），并从工作区列表里摘掉。
- **归档工作空间**：把整个工作区从侧栏**隐藏**，但**不移动、不删除**注册、目录和任何会话日志；随时可从设置页恢复。

回收站就是你电脑上那个：还原用你熟悉的方式（资源管理器 → 回收站 → 还原）。**本插件不在 DSH 里面另造回收站**。

## 功能

- ✅ 「⋯」菜单里一行 `role="menuitem"` 的「删除会话…」，排在官方 pin(100) / rename(200) / fork(300) / archive(400) **之后**（本插件 `order: 500`），左侧是官方垃圾桶图标
- ✅ 工作区「⋯」菜单里的「归档工作空间…」（`order: 200`，夹在官方「重命名」100 与「删除」300 之间），复用官方归档图标
- ✅ 归档只隐藏整组：工作区注册、目录、会话日志、置顶/排序都不动；归档清单存在 `~/.dsh/storages/dsh-session-delete/archived-workspaces.json`
- ✅ 设置页「已归档工作区」可一键恢复；归档后也可在提示里直接撤销
- ✅ 向模型注册 `workspace_archive` 工具（`list` / `archive` / `unarchive`），与 UI 共用同一份归档清单；**不注入上下文、不组装提示词**
- ✅ 二次确认对话框挂在官方 `shell.overlay` 浮层（遮罩、Esc、焦点自己管，不随菜单卸载）
- ✅ 中文/英文跟随界面语言（同一套字典，键集合经测试校验一致）
- ✅ 不替换任何官方 UI：只用自己的包名命名空间 id 往官方槽位里加
- ✅ 动手前先做**只读定位**；定位不到就什么都不做

## 删除到底做了什么（顺序是重点）

| 步 | 做什么 | 官方依据 |
|---|---|---|
| 1 | **定位** `~/.dsh/sessions/<工作区>/<session-id>` | 只读扫描，不拼用户输入 |
| 2 | **停住**该会话 | `workspaceRegistry.archiveSession(id, { stopActivity: true })` —— 归档集合正是 `agent/pre-step` 门读的东西，这就是官方的「停」信号，避免日志被还在跑的 Agent 写 |
| 3 | **回收**日志目录 + 投影缓存 | `Microsoft.VisualBasic.FileIO.FileSystem … SendToRecycleBin` |
| 4 | **摘掉**该行 | `Workspace.detachSession(id)`，随后 `unarchiveSession(id)` 清掉第 2 步留下的归档记录 |

全程在一次 HTTP 请求里完成（宿主半体拥有整条链）。

**失败是回滚，不是半途状态。** 第 3 步失败就什么都不摘、并把第 2 步的归档撤销，会话的可见性回到原样。**没有「直接永久删除」的兜底**——回收站拒绝时静默抹掉用户日志，不是这个插件该做的决定。

## 归档工作空间（v1.3.1）

**归档不是删除，也不是「删工作区」。** 它只做一件事：把侧栏里的整个工作区组藏起来；注册还在、目录还在、会话仍归这个工作区，恢复后原位出现。

| 步 | 做什么 | 依据 |
|---|---|---|
| 1 | 工作区行「⋯」→「归档工作空间…」 | `contextMenus` 的 `workspace` target（官方 `workspace.rename` 100 / `workspace.delete` 300 之间） |
| 2 | 写入归档清单 | `~/.dsh/storages/dsh-session-delete/archived-workspaces.json`，字段 `workspaceId / title / path / archivedAt` |
| 3 | 客户端隐藏整组 | 按 `data-row-key="workspace:<id>"` 找到组头，向上找 `groupSection` 祖先，设 `display:none`；`MutationObserver` 在 React 重渲染后重放 |
| 4 | 恢复 | 设置 →「已归档工作区」→ 按标题/路径搜索 →「恢复」；或归档提示里的「撤销」；只删清单项并移除隐藏样式 |

菜单项图标复用官方 `contextMenu.icon` 的 `workspace.archive` / `workspace.unarchive`，与「归档会话」同款。

设置页「已归档工作区」的导航图标走 `settings.section.icon`（与 `settings.section` 使用同一个 id），优先取宿主的 `IconArchiveOutlineMedium`，宿主没有该导出时回退到内置的归档 SVG。

**边界（如实说）：**

- 这是**可见性**操作，不改变会话的归档状态，也不改工作区顺序；「已归档」只影响侧栏是否显示。
- 整组隐藏依赖当前侧栏的 DOM 结构（`data-row-key` + `groupSection`）；DSH 升级改了这两处，隐藏会失效——清单还在，升级后重新归档一次即可。
- 若归档的是**父工作区**，它下面的子工作区会一起被隐藏（v1 语义）；恢复父组时一起回来。
- 工作区若当前没渲染出组头（例如侧栏未加载），清单仍会记录；等组头出现后自动隐藏。
- 卸载插件不会删任何工作区；清单文件留在 DSH home，重装后仍可读。

## 模型接口（v1.3.2）

插件在宿主提供 `tools` 服务时注册一个工具，方便 Agent 直接管理归档；**不注入 system prompt、不组装上下文、不占用会话上下文**，只有模型主动调用时才执行。没有 `tools` 服务的旧宿主会跳过注册，其余功能不受影响。

工具名：`workspace_archive`

| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `action` | `list` \| `archive` \| `unarchive` | 是 | `list` 只读；`archive`/`unarchive` 写归档清单 |
| `workspaceId` | string | archive/unarchive 必填 | 工作区 id；`list` 时忽略 |

返回是有界的 JSON（`additionalProperties: true`）：

- `list`：`{ ok, action:"list", workspaces:[{id,title,path,archived,sessions}], count, archivedCount }`
- `archive`：`{ ok, action:"archive", workspace:{workspaceId,title,path,archivedAt}, archivedCount }`
- `unarchive`：`{ ok, action:"unarchive", removed, archivedCount }`
- 失败：`{ ok:false, error }`，不抛异常给模型。

模型调用示例：

```json
{ "action": "archive", "workspaceId": "ws-xxxx" }
```

边界与 UI 侧一致：只写 `storages/dsh-session-delete/archived-workspaces.json`，**不删除工作区、目录、会话或日志**；已打开页面通过 focus/可见性/15 秒轮询同步，刷新页面可立即看到结果。

## 平台

| | 状态 |
|---|---|
| **Windows** | ✅ **删除会话**支持。`Microsoft.VisualBasic.FileIO.FileSystem`（Windows PowerShell 5.1 与 7 都带）让 shell 回收而不是 unlink。PowerShell 走**绝对路径** `%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe`——GUI 启动不继承 shell 的 PATH，所以不能假设 `pwsh` 在 PATH 上 |
| **macOS / Linux** | ⛔ **删除会话未实现**：会明确回 `501` 且**不做任何改动**，而不是猜一种删除方式 |
| **所有平台（归档工作空间）** | ✅ 可用。归档只写 host 账本并在浏览器里隐藏整组，不调用平台回收站，也不移动文件 |

## 已知边界

- **只有「清空回收站」不可逆** —— 那是 Windows 自己的行为，不是本插件的。
- **「幽灵行」：被删的会话若在本次运行里被加载过**（新建或点开），它仍活在宿主的**内存会话表**里。官方**没有**把它移除的接口——`ctx.sessions` 只有 `create / prepare / enter / announce / flush / get / list / fork`；`AgentHandle.dispose()` 属于创建它的那一方（agent 工厂的复合拆除链），插件拿不到。于是那一行会留在侧栏（失去工作区归属后落到「未分组」），**要等下次启动 DSH 才彻底消失**。
  - **实测：刷新页面清不掉它。** 曾有一版把确认按钮绑成「确认并刷新界面」（`location.reload()`），验证结果是**那一行依然在**——因为尸体在**宿主**内存里，页面重取也拿得到；该绑定已移除，按钮回到单纯的「确认」。
  - 成功的弹窗**不区分这两种情形**：结论框固定两行——「已删除：日志已移入系统回收站。」+「本会话将在重启 DSH 后消失。」这句话对两种情况都成立（本次运行没加载过的会话**当场就没了**，加载过的**重启后也没了**），所以没必要让用户分辨。宿主仍会在响应里回 `wasLive`，供诊断使用。
  - 注意：**字节此时已经在回收站里**，那行只是一条指向空处的记录；**没被本次运行加载过的会话**删掉**不会**留行。
- 宿主若没有 `workspaceRegistry`（非 Web 组合），**回收照做**，但列表行可能要等到下次启动才消失；这一步会在返回结果里说明，不会假装成功。
- **归档**（把整组藏起来但保留注册、目录和日志）现在由本插件提供；官方 ⋯ 里的「归档」仍是**会话级**的（藏单条会话但保留日志），两者不冲突：工作区归档不会自动归档其中的会话。

## 安装

### 官方插件管理器（本机验证过的方式）

用 Settings → Plugins 安装，或让插件管理器装本地目录。它会写成：

```json
"dependencies": { "dsh-session-delete": "link:<本目录绝对路径>" }
```
并把 `"dsh-session-delete"` 追加进 profile 的 `dsh.profile.bundles`。装的是 **`link:`（符号链接）**，所以本目录就是唯一真源。

### 手工部署

把本目录放进 profile（例如 `~/.dsh/profiles/desktop/`），然后：

1. `dependencies` 加 `"dsh-session-delete": "file:./dsh-session-delete"`
2. `dsh.profile.bundles` 追加 `"dsh-session-delete"`
3. 在 profile 目录 `pnpm install`，然后重启 DSH

`cordis.patch.yml` 把插件行插进 profile 层；client 端由官方 `dsh-client-modules` 扫描 `dsh.client` 声明后自动注入浏览器。

**卸载**：Settings → Plugins 里卸载，或从 `dependencies` / `dsh.profile.bundles` 里删掉再 `pnpm install`。

## 改代码后什么时候生效

| 改哪半 | 生效方式 |
|---|---|
| `lib/client.js`（浏览器半体） | 宿主每次投递都从磁盘读 → **刷新页面**即可 |
| `lib/index.js`（宿主半体） | 模块在挂载时导入一次，**改文件不会重新导入** → 需要**重启 DSH** |

## 自测（不安装）

```bash
node tools/dry-run.mjs [--scratch <dir>] [--composition <module-list>] [--keep]
```

在系统临时目录里搭一个暂存 profile 跑 **105 项检查**，最后断言**真实 Harness 家目录一字未动**（包括逐个比对真实会话日志目录）。覆盖：安装形态、发布契约、`dsh.client.inject ∩ 组合`、classic-script 编译、客户端 `apply()` 与三处注册（会话菜单、工作区菜单、设置页）、菜单行有/无 `sessionId` 的渲染、官方 `MenuItemButton` 的 `onSelect` 契约、有序删除流程、工作区归档账本与三条路由（列表/归档/恢复、非法 id 拒绝）、模型工具 `workspace_archive` 的注册/列表/归档/恢复、以及宿主半体的**定位/删除/回滚/隔离**。

> 回收站在 dry run 里是**可注入的 stand-in**：它把字节**搬走**而不是交给系统回收站，所以 dry run **绝不会往你的回收站放任何东西**。真实回收站路径由一次单独的一次性目录探针验证（见提交历史）。

## 发布前注意事项

### `dsh.client.inject` 是**硬门禁**

宿主会一直扣着客户端入口，直到清单里**每一个 seam 都存在**。列了不在组合里的名字 = 这个插件在该宿主上**永远不会加载**（市场为这条规则付过代价，issue #554）。

本包只列**确实存在于组合里、且确实用到**的三个包：

| seam | 用途 |
|---|---|
| `@deepseek-ai/dsh-client-locale` | `ctx.locale` |
| `@deepseek-ai/dsh-client-ui-settings` | `ctx.slots`（市场的映射里，提供 slot 服务的 seam） |
| `@deepseek-ai/dsh-client-ui-workspace` | 它声明了 `sidebar.workspaces.session.menu.item` 这个槽位 |

**不要**加 `@deepseek-ai/dsh-client-runtime`（市场已从自己的清单删掉；它属于宿主基础设施链）或 `@deepseek-ai/dsh-client-ui-slots`（被 runtime 内联的纯核心库，npm 清单里连 `dsh` 字段都没有，**不是客户端模块**）。

### 客户端 bundle 的文件头是发布契约

文件必须**以单行** `window.__ModuleLoader__.load({ id: "dsh-session-delete", factory: (require) => {` **开头**，且**不能有 BOM**（宿主会从文件头嗅探 loader id）。同时必须是 **classic script**（官方用 `vm.Script` 编译校验），所以 bundle 里不能出现 `import`/`export`。

### 刻意没有声明的东西

**`peerDependencies` / `engines.dsh` 故意留空。** 宿主会按 **dsh peer range** 决定是否**跳过**整个 bundle（只闸 `@deepseek-ai/dsh` 与 `@deepseek-ai/dsh-*`）。声明一个与被测宿主不匹配的区间，代价是**插件完全不被加载**——比不声明更糟。本机已验证的运行时是 **`0.2.0-rc.2`**，等确定要支持哪些版本后再补：

```json
"peerDependencies": { "@deepseek-ai/dsh": "^<验证过的版本>" },
"engines": { "dsh": "^<同一个版本>" }
```

两者机制不同：`engines.dsh` 是**市场安装时**的前置校验，`peerDependencies` 是**宿主启动时**的跳过判定。

## 许可证

MIT
