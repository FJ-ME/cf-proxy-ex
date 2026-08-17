# Deno Deploy 突发异常故障修复记录

本文记录一次 `cf-proxy-ex` 长期部署于 Deno Deploy、原本可正常使用，但在近期未主动修改项目代码的情况下突然运行异常的故障处理结论。本文不是 Deno Deploy 从零部署教程；从零部署入口替换步骤仍以仓库根目录的 `deploy_on_deno_tutorial.md` 为准。

## 结论摘要

- 本次故障的有效修复措施是在返回被改写后的响应前，删除已经失效的 `Content-Encoding` 与 `Content-Length` 响应头。
- 该修复已验证可以让核心需求站点 `duck.ai` 至少恢复代理访问，并已完成该站点的功能验证。
- 该修复不是生产级通用修复；它只应作为 Deno Deploy 上遇到同类故障时的参考措施。
- 本次不继续投入更多 Deno Deploy 兼容性改造，因为已恢复目标站点的最低可用状态。

## 故障背景

已有实例长期部署在 Deno Deploy，且此前可正常使用。在未修改项目代码、未调整部署配置的情况下，近期突然出现代理页面运行异常。

从现象看，该问题与代理对上游响应体进行读取、改写后，仍保留原始压缩与长度相关响应头有关。尤其是在 Deno Deploy 运行时行为发生变化，或上游响应压缩处理方式发生变化时，改写后的响应体与旧 Header 不再匹配，浏览器或运行时可能继续按旧的 `Content-Encoding` / `Content-Length` 解释响应，进而导致页面异常、加载失败或响应不完整。

## 最终修复措施

在 `_worker.js` 中找到最终返回改写响应的位置：

```js
return modifiedResponse;
```

在该语句前增加以下两行：

```js
modifiedResponse.headers.delete("Content-Encoding");
modifiedResponse.headers.delete("Content-Length");
```

修复后的关键代码形态如下：

```js
  if (!hasProxyHintCook) {


    //设置content立刻过期，防止多次弹代理警告（但是如果是Content-no-change还是会弹出）


    modifiedResponse.headers.set("Cache-Control", "max-age=0");


  }


  modifiedResponse.headers.delete("Content-Encoding");
  modifiedResponse.headers.delete("Content-Length");


  return modifiedResponse;
```

## 为什么删除这两个 Header

### `Content-Encoding`

`cf-proxy-ex` 会读取部分文本响应并修改响应体，例如 HTML、JavaScript 或其它需要替换 URL 的文本内容。一旦响应体被代理改写，原始上游返回的压缩状态就不再可靠。

如果改写后的正文已经是明文，但响应头仍声明：

```http
Content-Encoding: gzip
```

或：

```http
Content-Encoding: br
```

浏览器可能继续尝试按压缩内容解码明文响应，从而导致页面损坏、乱码、白屏或加载失败。

### `Content-Length`

代理改写正文后，响应体字节长度通常已经改变。继续保留上游原始 `Content-Length` 会让浏览器或运行时认为响应长度仍是旧值，可能造成截断、挂起、加载异常或其它不可预测行为。

因此，只要返回的是已经被修改过的 `modifiedResponse`，就应删除旧的 `Content-Length`，让运行时重新以实际响应体生成传输长度。

## 验证结果

### 已恢复的核心需求

Redeploy 后，`duck.ai` 至少可以通过代理访问，并已完成核心功能验证。

该结果说明：对于本次目标实例和目标站点，删除 `Content-Encoding` 与 `Content-Length` 是有效修复措施。

### 仍存在的问题

该修复后的 Deno Deploy 版本仍存在明显限制：

- `duck.ai` 首次进入与完成加载速度极慢，可能需要数分钟。
- 缓存完成后的日常使用预计问题较小，但首次加载体验不佳。
- Wikipedia / Google 返回 Deno 报错页：`Sorry, there was an issue loading this page`、`500 Internal Server Error`、`INTERNAL_SERVER_ERROR An internal server error occurred`。
- GitHub 无响应。

因此，该修复只代表“目标站点已恢复到可接受的最低可用状态”，不代表 Deno Deploy 部署方式已经对所有网站稳定可用。

## 适用范围

适合参考本修复的情况：

- 项目已经长期部署在 Deno Deploy。
- 此前运行正常，但近期在没有修改代码的情况下突然异常。
- 代理会改写上游文本响应体。
- 异常表现疑似与压缩响应、正文长度、页面白屏、加载失败或资源解析异常有关。
- 主要目标是恢复少数特定站点，而不是追求通用代理能力。

不适合把本修复视为完整解决方案的情况：

- 需要保证 Wikipedia、Google、GitHub 等复杂站点全部稳定可用。
- 需要生产级性能、稳定性和跨站点兼容性。
- 需要系统性修复 Deno Deploy 与 Cloudflare Workers 的运行时差异。
- 需要处理 WebSocket、流式响应、复杂 CSP、Service Worker 或站点级反代理策略。

## 发布与维护建议

- 若只是为了恢复 `duck.ai` 等少数目标站点，可以采用上述两行 Header 删除修复。
- 若需要正式维护 Deno Deploy 版本，应另行拆分平台入口与核心代理逻辑，并针对 Deno Deploy 单独测试压缩、Header、Cookie、重定向和超时行为。
- 若要继续提升通用兼容性，应增加针对典型站点的回归验证清单，而不是仅凭单站点可用性判断修复完成。
- 本记录仅固定本次已验证的故障处理经验；后续是否把修复直接合入运行代码，应由维护者根据实际维护目标决定。

## 本次文档变更范围

本次仅重写 `docs/deno-deploy-guide.md`，将文档目标从通用 Deno Deploy 迁移说明调整为“Deno Deploy 长期正常实例突发异常的已验证故障修复记录”。本次仍不修改 `_worker.js`、`beta_worker.js`、`wrangler.jsonc` 或其它运行代码。
