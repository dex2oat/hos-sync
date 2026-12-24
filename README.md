# HosPlayer 自托管云同步

零知识端到端加密（E2EE）的 HosPlayer 个人自托管云同步服务，让 **Android** 和 **HarmonyOS** 设备共享同一同步账号。本仓库同时提供两种部署方式：

- **方式一：Cloudflare Workers + D1（本目录）** — 无需服务器或 NAS，免费额度、零绑卡即可部署；国内直连建议绑定自定义域名。
- **方式二：NAS / VPS Docker（[docker/README.md](docker/README.md)）** — 拉取 `dex2oat/hos-sync-server` 镜像，纯本地 SQLite 存储，支持 SSE 秒级实时推送与局域网直连（含 [compose.yaml](docker/compose.yaml) 和 [.env.example](docker/.env.example)）。

## 方式一：Cloudflare Workers + D1 一键部署

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/dex2oat/hos-sync)

---

## 核心特性

- **零知识端到端加密**：客户端在本地完成 Argon2id + HKDF + AES-256-GCM 加密，服务端只保存密文、版本号与元信息，管理员无法解密任何媒体源凭据或观影记录。
- **完全兼容现有客户端**：实现与 NAS Docker 公开版相同的 `v1` 协议，Android 和 HarmonyOS 客户端无需任何改动即可直连。
- **免费额度极度宽裕**：
  - Workers Free：100,000 请求 / 天
  - D1 Free：5,000,000 读行 / 天、100,000 写行 / 天、单库 500 MB（账号总 5 GB）
  - 针对 D1 优化：完整索引避免全表扫描、`last_seen_at` 15 分钟节流写入、默认不开启常驻 SSE 长连接。
- **零绑卡即可部署**：默认只绑定 D1，不强制依赖 R2。若你已在 Cloudflare 开通 R2，可按需取消 `wrangler.jsonc` 中 `r2_buckets` 的注释启用附件接口。
- **首次启动自动建表**：部署完成后无需手动执行 SQL migration 命令，首次访问即可自动初始化数据库。

### 与 NAS Docker 版的区别

| 能力 | NAS Docker 版 | Cloudflare Workers + D1 版 |
| --- | --- | --- |
| 运行环境 | Linux / Docker 容器 | Serverless（无需服务器） |
| 数据库 | 本地 SQLite WAL | Cloudflare D1 |
| 实时推送 `/v1/sync/events` | 支持 SSE 长连接 | 返回 `501` 优雅降级（自动走启动拉取 + 本地改动自动推送 + 前台 2 分钟轮询 + 手动同步） |
| 附件 `/v1/blobs/*` | 本地磁盘目录 | 可选绑定 R2（未绑定时返回 `501`） |
| 密码校验 | 服务端 Argon2id | 服务端 WebCrypto PBKDF2-SHA256（适应 Workers Free 10 ms CPU 限制；客户端仍使用 Argon2id） |

---

## 一键部署步骤

1. 点击上方的 **Deploy to Cloudflare** 按钮，授权克隆到你自己的 GitHub 仓库。
2. 在部署页面中：
   - Cloudflare 会自动为你创建 D1 数据库并绑定为 `DB`；
   - 在变量/Secret 中填写 `HOS_ADMIN_PASSWORD`（至少 8 位随机长密码，用于登录 `/admin` 管理后台）。
3. 点击部署，等待完成即可获得 `https://hos-sync-cf.<你的子域>.workers.dev`。
4. **绑定自定义域名（国内用户强烈建议）**：`*.workers.dev` 在国内通常无法直连。在 Cloudflare 控制台 → Workers & Pages → 你的 Worker → **Settings → Domains & Routes → Add → Custom Domain**，绑定一个托管在 Cloudflare 上的域名（例如 `sync.example.com`），免费且自动签发 HTTPS 证书。

---

## 在 HosPlayer 中连接

| 客户端 | 入口 |
| --- | --- |
| Android | 设置 → 云同步 → 自建服务器 |
| 鸿蒙 | 设置 → 云同步 → 关闭「使用 HosPlayer 官方服务器」 |

1. 填写你的服务器根地址（例如 `https://sync.example.com`），末尾**不要**加 `/admin` 或 `/v1`，点击检测。
2. **第一台设备**：输入用户名、设备名和端到端加密口令（至少 8 位，与后台管理员密码分开保存），点击注册。单用户模式注册首个账号后会自动锁死注册入口。
3. **其他设备**：输入同一地址、用户名和加密口令登录，或使用主设备生成的配对二维码 / 配对码加入。

---

## 本地开发与校验

```bash
npm install
cp .dev.vars.example .dev.vars   # 填写 HOS_ADMIN_PASSWORD
npm test                         # 运行完整单元测试与模拟 D1/R2 集成测试
npm run audit                    # 检查是否存在敏感信息或非公开标记
npm run check                    # Wrangler dry-run 构建检查
npm run dev                      # 启动本地开发服务
```

---

## 常见问题

- **访问 `/admin` 提示「尚未配置管理员密码」**：请在 Worker Settings → Variables and Secrets 中添加 Secret `HOS_ADMIN_PASSWORD`（至少 8 位），保存并重新部署后刷新即可。
- **为什么客户端显示没有实时秒级推送？**：Cloudflare Workers 免费版关闭了常驻 SSE 长连接以保护额度。你的修改在本地仍会自动防抖上传，其他设备会在回到前台、每 2 分钟轮询或手动点击同步时拉取最新数据。
- **可以多人共用吗？**：登录 `/admin` 管理后台，将运行模式从 `single` 改为 `multi` 并按需开启公开注册即可；完成后建议关闭公开注册。
- **忘记了同步口令怎么办？**：由于是零知识端到端加密，服务端无法找回或解密数据。如需重新开始，可在 `/admin` 删除旧账户后重新注册。
