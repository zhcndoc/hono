# 处理程序助手

处理程序助手提供函数，用于定义带有正确 TypeScript 类型的处理程序和中间件。

## 导入 {#import}

```ts
import { Hono } from 'hono'
import {
  composeHandlers,
  defineHandler,
  defineMiddleware,
} from 'hono/handler'
```

## `defineHandler()` <Badge style="vertical-align: middle;" type="warning" text="实验性" /> {#definehandler}

`defineHandler()` 用于定义处理程序。处理程序的返回值会转换为 Response，因此可以返回普通对象或字符串。

```ts
import { defineHandler } from 'hono/handler'

app.get(
  '/ping',
  defineHandler(() => ({ pong: true }))
)
```

返回值按照以下规则转换：

| 返回值 | 响应 |
| --------------------- | --------------------- |
| 对象 | JSON，等同于 `c.json()` |
| 字符串或 JSX | HTML，等同于 `c.html()` |
| `null` 或 `undefined` | `204 No Content` |
| `Response` | 原样返回 |

若要设置状态码，请在返回之前调用 `c.status()`。状态码不会进入类型，因此若要在 [RPC](/docs/guides/rpc) 客户端的类型中包含状态码，请返回 `c.json()`。

```ts
app.post(
  '/users',
  defineHandler((c) => {
    c.status(201)
    return { id: '1' }
  })
)
```

### 中间件 {#middleware}

将中间件传在处理程序之前。中间件先运行，其 `Env` 类型会传入处理程序，因此 `c.get()` 具有类型。

```ts
const auth = defineMiddleware<{ Variables: { user: User } }>(
  async (c, next) => {
    c.set('user', await getUser(c))
    await next()
  }
)

app.get(
  '/me',
  defineHandler(auth, (c) => c.get('user')) // `User`
)
```

### 验证 {#validation}

传入选项对象可在处理程序运行前验证请求。每个选项是用于一个请求目标的 [Standard Schema](https://standardschema.dev/)，例如 Zod 或 Valibot 模式，请求目标可以是 `param`、`query`、`header`、`cookie`、`form`、`json` 或 `body`。验证后的值作为第二个参数传给处理程序，也可经由 `c.req.valid()` 获取。

```ts
import * as z from 'zod'

app.post(
  '/users/:id',
  defineHandler({
    param: z.object({ id: z.string() }),
    query: z.object({ page: z.coerce.number() }),
    json: z.object({ name: z.string() }),
  })((c, { param, query, json }) => {
    return { id: param.id, page: query.page, name: json.name }
  })
)
```

`body` 是 JSON 或表单格式的请求体。框架根据请求的 `Content-Type` 读取它，所以一个处理程序可同时接受两种格式。验证后的值通过 `body` 传入。

```ts
app.post(
  '/posts',
  defineHandler({
    body: z.object({ title: z.string() }),
  })((c, { body }) => {
    return { title: body.title }
  })
)
```

其他站点也可以发送表单，因此请将 [CSRF 防护中间件](/docs/middleware/builtin/csrf)与 `body` 搭配使用。

添加 `response` 可验证返回值。返回值会经过验证，由模式转换后以 JSON 返回。启用 `response` 时，处理程序只能返回与模式输入类型相符的值，或 `c.redirect()` 等非 JSON 的 `Response`。

```ts
app.get(
  '/users/:id',
  defineHandler({
    param: z.object({ id: z.string() }),
    response: z.object({ id: z.string(), name: z.string() }),
  })(async (c, { param }) => {
    return await findUser(param.id)
  })
)
```

请求验证失败时，处理程序不会运行，响应为 `400 Bad Request`，并包含所有验证失败目标的问题，但不会包含输入值。

```json
{
  "error": "Validation failed",
  "issues": [
    {
      "slot": "json",
      "issues": [
        {
          "message": "Invalid input: expected string, received number",
          "path": "name"
        }
      ]
    }
  ]
}
```

返回值验证失败时，响应为 `500 Internal Server Error`，响应体为 `{ "error": "Response validation failed" }`，不会包含具体问题。

两种情况都抛出 [`HTTPException`](/docs/api/exception)，因此可以在 `app.onError()` 中自定义响应。原始问题位于 `err.cause.issues`。

```ts
app.onError((err, c) => {
  if (err instanceof HTTPException && err.status === 400) {
    console.log(err.cause) // { issues: [{ slot: 'json', issues: [...] }] }
    return c.json({ message: 'Bad Request' }, 400)
  }
  return c.text('Internal Server Error', 500)
})
```

也可以传入函数来代替模式。函数接收待验证的值和 Context，返回值用作验证后的值。如果函数返回 `Response`，便会直接发送该响应，处理程序不会运行。

```ts
app.get(
  '/search',
  defineHandler({
    query: (value, c) => {
      const q = value.q
      if (typeof q !== 'string') {
        return c.text('q is required', 400)
      }
      return { q }
    },
  })((c, { query }) => ({ results: search(query.q) }))
)
```

这里也可在处理程序前传入中间件，其运行早于验证。

```ts
app.post(
  '/users',
  defineHandler({ json: UserSchema })(auth, (c, { json }) => {
    return createUser(c.get('user'), json)
  })
)
```

验证后的输入与响应会由 [RPC](/docs/guides/rpc) 客户端推断。启用 `response` 后，响应类型为模式的输出类型，不包括失败响应。

```ts
const client = hc<typeof app>('http://localhost')

const res = await client.users[':id'].$post({
  param: { id: '1' },
  json: { name: 'Hono' },
})
const user = await res.json() // { id: string; name: string }
```

### 为 Context 标注类型 {#typing-the-context}

未使用中间件时，将 `Env` 和路径作为类型参数传入。

```ts
type Env = {
  Variables: {
    user: User
  }
}

app.get(
  '/users/:id',
  defineHandler<Env, '/users/:id'>((c) => {
    c.get('user') // `User`
    c.req.param('id') // `string`
    return c.get('user')
  })
)
```

若只想设置一次 `Env`，请用 [`factory.defineHandler()`](/docs/helpers/factory#factory-definehandler)。

### `respondWith()`

用 `defineHandler()` 定义的处理程序提供 `respondWith()`。它返回同一个处理程序，由传入的函数把值转换为 Response。这样一个处理程序就能提供 JSON API 和页面。

```tsx
const loader = defineHandler(async () => {
  return { books: await db.books.list() }
})

app.get('/api/books', loader)
app.get(
  '/books',
  loader.respondWith((c, value) =>
    c.html(<Books books={value.books} />)
  )
)
```

两条路由都会运行该处理程序的中间件和验证。

## `defineMiddleware()`

`defineMiddleware()` 用于定义带类型的中间件。

```ts
import { defineMiddleware } from 'hono/handler'

const messageMiddleware = defineMiddleware(async (c, next) => {
  await next()
  c.res.headers.set('X-Message', 'Good morning!')
})
```

提示：如果你想获取像 `message` 这样的参数，你可以像下面这样将其创建为一个函数。

```ts
const messageMiddleware = (message: string) => {
  return defineMiddleware(async (c, next) => {
    await next()
    c.res.headers.set('X-Message', message)
  })
}

app.use(messageMiddleware('Good evening!'))
```

## `composeHandlers()` <Badge style="vertical-align: middle;" type="warning" text="实验性" />

`composeHandlers()` 将中间件和处理程序组合成一个处理程序。与 `defineHandler()` 一样，中间件的 `Env` 类型会传入处理程序，但处理程序仍照常返回 Response。

```ts
import { composeHandlers } from 'hono/handler'

const handler = composeHandlers(auth, logger(), (c) => {
  return c.json({ user: c.var.user })
})

app.get('/me', handler)
```

应用会逐个注册中间件和处理程序，因此它们的运行方式与 `app.get('/me', auth, logger(), (c) => ...)` 一致。
