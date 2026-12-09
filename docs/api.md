# API 一览

[← 回到首页](../README.md)

除 `/api/health`、`/api/login`、`/api/extension.zip` 外，其余接口在设置密码后需要带 `Authorization: Bearer <token>`（或 `?token=`）。

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/state` | 全部条目、合集、字段、设置、统计 |
| GET | `/api/events` | SSE 实时事件 |
| POST | `/api/items?filename=&type=&tags=&collections=&match=&target=&zipCollection=&collectionName=` | 上传文件（原始 body），自动识别；ZIP 自动解压。返回 `status`：`created` / `version` / `duplicate` / `conflict` / `skipped` |
| POST | `/api/ingest/resolve` | 处理同名冲突：`{sha, filename, action: version\|new\|skip, target}` |
| POST | `/api/diff` | 对比两个文件：`{a: {sha, name}, b: {sha, name}}` |
| POST | `/api/import-url` | `{url}` 由服务器下载 |
| POST | `/api/items/manual` | 新建无文件条目 |
| POST | `/api/items/merge` | 合并重复条目：`{target, sources, newest}` |
| GET/PATCH/DELETE | `/api/items/:id` | 读取 / 修改 / 删除（`?hard=1` 永久删除） |
| GET | `/api/items/:id/content` | 主文件解析后的内容 |
| PUT | `/api/items/:id/card` | 保存编辑后的角色卡（生成新版本） |
| GET | `/api/search?q=&in=` | 按文件内容全文搜索，返回命中的条目和片段；`in` 可选，限定搜索范围（name,info,desc,persona,greet,book,other） |
| POST | `/api/items/:id/extract` | 把角色卡内嵌的世界书 / 正则拆出来（`part`: book 或 regex；`save` 为 true 存成新条目，否则返回文件） |
| PUT | `/api/tags/groups` | 保存标签分类（`groups`: [{ name, tags }]） |
| PUT | `/api/items/:id/json` | 把编辑后的整份内容存为新版本（世界书、预设、正则文件） |
| GET | `/api/items/:id/booksets` | 一张角色卡名下的几套世界书，和卡里当前这套 |
| POST | `/api/items/:id/booksets` | 加一套：`from: "current"` 存卡里现在的，`itemId` 用卡匣里的世界书，`book` 直接给内容 |
| POST | `/api/items/:id/booksets/:fid/use` | 换用这一套（`fid` 为 `none` 是去掉世界书）；`keep` 有值时先把卡里现在这套用这个名字存起来 |
| GET | `/api/items/:id/booksets/:fid/world` | 把一套世界书转成酒馆的世界书文件（`fid` 为 `current` 是卡里现在这套） |
| GET / PUT | `/api/discord` | 来源追踪的开关、间隔、令牌（只写不读）和状态 |
| POST | `/api/discord/check` | 现在查一个条目（`id`）或全部（`all`）的来源帖 |
| POST | `/api/discord/fetch` | 在条目的来源帖里用一次 bot 的命令（`id`、`command`），返回 bot 回的消息 |
| GET | `/api/discord/fetch/:sid` | 等 bot 的消息变化（`rev`） |
| POST | `/api/discord/fetch/:sid/act`、`/save` | 点消息上的按钮 / 选下拉项（`id`、`value`）；下载并收录勾选的文件（`files`） |
| POST | `/api/items/:id/track/seen` | 来源帖的变化看过了，把现在的标题记成基准 |
| POST | `/api/tavern/status` | 插件问：酒馆里这张卡 / 这本世界书（`kind`、`name`、`data`）和卡匣比是新是旧 |
| POST | `/api/tavern/chat` | 插件归档一段聊天（`key`、`filename`、`char`，正文是 jsonl）；同一段聊天只留最新一份 |
| POST | `/api/ai/drafts/reparse` | 用改过的原始回复重新解析一份草稿（`id`、`raw`） |
| POST | `/api/ai/chats/:id/regen`、`/rewind` | 重新生成一条回复 / 撤回一句提问（`msg`） |
| POST | `/api/items/:id/opened` | 记一次「打开看过」（不算修改，不改更新时间） |
| POST | `/api/ai/recommend` | 按一句描述从给定条目里挑几个（`ids`、`want`），返回 `picks`: [{ id, reason }] |
| POST/PATCH/DELETE | `/api/items/:id/files[/:fid]` | 版本与附件管理 |
| POST | `/api/batch` | 批量操作 |
| POST | `/api/export` | `{ids}` 导出 ZIP |
| GET | `/api/backup` | 完整备份 |
| GET/POST | `/api/backups` | 服务器上的备份列表 / 立即备份 |
| GET/DELETE | `/api/backups/:name` | 下载 / 删除一份服务器备份 |
| POST | `/api/backups/:name/restore?mode=merge\|replace` | 从服务器上的备份还原 |
| POST | `/api/backups/ack` | 确认条目是自己删的：按现在的数据存一份备份，恢复自动备份 |
| GET | `/api/security/log` | 最近的登录记录和正在暂停的来源 |
| GET/PUT/DELETE | `/api/thumbs[/:sha]` | 封面缩略图：读取 / 上传（浏览器生成）/ 全部删除后重建 |
| GET | `/api/storage` | 文件、缩略图、数据库占用空间 |
| GET/PUT | `/api/ai/config` | AI 服务与整理规则（密钥只写不读） |
| POST | `/api/ai/test`、`/api/ai/models` | 测试连接、拉取模型列表 |
| POST | `/api/ai/organize`（及 `/estimate`、`/preview`） | 加入整理队列 / 估算用量 / 预览发送内容 |
| GET / POST | `/api/ai/drafts`、`/api/ai/drafts/apply`、`/api/ai/drafts/discard`、`/api/ai/cancel` | 审核草稿 |
| POST | `/api/ai/explain` | AI 解读两个版本的差异：`{a, b, aLabel, bLabel}` |
| POST | `/api/restore?mode=merge\|replace` | 从备份 ZIP 还原（还原前自动保存当前数据库到 `data/restore-points`） |
| GET | `/api/files/:sha` | 下载文件 |

## 目录结构

```
tavern-vault/
├── server/              服务端（Node >= 18，无第三方依赖）
│   ├── server.js        HTTP API + 静态网页 + SSE 实时推送
│   └── lib/             存储、类型识别、PNG 读写、ZIP 打包
├── web/                 网页前端（原生 JS，无需构建）
├── extension/           酒馆插件（SillyTavern / TauriTavern 通用）
├── app/                 iOS App 外壳（Capacitor，在 GitHub Actions 里编译）
├── desktop/             Windows 桌面版外壳（Electron，在 GitHub Actions 里编译）
└── deploy/              systemd 服务与 Cloudflare Tunnel 示例配置
```

## 整体结构

```
             ┌──────────────────────────────┐
             │   卡匣服务（Node.js，零依赖）  │  ← 唯一数据源
             │   db.json + 去重文件仓库 + 网页 │
             └───────┬──────────────┬───────┘
                     │ HTTPS (Cloudflare Tunnel)
      ┌──────────────┘              └──────────────┐
 iPhone Safari / 电脑浏览器                 SillyTavern / TauriTavern
 直接访问网页                              插件全屏内嵌同一网页
                                          + postMessage 桥读写酒馆本地数据
```
