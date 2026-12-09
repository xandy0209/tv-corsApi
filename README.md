# CORSAPI · API 中转代理服务

基于 **Cloudflare Workers**（可选 Netlify Edge Functions）的通用 API 中转代理。LunaTV / MoonTV 配套后端。

源码：[`_worker.js`](./_worker.js)（单文件，Worker 与 Edge Function 共用）

---

## 线上地址

```
https://corsapi.xandy.dpdns.org
```

- 自定义域名：`corsapi.xandy.dpdns.org`（已绑定，zone `xandy.dpdns.org`）
- `workers.dev` 地址：`https://tv-corsapi.k6wmw4xgbr.workers.dev`（同时保留，两者指向同一份 Worker）
- 代理前缀按请求域名动态生成，用哪个域名访问，订阅里的 `api` 字段就是哪个前缀

| 端点 | 用途 |
| --- | --- |
| `/` | 介绍首页（深色 + 绿主色），按当前域名动态生成示例 |
| `/health` | 健康检查，返回 `OK` |
| `/?url=<目标>` | 通用 API 代理 |
| `/m3u8?url=<目标>` | M3U8 代理，重写 `.ts` / `.key` / `MAP` 子链接 |
| `/p/<源标识>?url=<目标>` | 源专属路径，避免不同源缓存冲突 |
| `/?errors&limit=10` | 查看错误日志 |

---

## 特性

- **全方法 HTTP 代理** — GET / POST / PUT / DELETE 等，自动转发 headers 与 body
- **M3U8 端点重写** — `/m3u8?url=...` 把播放列表里的分片、加密 key、MAP、媒体轨道全部回环到 worker，绕开原站 CDN 限速
- **M3U8 KV 缓存** — 改写后的 m3u8 缓存到 Workers KV，5 分钟复用，大幅降低 worker CPU 与出口流量
- **HTTP/3 (QUIC) Alt-Svc** — 响应头带 `Alt-Svc: h3=":443"`，客户端自动升级 QUIC
- **完整 CORS** — `Access-Control-*` 全套响应头，前端可直连
- **防自环** — 阻止 worker 调用自身
- **9 秒超时保护** — 避免悬挂
- **参数透传** — 除 `url` 外的 query 参数自动追加到目标 URL
- **bgm.tv fallback** — 对 `api.bgm.tv` / `lain.bgm.tv` 自动补 `App/Version (URL)` 格式 UA 与 Referer，避免上游 400/403

---

## 使用方法

### 通用代理

```
GET https://corsapi.xandy.dpdns.org/?url=https://example.com/api
```

### M3U8 代理

```
GET https://corsapi.xandy.dpdns.org/m3u8?url=https://example.com/index.m3u8
```

返回的 m3u8 中所有 `.ts` / `.m3u8` / `.key` 子链接都会被替换为 worker 地址，播放器拉取时按改写后的链接走 worker。

### Query 参数自动转发

```
请求: https://corsapi.xandy.dpdns.org/?url=https://example.com/list&page=1&limit=10
转发: https://example.com/list?page=1&limit=10
```

---

## 缓存

绑了 KV 命名空间后，m3u8 改写结果缓存 5 分钟：

| 请求 | 响应头 | 说明 |
| --- | --- | --- |
| 首次 | `X-Cache: MISS` | 拉源 + 解析 + 重写，后台异步写 KV |
| 5 分钟内重复 | `X-Cache: HIT` | 直接返回 KV 内容，毫秒级 |
| 加 `?nocache=1` | `X-Cache: BYPASS` | 跳过 KV 强制拉源，不写入 |

未绑 KV 时自动跳过缓存，功能完全正常，只是没有加速。

### 绑定 KV

1. Workers KV → Create namespace
2. Worker 设置 → Bindings → Add → KV namespace
3. **变量名填 `KV`**
4. 重新部署

---

## 部署

### Cloudflare Workers

把 `_worker.js` 全部内容贴进 Workers 在线编辑器，保存并部署。也可在本地用 wrangler：

```bash
npm install
npx wrangler deploy
```

### Netlify Edge Functions

仓库含 `netlify.toml` 与 `netlify/edge-functions/`，导入到 Netlify 即可，与 CF Worker 共用同一份 `_worker.js`。Netlify 无 KV 时自动跳过缓存；免费版 CPU 50ms/请求，上游慢时建议把 `_worker.js` 里 `9000` 调小，否则 9 秒超时会先被平台截断。

---

## 修改超时

`_worker.js`：

```javascript
const timeoutId = setTimeout(() => controller.abort(), 9000) // 默认 9 秒
```

---

## bgm.tv fallback 头说明

`api.bgm.tv` v0 API 严格校验 `User-Agent` 必须是 `App/Version (URL)` 格式，Chrome 标准 UA 会被返 400；`lain.bgm.tv` 图片服务对 `Referer` 也有要求。

Worker 在 `applyDefaultHeadersForUpstream()` 里按目标域名补：

| 域名 | User-Agent | Referer |
| --- | --- | --- |
| `api.bgm.tv` | `LunaTV-Mobile/1.0 (https://github.com/djsevenx1/LunaTV-Mobile)` | `https://bgm.tv/` |
| `lain.bgm.tv` | 同上 | 同上 |
| `bgm.tv` / `*.bgm.tv` | 同上 | 同上 |

客户端带了这些头就透传，没带就补上。

---

## 注意事项

- **Workers 免费版** 每日 10 万次请求，KV 命名空间配额独立
- **Netlify Edge Functions 免费版** 每月 100 万次、CPU 50ms/请求
- **超时** 默认 9 秒，改 `_worker.js` 里 `9000` 那个数字
- **防递归** 自动检测并阻止 worker 调自身
- **KV 缓存可选** 没绑 KV 直接走 fetch，功能不受影响

---

## 许可证

MIT License
