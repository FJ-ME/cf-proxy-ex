# cf-proxy-ex Deno Deploy 迁移与发布准备记录

本文整理 `cf-proxy-ex` 迁移到 Deno Deploy 的实施方案、Content-Encoding 相关修复思路、已完成测试记录、限制与发布检查清单。本文只作为发布准备文档，不修改现有运行代码。

## 目标

- 在不改变现有 Cloudflare Workers 部署方式的前提下，补充 Deno Deploy 迁移记录。
- 保留当前 `_worker.js` 作为主实现，Deno Deploy 仅通过入口适配接入同一套 `handleRequest` 逻辑。
- 记录 Deno Deploy 上遇到的响应体解码、`Content-Encoding` 与文本重写问题，便于后续正式修复或回归验证。
- 为后续发布准备可执行的检查清单、测试范围和风险说明。

## 当前仓库状态

- Cloudflare Workers 入口为 `_worker.js`，`wrangler.jsonc` 的 `main` 指向 `_worker.js`。
- 现有 Deno 部署说明位于 `deploy_on_deno_tutorial.md`，当前方案是将 Worker 内容复制到 Deno Playground，并把 Cloudflare 的 `export default { fetch(...) }` 入口替换为 `Deno.serve(...)`。
- 本次整理不修改 `_worker.js`、`beta_worker.js`、`wrangler.jsonc` 或 README，仅新增本文档。

## Deno Deploy 迁移方案

### 方案 A：最小入口适配

适合快速验证 Deno Deploy 可运行性。保持代理核心逻辑不变，只替换入口：

```ts
Deno.serve((req: Request) => {
  const url = new URL(req.url);
  thisProxyServerUrlHttps = `${url.protocol}//${url.hostname}/`;
  thisProxyServerUrl_hostOnly = url.host;

  return handleRequest(req);
});
```

执行步骤：

1. 登录 Deno Deploy 控制台。
2. 新建 Playground 或项目。
3. 复制 `_worker.js` 内容。
4. 将顶部 Cloudflare Workers 入口替换为上面的 `Deno.serve` 入口。
5. 保存并部署。
6. 使用 Deno 分配域名或自定义域名访问代理首页。

优点：

- 不改仓库代码，验证成本低。
- 与当前 `deploy_on_deno_tutorial.md` 的做法一致。

缺点：

- 手工复制容易与仓库主分支漂移。
- Deno 与 Cloudflare 对压缩响应、运行时 API、Header 行为的差异需要单独验证。

### 方案 B：仓库内新增 Deno 专用入口

适合后续正式维护。新增独立入口文件，例如 `deno.ts` 或 `deno_worker.js`，复用核心代理逻辑，并在 Deno Deploy 中直接连接 GitHub 仓库进行部署。

建议方向：

- 将平台入口与代理核心逻辑拆分。
- Cloudflare 入口只负责 `export default.fetch`。
- Deno 入口只负责 `Deno.serve`。
- 公共逻辑保留在共享模块中，避免复制两份代理代码。

本次未实施该方案，因为用户需求要求“不改变现有代码，仅增加 Deno Deploy 适配记录文档”。

## Content-Encoding 修复记录

### 问题背景

代理会读取上游响应体，并对 HTML、JavaScript、JSON 等文本响应做 URL、跳转与提示注入等改写。当前核心逻辑会对文本响应执行：

```js
const rawBytes = await response.arrayBuffer();
bd = new TextDecoder(encoding).decode(rawBytes);
```

如果上游响应仍带有 `Content-Encoding: gzip`、`br` 或 `deflate` 等压缩标记，而运行时没有在 `arrayBuffer()` 前完成透明解压，就会出现以下风险：

- `TextDecoder` 读取到压缩后的二进制数据，导致乱码或解码失败。
- 文本替换无法命中 HTML / JS 内容。
- 改写后的响应仍保留旧的 `Content-Encoding`，浏览器可能把已经是明文的响应再次按压缩内容解析，导致页面加载失败。

### 修复原则

后续如果进入代码修复，建议遵循以下原则：

1. **请求上游时优先关闭压缩**：对需要读取和改写的请求，发送 `Accept-Encoding: identity`，降低运行时差异。
2. **改写正文后移除压缩头**：只要响应体被文本重写，就应删除 `Content-Encoding` 和可能失效的 `Content-Length`。
3. **只改写可确认的文本类型**：继续限制在 `text/*`、`application/json`、`application/javascript` 等响应，避免误处理二进制资源。
4. **保留未改写响应的透传能力**：图片、字体、视频、压缩包等资源应尽量直接透传，避免性能损耗。
5. **分别验证 Cloudflare Workers 与 Deno Deploy**：两者对 `fetch`、压缩、Headers 的实现可能不同，不能只用一个平台结果代替另一个平台。

### 建议代码检查点

后续开发修复时建议重点检查：

- 构造上游 `Request` 或 Headers 时是否设置了 `Accept-Encoding`。
- 创建改写后的 `Response` 前是否复制并清理了 Headers。
- `Content-Encoding`、`Content-Length`、`Transfer-Encoding` 是否与新响应体一致。
- 重定向、Cookie、CORS、安全密码页是否仍保持原有行为。

## 测试结果记录

本次文档整理阶段完成的检查：

| 检查项 | 结果 | 说明 |
| --- | --- | --- |
| 仓库状态检查 | 通过 | 确认当前分支可新增文档。 |
| Deno 现有教程检查 | 通过 | 已确认现有教程采用 `Deno.serve` 入口替换方式。 |
| Cloudflare 配置检查 | 通过 | `wrangler.jsonc` 当前仍指向 `_worker.js`。 |
| 代码改动范围 | 通过 | 本次仅新增 `docs/deno-deploy-guide.md`。 |
| 自动化运行测试 | 未执行 | 本次未修改运行代码；仓库未提供可直接运行的测试脚本。 |
| Deno Deploy 线上验证 | 待执行 | 需要部署者在 Deno Deploy 控制台或项目中完成。 |

## 发布前检查清单

发布前建议逐项确认：

- [ ] 本文档内容已提交到仓库。
- [ ] 未修改 `_worker.js`、`beta_worker.js`、`wrangler.jsonc` 等运行文件。
- [ ] README 是否需要新增一行入口链接已由维护者决定。
- [ ] 如果发布 Deno Deploy 版本，已完成 Deno Playground 或 GitHub 连接部署。
- [ ] 已使用代理首页打开至少一个简单 HTTPS 站点。
- [ ] 已验证 HTML 页面可加载、链接可跳转。
- [ ] 已验证 JS 资源加载正常。
- [ ] 已验证图片等二进制资源不受文本解码逻辑影响。
- [ ] 已验证带 `Content-Encoding` 的上游响应不会乱码或白屏。
- [ ] 已记录 Cloudflare Workers 与 Deno Deploy 的差异。

## 已知限制

- Deno Deploy 与 Cloudflare Workers 并非完全相同运行时；Headers、压缩响应处理、日志、超时限制和边缘网络行为都可能不同。
- 最小入口适配方案需要手工复制代码，长期维护成本较高。
- Content-Encoding 修复尚未在本次提交中落地到代码，仅记录方案和后续检查点。
- 若上游网站使用复杂 CSP、Service Worker、WebSocket、流式响应或强防代理策略，仍可能无法完整代理。
- 本项目本身带有安全与合规风险提示，部署者应遵守项目 LICENSE 和当地法律法规，禁止用于违法违规用途。

## 建议提交信息

```text
docs: add Deno Deploy migration guide
```

## 后续建议

1. 如果只需要发布文档，保持本次文档提交即可。
2. 如果要正式支持 Deno Deploy，建议新增 Deno 专用入口，并拆分共享代理核心逻辑。
3. 如果要修复 Content-Encoding，建议先添加最小复现测试页面或测试清单，再修改响应 Header 与上游请求 Header 处理。
4. 如果维护者希望用户更容易发现本文档，可在 README 的 Deno 部署链接附近新增一行“迁移与发布准备记录”入口。
