# 方法不允许中间件

请求路径与注册路由匹配但请求方法不受支持时，方法不允许中间件会返回带 `Allow` 响应头的 `405 Method Not Allowed` 响应。未使用该中间件时，Hono 在这种情况下会返回 `404 Not Found`。

## 导入 {#import}

```ts
import { Hono } from 'hono'
import { methodNotAllowed } from 'hono/method-not-allowed'
```

## 用法 {#usage}

```ts
const app = new Hono()

app.use(methodNotAllowed({ app }))

app.get('/hello', (c) => c.text('Hello!'))
app.post('/hello', (c) => c.text('Posted!'))

// PUT /hello -> 405 Method Not Allowed
// Allow: GET, HEAD, POST
```

可以通过 `onMethodNotAllowed` 选项自定义响应：

```ts
app.use(
  methodNotAllowed({
    app,
    onMethodNotAllowed: (c, methods) =>
      c.json({ error: 'Method Not Allowed' }, 405, {
        Allow: methods.join(', '),
      }),
  })
)
```

## 选项 {#options}

### <Badge type="danger" text="必需" /> app: `Hono`

应用使用的 Hono 实例。中间件会从其已注册的路由中收集每个路径允许的方法。

### <Badge type="info" text="可选" /> onMethodNotAllowed: `(c: Context, allowedMethods: string[]) => Response | Promise<Response>`

生成响应及其 `Allow` 响应头。默认会返回 `405 Method Not Allowed` 响应，并在 `Allow` 中列出所允许的方法。
