# Factory 助手

工厂助手提供 `createFactory()`，可用同一个 `Env` 类型创建 Hono 应用、处理程序、中间件等组件。

无需工厂即可定义处理程序或中间件，请使用[处理程序助手](/docs/helpers/handler)中的 `defineHandler()` 和 `defineMiddleware()`。

## 导入

```ts
import { Hono } from 'hono'
import { createFactory } from 'hono/factory'
```

## `createFactory()`

`createFactory()` 将创建 Factory 类的一个实例。

```ts
import { createFactory } from 'hono/factory'

const factory = createFactory()
```

你可以将 Env 类型作为泛型传递：

```ts
type Env = {
  Variables: {
    foo: string
  }
}

const factory = createFactory<Env>()
```

### 选项

### <Badge type="info" text="可选" /> defaultAppOptions: `HonoOptions`

传递给由 `createApp()` 创建的 Hono 应用程序的默认选项。

```ts
const factory = createFactory({
  defaultAppOptions: { strict: false },
})

const app = factory.createApp() // `strict: false` is applied
```

## `factory.defineHandler()`

`factory.defineHandler()` 等同于使用工厂 `Env` 类型的 `defineHandler()`。[`defineHandler()`](/docs/helpers/handler#definehandler) 的用法均适用。

```ts
const factory = createFactory<Env>()

const getUser = factory.defineHandler((c) => {
  return c.get('foo') // `string`
})

app.get('/users/:id', getUser)
```

## `factory.defineMiddleware()`

`factory.defineMiddleware()` 等同于使用工厂 `Env` 类型的 [`defineMiddleware()`](/docs/helpers/handler#definemiddleware)。

```ts
const factory = createFactory<Env>()

const middleware = factory.defineMiddleware(async (c, next) => {
  c.set('foo', 'bar')
  await next()
})
```

## `factory.createApp()`

`createApp()` 有助于创建具有正确类型的 Hono 实例。如果你将此方法与 `createFactory()` 一起使用，可以避免在 `Env` 类型定义中的冗余。

如果你的应用程序是这样的，你必须在两个地方设置 `Env`：

```ts
import { defineMiddleware } from 'hono/handler'

type Env = {
  Variables: {
    myVar: string
  }
}

// 1. Set the `Env` to `new Hono()`
const app = new Hono<Env>()

// 2. Set the `Env` to `defineMiddleware()`
const mw = defineMiddleware<Env>(async (c, next) => {
  await next()
})

app.use(mw)
```

通过使用 `createFactory()` 和 `createApp()`，你只需在一个地方设置 `Env`。

```ts
import { createFactory } from 'hono/factory'

// ...

// Set the `Env` to `createFactory()`
const factory = createFactory<Env>()

const app = factory.createApp()

// factory also has `defineMiddleware()`
const mw = factory.defineMiddleware(async (c, next) => {
  await next()
})
```

`createFactory()` 可以接收 `initApp` 选项来初始化由 `createApp()` 创建的 `app`。以下是使用该选项的示例。

```ts
// factory-with-db.ts
type Env = {
  Bindings: {
    MY_DB: D1Database
  }
  Variables: {
    db: DrizzleD1Database
  }
}

export default createFactory<Env>({
  initApp: (app) => {
    app.use(async (c, next) => {
      const db = drizzle(c.env.MY_DB)
      c.set('db', db)
      await next()
    })
  },
})
```

```ts
// crud.ts
import factoryWithDB from './factory-with-db'

const app = factoryWithDB.createApp()

app.post('/posts', (c) => {
  c.var.db.insert()
  // ...
})
```

## `createMiddleware()`

**`createMiddleware()` 已弃用**。请改用 `hono/handler` 中的 [`defineMiddleware()`](/docs/helpers/handler#definemiddleware)。它只是改名后的同一个函数，`factory.createMiddleware()` 等同于 `factory.defineMiddleware()`。

```ts
// Before
const mw = createMiddleware(async (c, next) => {
  await next()
})

// After
const mw = defineMiddleware(async (c, next) => {
  await next()
})
```

## `factory.createHandlers()`

**`factory.createHandlers()` 已弃用**。请改用 [`defineHandler()`](/docs/helpers/handler#definehandler)，并将中间件传在处理程序之前。

```ts
// Before
const handlers = factory.createHandlers(logger(), middleware, (c) => {
  return c.json(c.var.foo)
})
app.get('/api', ...handlers)

// After
const handler = factory.defineHandler(logger(), middleware, (c) => {
  return c.json(c.var.foo)
})
app.get('/api', handler)
```
