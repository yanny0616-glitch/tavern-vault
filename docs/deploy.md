# 部署服务端（云服务器 + Cloudflare）

[← 回到首页](../README.md)

## 1. 运行

```bash
cd tavern-vault/server
TV_HOST=127.0.0.1 TV_PORT=5180 TV_PASSWORD='设置一个强密码' node server.js
```

| 环境变量 | 默认值 | 说明 |
|---|---|---|
| `TV_PORT` | `5180` | 端口 |
| `TV_HOST` | `0.0.0.0` | 用 Cloudflare Tunnel 时**请设为 `127.0.0.1`**，不要直接暴露端口 |
| `TV_DATA` | `server/data` | 数据目录 |
| `TV_PASSWORD` | 无 | 首次启动时设置的访问密码，之后可在网页「设置」里修改 |
| `TV_MAX_UPLOAD_MB` | `200` | 单个文件上传上限 |
| `TV_MAX_RESTORE_MB` | `2048` | 从备份还原时备份文件的大小上限 |

开机自启：

```bash
sudo cp deploy/tavern-vault.service /etc/systemd/system/
# 按需修改里面的路径和密码
sudo systemctl daemon-reload && sudo systemctl enable --now tavern-vault
```

## 2. 用 Cloudflare Tunnel 绑定域名（推荐）

好处：不用开放端口，自动 HTTPS。iOS 上 TauriTavern 内嵌页面必须用 HTTPS。

**控制台方式（最简单）：**

1. Cloudflare 控制台 → Zero Trust → Networks → Tunnels → Create a tunnel → Cloudflared
2. 复制页面上给出的安装命令，在服务器上执行（`cloudflared service install <token>`）
3. Public Hostname 添加一条：子域名 `vault`，域名选你的，Service 填 `HTTP` + `127.0.0.1:5180`
4. 打开 `https://vault.你的域名`

**命令行方式：** 参考 `deploy/cloudflared-config.example.yml`。

> 注意：Cloudflare 免费套餐单个请求上限 100MB，超过的文件请直接在服务器本机上传。

> 前面如果还有 Nginx / Caddy 等反向代理，不要强制覆盖 `Cache-Control`。程序已经给每类响应设好了缓存策略：数据接口不缓存，封面和带版本号的脚本长期缓存，并且都是 `private`，Cloudflare 不会缓存，也不会改写。

## 3. 第一次打开

- 如果没有用 `TV_PASSWORD` 启动，请立刻到「设置 → 访问密码」设置密码。在这之前，任何知道网址的人都能访问。
- iPhone：Safari 打开 → 分享 → 「添加到主屏幕」。

## 不用云服务器，在自己电脑上运行

卡匣服务只需要 [Node.js](https://nodejs.org) 18 或更新的版本，不用装别的东西。下载本仓库后，在 `server` 文件夹里打开终端：

macOS / Linux：

```bash
TV_HOST=127.0.0.1 node server.js
```

Windows（PowerShell）：

```powershell
$env:TV_HOST='127.0.0.1'; node server.js
```

然后用浏览器打开 `http://127.0.0.1:5180`。数据存在 `server/data/` 里。

- 这样只有这台电脑能用。想让同一个 Wi-Fi 下的手机也能打开，去掉 `TV_HOST` 那一段，并且一定要设访问密码，手机上访问 `http://电脑的局域网地址:5180`。
- 电脑上的 SillyTavern 装好插件后，服务器地址填 `http://127.0.0.1:5180` 就能连上。
- 以后想搬到云服务器（或反过来），用「设置 → 下载完整备份」和「从备份还原」搬数据。
