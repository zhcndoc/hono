# 迁移到 v5

Hono v5 保持核心精简，并重组外围功能。本页列出了从 v4 升级时的破坏性变更和对应的代码更新方法。

## 仅支持 ESM {#esm-only}

`hono` 仅以 ESM 形式发布，CommonJS 构建已移除。

Node.js 要求 22.12 或更高版本。`require('hono')` 仍可使用，因为 Node.js 22.12 支持通过 `require()` 加载 ES 模块。

使用 TypeScript 时，请将 `moduleResolution` 设为 `bundler`、`node16` 或 `nodenext`。`moduleResolution: "node"`（`node10`）无法解析 `hono/cookie` 等子路径。

```diff
 {
   "compilerOptions": {
-    "moduleResolution": "node"
+    "module": "esnext",
+    "moduleResolution": "bundler"
   }
 }
```

如果 TypeScript 文件被编译为 CommonJS，请使用 `"module": "nodenext"`。使用 `"module": "node16"` 时，`import { Hono } from 'hono'` 会报告 TS1479。

## 运行时适配器独立发布 {#runtime-adapters-are-separate-packages}

`hono/<runtime>` 下的运行时适配器不再随 `hono` 打包发布。请安装对应的软件包并从中导入。

| 变更前 | 变更后 |
| ------------------------- | -------------------------- |
| `hono/aws-lambda`         | `@hono/aws-lambda`         |
| `hono/bun`                | `@hono/bun`                |
| `hono/cloudflare-workers` | `@hono/cloudflare-workers` |
| `hono/deno`               | `@hono/deno`               |
| `hono/lambda-edge`        | `@hono/lambda-edge`        |
| `hono/netlify`            | `@hono/netlify`            |
| `hono/service-worker`     | `@hono/service-worker`     |
| `hono/vercel`             | `@hono/vercel`             |

```ts
// Before
import { serveStatic } from 'hono/bun'

// After
import { serveStatic } from '@hono/bun'
```

`hono/cloudflare-pages` 已移除，且没有替代包。Cloudflare 推荐使用支持静态资源的 Workers，请在 Workers 上使用 `hono`。

`hono/adapter`（`env()` 和 `getRuntimeKey()`）仍包含在 `hono` 中。

## 非 Error 异常交由 `onError` 处理 {#non-error-throws-go-to-onerror}

处理程序或中间件抛出的非 Error 值（如字符串或普通对象）现在会包装为 `Error`，并交给 `onError` 处理（默认 500）。原始值通过 `err.cause` 提供；如果抛出的是字符串，它也会作为 `err.message`。该值不再从 `app.fetch()` 向外传播。

## 移除 `getColorEnabledAsync()` {#getcolorenabledasync-is-removed}

`getColorEnabledAsync()` 已从 `hono/utils/color` 移除。请使用 `getColorEnabled()`，并在 Cloudflare Workers 上传入绑定。`logger()` 中间件会自动处理，无需更改。

```ts
// Before
const enabled = await getColorEnabledAsync()

// After
const enabled = getColorEnabled(c.env)
```

## `c.req.query()` 可能返回 `undefined` 值 {#c-req-query-may-return-undefined-values}

由于键可能不存在，不传入键的 `c.req.query()` 和 `c.req.queries()` 现在分别返回 `Record<string, string | undefined>` 和 `Record<string, string[] | undefined>`。

```ts
// Before
const { name } = c.req.query() // string

// After
const { name } = c.req.query() // string | undefined
```

## `c.req.json()` 返回 `unknown` {#c-req-json-returns-unknown}

`c.req.json()` 现在返回 `Promise<unknown>`，此前返回 `Promise<any>`。请显式传入类型，或通过验证器使用 `c.req.valid()`。

```ts
// Before
const body = await c.req.json() // any

// After
const body = await c.req.json<{ name: string }>()
```

## 从单一来源缓存请求体 {#the-request-body-is-cached-as-one-source}

`HonoRequest` 只保留一个请求体来源（文本或字节），其余表示由该来源生成。不会再在不同的缓存值之间相互转换。

- `c.req.json()` 每次都返回同一个对象。
- 从文本重新生成字节导致长度变化时（如存在 BOM），`cloneRawRequest()` 会移除 `Content-Length` 请求头。运行时会重新设置。

## 当值无法序列化为 JSON 时，`c.json()` 会抛出异常 {#c-json-throws-for-a-value-that-is-not-json-serializable}

`c.json(undefined)` 过去返回空响应体，现在与 `Response.json()` 一样会抛出 `TypeError`。函数和符号值也同样处理。

## 所有路由器的通配符匹配规则一致 {#wildcard-matching-is-the-same-in-every-router}

在所有路由器中，路径段末尾的 `*` 都是通配符，可以匹配空字符串。`/x*y` 中位于路径段中间的 `*` 不起通配作用。仅包含 `*` 的路径段恰好匹配一个非空路径段。

| 路由 | 路径 | v5 |
| -------------- | ------------- | -------- |
| `/x*/y` | `/x/y` | 匹配 |
| `/x*/y` | `/xz/y` | 匹配 |
| `/x*/y` | `/x/z/y` | 不匹配 |
| `/x*y` | `/xay` | 不匹配 |
| `/wild/*/card` | `/wild//card` | 不匹配 |

以前，TrieRouter 和 PatternRouter 不会用 `/x*/y` 匹配 `/xz/y`。在 RegExpRouter 中，`/x*/y` 和 `/x/*` 无法同时注册，并会抛出 `UnsupportedPathError`，因此 SmartRouter 会回退到 TrieRouter。

不再支持 `/files/*/:name?` 这类紧跟在通配符之后的可选参数。以前它会被注册为 `/files/*` 和 `/files/*/:name`，其中第一条路由可以匹配任意深度。

## 签名 Cookie 的签名包含 Cookie 名称 {#signed-cookies-include-the-cookie-name-in-the-signature}

`setSignedCookie()`、`getSignedCookie()`、`serializeSigned()` 和 `parseSigned()` 现在同时对 Cookie 名称与值签名。以某个 Cookie 名称生成的签名，无法用其他名称通过验证。v4 签发的 Cookie 无法通过 v5 的验证，应用会将其视为缺失，并应重新设置。现有密钥可继续使用。

## JSX 属性接受信号 {#jsx-attributes-accept-a-signal}

内置元素的属性接受 [`hono/jsx/signal`](/docs/guides/jsx-signal) 信号。因此，`JSX.IntrinsicElements` 中属性的类型现在是 `T | SignalLike<T>`。如果从以 `JSX.IntrinsicElements` 声明类型的 props 中读取属性，请先缩小类型。

```diff
 const Link = (props: JSX.IntrinsicElements['a']) => {
-  const isExternal = props.href?.startsWith('http')
+  const isExternal = typeof props.href === 'string' && props.href.startsWith('http')
   return <a {...props} rel={isExternal ? 'noopener' : undefined} />
 }
```

## 移除已弃用的功能 {#removed-deprecated-features}

### `app.mount()`

请改用[挂载中间件](/docs/middleware/builtin/mount)。

```ts
import { mount } from 'hono/mount'

// Before
app.mount('/itty-router', ittyRouter.handle)

// After
app.all('/itty-router/*', mount(ittyRouter.handle))
```

### `app.fire()`

请改用 `@hono/service-worker` 中的 `fire()`。

```ts
import { fire } from '@hono/service-worker'

// Before
app.fire()

// After
fire(app)
```

### `c.req.matchedRoutes` 和 `c.req.routePath` {#c-req-matchedroutes-and-c-req-routepath}

请改用 `hono/route` 中的 `matchedRoutes()` 和 `routePath()`。

```ts
import { routePath } from 'hono/route'

// Before
app.get('/posts/:id', (c) => c.text(c.req.routePath))

// After
app.get('/posts/:id', (c) => c.text(routePath(c)))
```

### SSG 钩子选项 {#ssg-hook-options}

`toSSG()` 中的 `beforeRequestHook`、`afterResponseHook` 和 `afterGenerateHook` 选项已移除。请将它们作为插件通过 `plugins` 传入。用于跳过非 200 响应的 `defaultPlugin()` 仅在未传入 `plugins` 时自动应用，因此有需要时请显式添加。

```ts
import { defaultPlugin, toSSG } from 'hono/ssg'

// Before
toSSG(app, fs, { beforeRequestHook })

// After
toSSG(app, fs, { plugins: [{ beforeRequestHook }, defaultPlugin()] })
```

### 其他变更 {#others}

- Bearer Auth 中间件已移除 `noAuthenticationHeaderMessage`、`invalidAuthenticationHeaderMessage` 和 `invalidTokenMessage`。请改用 `noAuthenticationHeader.message`、`invalidAuthenticationHeader.message` 和 `invalidToken.message`。
- Serve Static 中间件移除了已经不再使用的 `pathResolve` 选项。
- SSG 助手移除了 `SSG_DISABLED_RESPONSE`。请改用 `X_HONO_DISABLE_SSG_HEADER_KEY`。
- `hono/utils/buffer` 中的 `timingSafeEqual()` 仅接受字符串。Basic Auth 和 Bearer Auth 中间件的 `hashFunction` 选项类型相应设为 `(input: string) => string | null | Promise<string | null>`。
- `getQueryStrings()` 已从 `hono/utils/url` 移除。请改用 `URL` API。
- `UnOfficalStatusCode` 已从 `hono/utils/http-status` 移除。请改用 `UnofficialStatusCode`。
- `checkOptionalParameter()` 不再从 `hono/utils/url` 导出。它是路由器的内部助手。
