# 在 Cloudflare Workers 上使用 Drizzle

[Drizzle ORM](https://orm.drizzle.team) 是以 TypeScript 为先的轻量 ORM。它通过 `drizzle-orm/d1` 驱动直接支持 [Cloudflare D1](https://developers.cloudflare.com/d1/)，因此可以在 Worker 中运行，无需查询引擎或 Node.js 兼容模式。

本指南介绍如何在 Cloudflare Workers 上的 Hono 应用中，将 Drizzle ORM 与 D1 搭配使用。

## 1. 创建项目 {#_1-create-a-project}

使用 `cloudflare-workers` 模板创建 Hono 项目：

```bash
npm create hono@latest my-app
```

然后安装 Drizzle ORM 和 Drizzle Kit。后者是根据模式生成迁移的 CLI：

```bash
npm install drizzle-orm
npm install -D drizzle-kit
```

## 2. 创建 D1 数据库 {#_2-create-a-d1-database}

```bash
npx wrangler d1 create my-database
```

将数据库加入 Wrangler 配置。通过 `migrations_dir` 选项告知 Wrangler 读取第 4 步中 Drizzle Kit 生成的迁移：

::: code-group

```jsonc [wrangler.jsonc]
{
  "d1_databases": [
    {
      "binding": "DB", // available in your Worker on env.DB
      "database_name": "my-database",
      "database_id": "<DATABASE_ID>",
      "migrations_dir": "drizzle",
    },
  ],
}
```

```toml [wrangler.toml]
[[d1_databases]]
binding = "DB" # available in your Worker on env.DB
database_name = "my-database"
database_id = "<DATABASE_ID>"
migrations_dir = "drizzle"
```

:::

然后生成 `CloudflareBindings` 类型，使其包含 `DB`：

```bash
npm run cf-typegen
```

## 3. 定义模式 {#_3-define-your-schema}

D1 基于 SQLite，因此请使用 `drizzle-orm/sqlite-core` 定义数据表：

::: code-group

```ts [src/db/schema.ts]
import { integer, sqliteTable, text } from 'drizzle-orm/sqlite-core'

export const users = sqliteTable('users', {
  id: integer('id').primaryKey({ autoIncrement: true }),
  email: text('email').notNull().unique(),
  name: text('name'),
})
```

:::

## 4. 创建数据表 {#_4-create-the-tables}

在项目根目录添加 Drizzle Kit 配置文件：

::: code-group

```ts [drizzle.config.ts]
import { defineConfig } from 'drizzle-kit'

export default defineConfig({
  out: './drizzle',
  schema: './src/db/schema.ts',
  dialect: 'sqlite',
})
```

:::

根据模式生成 SQL 迁移，然后用 Wrangler 应用到 `wrangler dev` 使用的本地数据库，再应用到远程数据库：

```bash
npx drizzle-kit generate
npx wrangler d1 migrations apply my-database --local
npx wrangler d1 migrations apply my-database --remote
```

每次修改模式后，都要重新运行这些命令。

## 5. 通过 Hono 查询数据库 {#_5-query-the-database-from-hono}

`drizzle()` 接收 D1 绑定，而此绑定只在 `c.env` 上可用，因此要在请求中创建客户端。可用中间件集中处理：

::: code-group

```ts [src/index.ts]
import { Hono } from 'hono'
import { drizzle, type DrizzleD1Database } from 'drizzle-orm/d1'
import { eq } from 'drizzle-orm'
import { users } from './db/schema'

type Env = {
  Bindings: CloudflareBindings
  Variables: { db: DrizzleD1Database }
}

const app = new Hono<Env>()

app.use(async (c, next) => {
  c.set('db', drizzle(c.env.DB))
  await next()
})

app.get('/users', async (c) => {
  const allUsers = await c.var.db.select().from(users)
  return c.json(allUsers)
})

app.get('/users/:id', async (c) => {
  const id = Number(c.req.param('id'))
  const user = await c.var.db
    .select()
    .from(users)
    .where(eq(users.id, id))
    .get()
  if (!user) {
    return c.json({ message: 'User not found' }, 404)
  }
  return c.json(user)
})

app.post('/users', async (c) => {
  const body = await c.req.json<{ email: string; name?: string }>()
  const [user] = await c.var.db
    .insert(users)
    .values({ email: body.email, name: body.name })
    .returning()
  return c.json(user, 201)
})

export default app
```

:::

启动开发服务器：

```bash
npm run dev
```

创建一个用户，再读取其数据：

```bash
curl -X POST http://localhost:8787/users \
  -H "content-type: application/json" \
  -d '{"email":"alice@example.com","name":"Alice"}'
curl http://localhost:8787/users
```

确认一切正常后，使用 `npm run deploy` 部署应用。

## 批量查询 {#batch-queries}

D1 不支持交互式事务，但可以批量运行多个语句。如果任意语句失败，所有更改都不会应用。Drizzle 提供 `db.batch()` 来执行这种批处理：

```ts
app.post('/users/batch', async (c) => {
  const [, , allUsers] = await c.var.db.batch([
    c.var.db.insert(users).values({ email: 'bob@example.com' }),
    c.var.db.insert(users).values({ email: 'carol@example.com' }),
    c.var.db.select().from(users),
  ])
  return c.json(allUsers, 201)
})
```

## 相关资源 {#resources}

- [用于 Cloudflare D1 的 Drizzle ORM 文档](https://orm.drizzle.team/docs/connect-cloudflare-d1)
- [Drizzle Kit 迁移](https://orm.drizzle.team/docs/kit-overview)
- [Cloudflare D1 文档](https://developers.cloudflare.com/d1/)
