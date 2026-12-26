# 挂载中间件

挂载中间件可以将使用其他框架构建的应用挂载到 Hono 应用中。

## 导入 {#import}

```ts twoslash
import { Hono } from 'hono'
import { mount } from 'hono/mount'
```

## 用法 {#usage}

使用 `app.all()` 将中间件注册在以 `/*` 结尾的路径下：

```ts
import { Router as IttyRouter } from 'itty-router'

// Create itty-router application
const ittyRouter = IttyRouter()

// Handle `GET /itty-router/hello`
ittyRouter.get('/hello', () => new Response('Hello from itty-router'))

const app = new Hono()

app.all('/itty-router/*', mount(ittyRouter.handle))
```

默认情况下，被挂载的应用收到一个新的 `Request`，其 URL 已去除匹配的路径前缀。对 `/itty-router/hello` 的请求到达 itty-router 时，路径为 `/hello`。

通过 `handler(request, c.env, c.executionCtx)` 调用被挂载的应用，参数与 Cloudflare Workers 的 `fetch` 处理程序相同。可用 `optionHandler` 传入不同的参数。

## 选项 {#options}

可以传入函数或对象作为第二个参数。

### <Badge type="info" text="可选" /> optionHandler: `(c: Context) => unknown`

返回紧随 `Request` 传给被挂载应用的参数。数组会展开为多个参数。可直接将该函数作为第二个参数传入：

```ts twoslash
import { Hono } from 'hono'
import { mount } from 'hono/mount'
const app = new Hono()
const anotherApp = (request: Request, ...args: unknown[]) =>
  new Response(request.url)
// ---cut---
// Call `anotherApp(request, c.env)`
app.all(
  '/app/*',
  mount(anotherApp, (c) => c.env)
)

// Call `anotherApp(request, c.env, c.executionCtx)`
app.all(
  '/app/*',
  mount(anotherApp, {
    optionHandler: (c) => [c.env, c.executionCtx],
  })
)
```

### <Badge type="info" text="可选" /> replaceRequest: `((originalRequest: Request) => Request) | false`

控制传给被挂载应用的 `Request`：

```ts twoslash
import { Hono } from 'hono'
import { mount } from 'hono/mount'
const app = new Hono()
const anotherApp = (request: Request, ...args: unknown[]) =>
  new Response(request.url)
// ---cut---
// `/legacy/users` reaches the mounted application as `/api/users`
app.all(
  '/legacy/*',
  mount(anotherApp, {
    replaceRequest: (req) => {
      const url = new URL(req.url)
      url.pathname = url.pathname.replace(/^\/legacy/, '/api')
      return new Request(url, req)
    },
  })
)
```

若要原样传入原始 `Request`，可将它设置为 `false`，即 `(req) => req` 的简写：

```ts twoslash
import { Hono } from 'hono'
import { mount } from 'hono/mount'
const app = new Hono()
const anotherApp = (request: Request, ...args: unknown[]) =>
  new Response(request.url)
// ---cut---
app.all(
  '/app/*',
  mount(anotherApp, {
    replaceRequest: false,
  })
)
```
