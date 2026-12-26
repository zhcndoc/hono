# 最佳实践

Hono 非常灵活。你可以按照自己喜欢的方式编写应用。
然而，有一些最佳实践最好遵循。

## 使用 `defineHandler()` {#use-definehandler}

使用 `hono/handler` 中的 [`defineHandler()`](/docs/helpers/handler#definehandler) 编写处理程序。请在这里验证来自请求的数据：为各请求目标（如 `param`、`query` 或 `json`）传入一个 [Standard Schema](https://standardschema.dev/)，例如 Zod 或 Valibot 模式。验证后的值带类型，以第二个参数传入。如果验证失败，处理程序运行前便会以 `400 Bad Request` 拒绝请求。返回值会转换为 Response，因此可以返回普通对象。

```ts
import { defineHandler } from 'hono/handler'
import * as z from 'zod'

app.post(
  '/books',
  defineHandler({
    json: z.object({ title: z.string(), author: z.string() }),
  })(async (c, { json }) => {
    // `json` is `{ title: string; author: string }`
    const book = await db.books.create(json)
    c.status(201)
    return book
  })
)
```

无需验证时，只用 `defineHandler()` 即可。

```ts
app.get(
  '/books',
  defineHandler(async () => await db.books.list())
)
```

对于公共 API 等需要约束响应结构的情况，可添加 `response`。返回值会经过验证，模式会移除额外字段。

```ts
const BookSchema = z.object({ id: z.string(), title: z.string() })

app.get(
  '/books/:id',
  defineHandler({
    param: z.object({ id: z.string() }),
    response: BookSchema,
  })(async (c, { param }) => {
    // Only `id` and `title` are sent
    return await db.books.find(param.id)
  })
)
```

## 将中间件放在处理程序旁 {#put-middleware-next-to-the-handler}

针对某个处理程序的中间件（例如身份验证）应放在 `defineHandler()` 的处理程序之前。中间件的 `Env` 会传入处理程序，因此 `c.get()` 具有类型。适用于多条路由的中间件仍放在 `app.use()` 中。

```ts
import { defineHandler, defineMiddleware } from 'hono/handler'

const auth = defineMiddleware<{ Variables: { user: User } }>(
  async (c, next) => {
    c.set('user', await getUser(c))
    await next()
  }
)

app.post(
  '/books',
  defineHandler({
    json: z.object({ title: z.string() }),
  })(auth, async (c, { json }) => {
    return await db.books.create({ ...json, owner: c.get('user').id })
  })
)
```

<a id="building-a-larger-application"></a>

## 构建大型应用

使用 `app.route()` 构建较大的应用。每项资源独立放在一个文件中，包含各自的 Hono 实例和处理程序。

如果你的应用有 `/authors` 和 `/books` 端点，并且你希望将文件从 `index.ts` 分离出来，创建 `authors.ts` 和 `books.ts`。

```ts
// authors.ts
import { Hono } from 'hono'
import { defineHandler } from 'hono/handler'
import * as z from 'zod'

const app = new Hono()

app.get(
  '/',
  defineHandler(async () => await db.authors.list())
)
app.post(
  '/',
  defineHandler({ json: z.object({ name: z.string() }) })(
    async (c, { json }) => {
      c.status(201)
      return await db.authors.create(json)
    }
  )
)
app.get(
  '/:id',
  defineHandler({ param: z.object({ id: z.string() }) })(
    async (c, { param }) => await db.authors.find(param.id)
  )
)

export default app
```

```ts
// books.ts
import { Hono } from 'hono'
import { defineHandler } from 'hono/handler'
import * as z from 'zod'

const app = new Hono()

app.get(
  '/',
  defineHandler(async () => await db.books.list())
)
app.post(
  '/',
  defineHandler({ json: z.object({ title: z.string() }) })(
    async (c, { json }) => {
      c.status(201)
      return await db.books.create(json)
    }
  )
)
app.get(
  '/:id',
  defineHandler({ param: z.object({ id: z.string() }) })(
    async (c, { param }) => await db.books.find(param.id)
  )
)

export default app
```

然后，导入它们并使用 `app.route()` 挂载到路径 `/authors` 和 `/books` 上。

```ts
// index.ts
import { Hono } from 'hono'
import authors from './authors'
import books from './books'

const app = new Hono()

// 😃
app.route('/authors', authors)
app.route('/books', books)

export default app
```

处理程序增多后，可以将其从路由文件移出。使用 `defineHandler()` 定义的处理程序在其他文件中也会保留类型，因此无需将参数标注为 `Context`。在 `app.get()` 之外，处理程序无法获知应用的 `Env`。可以通过 `defineHandler<Env>()` 传入类型参数，也可用工厂创建处理程序，只需声明一次 `Env`。

```ts
// books/handlers.ts
import { createFactory } from 'hono/factory'

const factory = createFactory<Env>()

export const listBooks = factory.defineHandler(
  async () => await db.books.list()
)

export const createBook = factory.defineHandler({
  json: z.object({ title: z.string() }),
})(async (c, { json }) => {
  c.status(201)
  return await db.books.create({ ...json, owner: c.get('user').id })
})
```

```ts
// books/index.ts
import { createBook, listBooks } from './handlers'

const app = new Hono()

app.get('/', listBooks)
app.post('/', createBook)

export default app
```

### 如果你想使用 RPC 功能

上面的代码适用于常见场景。使用 `RPC` 时，可通过下方的链式写法获得正确的类型。`defineHandler()` 会让客户端获得验证后的输入类型与返回值类型。

```ts
// authors.ts
import { Hono } from 'hono'
import { defineHandler } from 'hono/handler'
import * as z from 'zod'

const app = new Hono()
  .get(
    '/',
    defineHandler(async () => await db.authors.list())
  )
  .post(
    '/',
    defineHandler({ json: z.object({ name: z.string() }) })(
      async (c, { json }) => {
        c.status(201)
        return await db.authors.create(json)
      }
    )
  )
  .get(
    '/:id',
    defineHandler({ param: z.object({ id: z.string() }) })(
      async (c, { param }) => await db.authors.find(param.id)
    )
  )

export default app
export type AppType = typeof app
```

如果你将 `app` 的类型传递给 `hc`，它将获得正确的类型。

```ts
import type { AppType } from './authors'
import { hc } from 'hono/client'

// 😃
const client = hc<AppType>('http://localhost') // Typed correctly

const res = await client.index.$post({ json: { name: 'Yusuke' } })
const author = await res.json() // The type of `db.authors.create()`
```

有关更详细的信息，请参阅 [RPC 页面](/docs/guides/rpc#using-rpc-with-larger-applications)。

## HEAD 请求最佳实践

### 理解 Hono 的 HEAD 处理方式

Hono 会自动将 HEAD 请求转换为 GET 请求，并去除响应正文。此行为内置于框架的分发层中，并且发生在路由匹配之前。

### ✅ 应当：将 GET 路由用于 HEAD 请求

```typescript
// GOOD: This GET route automatically handles HEAD requests
app.get(
  '/api/users',
  defineHandler(async (c) => {
    const users = await getUsers()
    c.header('X-Total-Count', users.length.toString())
    return users
  })
)

// HEAD /api/users will return:
// - Same headers as GET (including X-Total-Count)
// - Status 200
// - No body (null)
```

### ✅ 应当：为 HEAD 特定逻辑使用中间件

```typescript
// GOOD: Use middleware when HEAD needs different behavior
app.use('/api/resource', async (c, next) => {
  await next()

  // 在处理程序之后添加 HEAD 特定的头部
  if (c.req.method === 'HEAD') {
    c.header('X-HEAD-Processed', 'true')
    // 不要为 HEAD 计算昂贵的正文内容
    c.res = new Response(null, c.res)
  }
})
```

### ❌ 不要：尝试创建专用的 HEAD 处理程序

```typescript
// BAD: This won't work as expected
app.head('/api/users', (c) => {
  // 这个处理程序永远不会被调用
  c.header('X-Custom', 'value')
  return c.text('ignored')
})

// BAD: Using on() also won't work
app.on('HEAD', '/api/users', (c) => {
  // 在路由匹配之前仍然会被转换为 GET
})
```

### 性能考虑

- **如果你预计会有很多 HEAD 请求，避免在 GET 处理程序中进行昂贵操作**：使用中间件检测 HEAD 并跳过正文生成
- **缓存头的工作方式完全相同**：HEAD 响应遵循与 GET 相同的缓存规则
- **中间件兼容性**：大多数中间件都能与 HEAD 协同工作，但正文处理型中间件（如压缩）会自动跳过 HEAD 请求

### 测试 HEAD 请求

```typescript
// 始终同时测试 GET 和 HEAD 响应
it('正确处理 HEAD 请求', async () => {
  const getRes = await app.request('/api/users')
  const headRes = await app.request('/api/users', { method: 'HEAD' })

  expect(headRes.status).toBe(getRes.status)
  expect(headRes.headers.get('X-Total-Count')).toBe(
    getRes.headers.get('X-Total-Count')
  )
  expect(headRes.body).toBe(null)
})
```

### 注意事项

- 自动的 HEAD 转换可确保 GET 和 HEAD 响应之间的头部一致
- 此行为在所有 Hono 运行时（Cloudflare Workers、Deno、Bun、Node.js）中保持一致
- 如果你需要 HEAD 与 GET 完全不同的逻辑，考虑使用不同的端点，而不是尝试覆盖框架的 HEAD 处理方式
