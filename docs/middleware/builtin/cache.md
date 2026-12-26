# 缓存中间件

缓存中间件使用 Web 标准的 [Cache API](https://developer.mozilla.org/en-US/docs/Web/API/Cache)。

缓存中间件目前支持使用自定义域名的 Cloudflare Workers 项目和使用 [Deno 1.26+](https://github.com/denoland/deno/releases/tag/v1.26.0) 的 Deno 项目。也可用于 Deno Deploy。

Cloudflare Workers 尊重 `Cache-Control` 头并返回缓存的响应。详细信息请参阅 [Cloudflare 文档上的缓存](https://developers.cloudflare.com/workers/runtime-apis/cache/)。Deno 不尊重头信息，因此如果您需要更新缓存，则需要实现自己的机制。

有关每个平台的说明，请参阅下面的 [用法](#usage)。

## 导入

```ts
import { Hono } from 'hono'
import { cache } from 'hono/cache'
```

<a id="usage"></a>

## 用法

::: code-group

```ts [Cloudflare Workers]
app.get(
  '*',
  cache({
    cacheName: 'my-app',
    cacheControl: 'max-age=3600',
  })
)
```

```ts [Deno]
// Deno 运行时必须使用 `wait: true`
app.get(
  '*',
  cache({
    cacheName: 'my-app',
    cacheControl: 'max-age=3600',
    wait: true,
  })
)
```

:::

## 缓存与身份验证相关的响应 {#caching-authenticated-responses}

缓存由所有客户端共享，会存储任何可缓存的响应，也包括已登录用户的响应。中间件不会检查请求的 `Cookie` 头。为避免将用户专属响应放入共享缓存：

- 在身份验证中间件之后注册 `cache()`，确保未经验证的请求不会进入缓存处理。
- 为用户专属响应设置 `Cache-Control: private`（或 `no-store`）。中间件不会存储它们。
- 或使用 `vary` 选项，例如 `vary: 'Cookie'`，为每个 Cookie 值单独缓存响应。

```ts
app.use('/api/*', auth)
app.get(
  '/api/*',
  cache({
    cacheName: 'my-app',
    cacheControl: 'max-age=60',
    vary: 'Cookie',
  })
)
```

## 对缓存的响应返回 304 {#returning-304-for-cached-responses}

命中缓存时，直接返回存储的响应。即使 ETag 匹配，带 `If-None-Match` 的请求也会收到 `200` 及完整响应体。若要返回 `304 Not Modified`，请在缓存中间件之前注册 [ETag 中间件](/docs/middleware/builtin/etag)。

```ts
import { etag } from 'hono/etag'

app.use(etag())
app.get(
  '*',
  cache({
    cacheName: 'my-app',
    cacheControl: 'max-age=3600',
  })
)
```

## 缓存 QUERY 请求 {#caching-query-requests}

缓存中间件也会缓存 [QUERY](https://www.rfc-editor.org/rfc/rfc10008.html) 请求的响应。根据 RFC 10008，QUERY 请求的缓存键包含请求内容及其表示元数据的摘要，因此请求体不同的请求会分别缓存。

请求体超过 `maxQueryBodySize`（默认 64 KiB）的 QUERY 请求不会使用缓存。

::: info
为实现此功能，缓存条目存放在采用 `/.hono/cache?__hono_cache_key=...` 格式的内部键下。如果直接通过 Cache API 清除缓存条目，例如使用原始请求 URL 调用 `caches.delete()`，就需要更新相应逻辑。这适用于所有请求方法，包括 GET。
:::

## 选项

### <Badge type="danger" text="必需" /> cacheName: `string` | `(c: Context) => string` | `Promise<string>`

缓存的名称。可用于存储具有不同标识符的多个缓存。

### <Badge type="info" text="可选" /> wait: `boolean`

一个布尔值，指示 Hono 是否应在继续请求之前等待 `cache.put` 函数的 Promise 解析。_在 Deno 环境中必须为 true_。默认为 `false`。

### <Badge type="info" text="可选" /> cacheControl: `string`

`Cache-Control` 头的指令字符串。有关更多信息，请参阅 [MDN 文档](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control)。当未提供此选项时，不会向请求添加 `Cache-Control` 头。

### <Badge type="info" text="可选" /> vary: `string` | `string[]`

设置响应中的 `Vary` 头。如果原始响应头已包含 `Vary` 头，则合并值，移除任何重复项。将其设置为 `*` 将导致错误。有关 Vary 头及其对缓存策略影响的更多详细信息，请参阅 [MDN 文档](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Vary)。

### <Badge type="info" text="可选" /> keyGenerator: `(c: Context) => string | Promise<string>`

为 `cacheName` 缓存存储中的每个请求生成键。可以根据请求参数或上下文参数缓存数据。默认使用 `c.req.url`。对于 QUERY 请求，键还包含请求内容及其表示元数据的摘要。

### <Badge type="info" text="可选" /> maxQueryBodySize: `number`

可缓存的 QUERY 请求体大小上限，以字节为单位。请求体更大的 QUERY 请求不会使用缓存。默认为 `65536`（64 KiB）。

### <Badge type="info" text="可选" /> cacheableStatusCodes: `number[]`

应缓存的状态码数组。默认为 `[200]`。使用此选项缓存具有特定状态码的响应。

```ts
app.get(
  '*',
  cache({
    cacheName: 'my-app',
    cacheControl: 'max-age=3600',
    cacheableStatusCodes: [200, 404, 412],
  })
)
```

### <Badge type="info" text="可选" /> onCacheNotAvailable: `((reason: string) => void | Promise<void>)` | `false`

当全局作用域中没有 Cache API，或 QUERY 缓存无法使用 Web Crypto 时，通过回调函数或 `false` 控制行为。调用回调时会传入具体原因。默认通过 `console.log` 记录原因。可传入自定义函数处理，或设置 `false` 完全关闭该日志。

```ts
// 自定义日志记录
app.use(
  cache({
    cacheName: 'my-app-v1',
    onCacheNotAvailable: () => {
      console.log('自定义日志：Cache API 不可用。')
    },
  })
)
```

```ts
// 抑制日志记录
app.use(
  cache({
    cacheName: 'my-app-v1',
    onCacheNotAvailable: false,
  })
)
```
