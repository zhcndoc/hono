# InferDI

使用 [InferDI](https://github.com/inferdi/inferdi) 时，每个服务只需注册一次，TypeScript 就会在 Hono 处理程序中推断类型。本例中，`await c.var.di.getAsync('users')` 会返回 `UserService`，无需为 Hono 单独声明一组服务类型。

[`@inferdi/hono`](https://www.npmjs.com/package/@inferdi/hono) 中间件为每个请求创建一个作用域，并通过 `c.var.di` 提供。默认情况下，下游中间件完成后会清理这个作用域。

## 安装 {#installation}

```bash
npm install @inferdi/inferdi@7 @inferdi/hono@7 hono@4
```

InferDI 需要 TypeScript 5.2 或更高版本，并须打开严格模式。对于 Node.js，适配器要求 Node.js 16.9 或更高版本，且宿主需提供 Fetch API。也请检查你的服务器适配器对 Node.js 的版本要求。本例还使用了全局的 `crypto.randomUUID()`。

> [!NOTE] InferDI 也可从 JSR 获取。在 Deno 上运行 `deno add jsr:@inferdi/inferdi@7 jsr:@inferdi/hono@7 npm:hono@4`。

## 开始使用 {#getting-started}

### 1. 创建容器 {#_1-build-the-container}

`/users/:id` 路由在各请求之间共享数据库连接。每个请求都会获得自己的 `UserService`，内含请求 ID 和可选的用户 ID。将这些值放入 `RequestContext`，可使服务独立于 Hono 的 `Context`。

InferDI 无需装饰器、反射或运行时依赖即可进行依赖注入。它会根据 `['config']` 推断工厂的 `config` 参数，并按 `UserService` 的构造函数检查 `['db', 'request']`。

```ts
// container.ts
import { Container } from '@inferdi/inferdi'
import { connectDatabase, UserService } from './services'

export interface RequestContext {
  readonly requestId: string
  readonly userId: string | undefined
}

const config = {
  dsn: 'postgres://localhost/app',
} satisfies { readonly dsn: string }

export const root = new Container()
  .registerValue('config', config)
  .declareScopeInputs<{ request: RequestContext }>()
  .registerAsyncFactory(
    'db',
    (config) => connectDatabase(config.dsn),
    ['config']
  )
  .registerClass('users', UserService, ['db', 'request'], 'scoped')
```

`declareScopeInputs()` 用于告诉 TypeScript 作用域需要哪些输入。下一步会提供实际的 `request` 值。在此之前，TypeScript 不允许解析 `users`。请将它注册为 `scoped`，让每个请求获得自己的实例。单例不能依赖请求作用域的数据。

### 2. 创建请求作用域 {#_2-create-the-request-scope}

在 `app.ts` 中用请求输入创建作用域，并从函数返回值推导类型。

```ts
// app.ts
import { root, type RequestContext } from './container'

const openRequestScope = (request: RequestContext) =>
  root.createScope({ request })

type RequestScope = ReturnType<typeof openRequestScope>
```

### 3. 添加中间件 {#_3-add-the-middleware}

使用 `InferdiHonoScopeEnv<RequestScope>` 为此应用中的 `c.var.di` 标注类型。适配器会保留 Hono 的全局 `ContextVariableMap`。

```ts
import { Hono } from 'hono'
import { inferdiHono, type InferdiHonoScopeEnv } from '@inferdi/hono'

type AppEnv = InferdiHonoScopeEnv<RequestScope>

const app = new Hono<AppEnv>()

const createRequestScope = (userId: string | undefined) =>
  openRequestScope({
    requestId: crypto.randomUUID(),
    userId,
  })

app.use(
  '*',
  inferdiHono({
    container: root,
    createScope: (_root, c) =>
      createRequestScope(c.req.header('x-user-id')),
  })
)
```

若中间件调用 `root.createScope()` 时没有传入参数，可使用 `InferdiHonoEnv<typeof root>`。此处由自定义工厂提供 `request`，因此使用 `openRequestScope()` 返回的类型。

### 4. 解析服务 {#_4-resolve-services}

用 `get('request')` 读取请求数据。数据库连接以异步方式打开，因此请使用 `await getAsync('users')` 解析依赖它的服务。若误用 `get('users')`，TypeScript 会在应用运行前指出这一问题。

```ts
app.get('/users/:id', async (c) => {
  const request = c.var.di.get('request') // RequestContext
  const users = await c.var.di.getAsync('users') // UserService
  const user = await users.profile(c.req.param('id'))

  return c.json({ requestId: request.requestId, user })
})

export default app
```

`c.get('di')` 等同于 `c.var.di`，两者具有相同的类型。

## 异步依赖 {#async-dependencies}

当某个服务依赖异步操作的结果时，请用 `registerAsyncFactory()`。本例中，InferDI 会等待 `connectDatabase()` 完成，再将 `Database` 实例传给 `UserService` 构造函数。

`getAsync()` 可同时用于 `db` 和 `users`。它也接受同步键，但使用 `get()` 获取同步服务更方便。

如果想把 Promise 本身作为服务，请从 `registerFactory()` 返回，并用 `get()` 获取。

## 自定义上下文键 {#custom-context-key}

如果其他中间件已使用 `di`，请选择另一个键并传给 `InferdiHonoScopeEnv` 和 `inferdiHono()`。单个字面量键会得到必需变量。对于联合类型、宽泛的 `string` 或模板模式，使用前请确认变量已有定义。

```ts
type CustomEnv = InferdiHonoScopeEnv<RequestScope, 'container'>

const customKeyApp = new Hono<CustomEnv>()

customKeyApp.use(
  '*',
  inferdiHono({
    container: root,
    key: 'container',
    createScope: (_root, c) =>
      createRequestScope(c.req.header('x-user-id')),
  })
)

customKeyApp.get('/users/:id', async (c) => {
  const users = await c.var.container.getAsync('users')
  return c.json(await users.profile(c.req.param('id')))
})
```

适配器会在创建作用域之前和设置变量前分别检查该键。既接受 `undefined`，也接受带有可调用 `dispose()` 的值。其他值都会导致错误，并保持原样。

## 选项 {#options}

`inferdiHono` 接受以下选项：

| 选项              | 默认值               | 描述                                                               |
| ---------------- | -------------------- | -------------------------------------------------------------------------- |
| `container` | 必填 | 根容器。中间件不会清理它。 |
| `key` | `'di'` | `c.var[key]` 和 `c.get(key)` 使用的上下文变量。 |
| `createScope` | `root.createScope()` | 接收根容器与上游上下文。可返回 Promise。 |
| `setupScope` | 无 | 设置上下文作用域后、处理程序运行前执行。可以是异步函数。 |
| `disposeScope`    | `scope.dispose()`    | 覆盖请求作用域的释放方式。可以是异步的。                           |
| `autoDispose` | `true` | 布尔值，或接收上下文并返回布尔值或 Promise 的函数。 |
| `onDisposeError` | `console.error` | 接收清理错误及上下文。可以是异步函数。 |

若要在 `next()` 之后自行清理，请将 `autoDispose` 设为 `false`，或让其判断函数返回 `false`。

如果公开作用域或运行 `setupScope` 失败，适配器仍会清理新的作用域。请使用传给 `disposeScope` 的作用域，因为上下文仍可能保存上游的值。清理失败不会替换响应。

## 流式响应 {#streaming}

Hono 的 `stream()`、`streamText()` 和 `streamSSE()` 可能在回调完成前返回 `Response`。回调若使用作用域中的服务，请在返回响应前调用 `skipInferdiDispose(c)`。在回调的 `finally` 块中清理作用域，以便发生错误时也能执行清理。

```ts
import { streamText } from 'hono/streaming'
import { skipInferdiDispose } from '@inferdi/hono'

app.get('/users/:id/export', (c) => {
  skipInferdiDispose(c)

  const scope = c.var.di
  const id = c.req.param('id')

  return streamText(c, async (stream) => {
    try {
      const users = await scope.getAsync('users')
      const user = await users.profile(id)
      await stream.write(JSON.stringify(user) ?? 'null')
    } finally {
      await scope.dispose()
    }
  })
})
```

`skipInferdiDispose(c)` 应用于同一上下文中的所有 InferDI 中间件。请在工作完成时释放保留的各个作用域。如果适配器捕获路由错误或发现 `c.error`，会忽略跳过指令，并继续遵循 `autoDispose`。仅返回 HTTP 错误状态不会取消跳过指令。

## 另请参阅

- [InferDI 迁移指南](https://inferdi.com/reference/migration)
- [InferDI Hono 适配器文档](https://inferdi.com/adapters/hono)
- [`@inferdi/hono` 在 GitHub 上](https://github.com/inferdi/inferdi/tree/main/packages/hono)
