# 在 Cloudflare Workers 上使用 Prisma

[Prisma ORM](https://www.prisma.io/docs/orm?utm_source=hono&utm_medium=docs&utm_campaign=hono_prisma_example&utm_content=intro_prisma_orm) 提供了一套现代、稳健的数据库交互工具。结合 Hono 和 Cloudflare Workers，可在边缘部署高性能的无服务器应用。

在本指南中，我们会介绍两种在 Hono 中使用 Prisma ORM 的不同方式：

- [**Prisma Postgres**](#using-prisma-postgres)：通过 Prisma ORM 8 和 `@prisma/orm-postgres` 软件包连接托管的 PostgreSQL 数据库。这适合生产环境，Prisma Postgres 内置连接池，有助于缓解[无服务器和边缘环境的扩缩容问题](https://www.prisma.io/docs/orm/v7/prisma-client/setup-and-configuration/databases-connections?utm_source=hono&utm_medium=docs&utm_campaign=hono_prisma_example&utm_content=intro_serverless_challenge#the-serverless-challenge)。

- [**Cloudflare D1**](#using-prisma-driver-adapters)：通过 Prisma ORM 7 和 `@prisma/adapter-d1` 驱动适配器连接 D1 数据库。

这两种方式各有优势，你可以根据项目需求选择最合适的一种。

::: tip
两节有意使用不同版本的 Prisma ORM。Prisma ORM 8 是[候选发布版](https://www.prisma.io/docs/orm/release-status?utm_source=hono&utm_medium=docs&utm_campaign=hono_prisma_example&utm_content=intro_release_status)，`npx prisma` 现会安装该版本，但它仍没有 D1 软件包，因此 D1 一节固定使用 `prisma@7` 和 `@prisma/client@7`。
:::

<a id="using-prisma-postgres"></a>

## 使用 Prisma Postgres

[Prisma Postgres](https://www.prisma.io/postgres?utm_source=hono&utm_medium=docs&utm_campaign=hono_prisma_example&utm_content=postgres_prisma_postgres) 是托管的 PostgreSQL 数据库，内置连接池并提供免费计划。它通过连接字符串访问，因此以下步骤也适用于其他支持 TLS 连接的 PostgreSQL 服务器。

### 1. 将 Prisma ORM 添加到项目 {#_1-add-prisma-orm-to-your-project}

Prisma ORM 8 无需 `prisma generate` 步骤，也没有驱动适配器软件包或查询引擎二进制文件。一条命令即可安装 Prisma CLI 和 `@prisma/orm-postgres` 软件包，并创建 Worker 所需文件：

```bash
npx prisma@latest orm init --yes --target postgres --authoring psl
```

::: warning
`cloudflare-workers` 模板带有 `pnpm-workspace.yaml`，`orm init` 据此判断项目使用 pnpm。如果你使用 npm，请在运行命令前删除此文件，否则相关包会通过 pnpm 安装。
:::

这会创建：

- `src/prisma/contract.prisma`，用于定义模型。
- 从契约生成的 `src/prisma/contract.json` 和 `src/prisma/contract.d.ts`，Worker 会导入两者。
- `prisma.config.ts`，用于向 Prisma CLI 指明契约的位置，并从 `.env` 读取 `DATABASE_URL`。
- `src/prisma/db.ts`，用于 Node.js 脚本的模块级客户端。Worker 不会导入它，见第 3 步。

此命令还会将 `contract:emit` 脚本添加到 `package.json`，并更新 `tsconfig.json`，使 Worker 能导入 JSON 契约。每次编辑契约后请运行此脚本。

### 2. 连接数据库 {#_2-connect-a-database}

创建 Prisma Postgres 数据库：

```bash
npx create-db@latest
```

命令会输出连接字符串和认领 URL。打开认领 URL，将数据库保留在 [Prisma Console](https://console.prisma.io/?utm_source=hono&utm_medium=docs&utm_campaign=hono_prisma_example&utm_content=postgres_console_claim) 账户中。将连接字符串保存到 `.env` 文件：

::: code-group

```bash [.env]
DATABASE_URL="postgres://..."
```

:::

两种工具都会读取该文件：Prisma CLI 通过 `prisma.config.ts` 读取，`wrangler dev` 直接读取并把值作为 `env.DATABASE_URL` 提供给 Worker。

Prisma ORM 通过 TCP 连接 PostgreSQL，因此请在 Wrangler 配置中启用 Node.js 兼容性：

::: code-group

```jsonc [wrangler.jsonc]
{
  "compatibility_flags": ["nodejs_compat"],
}
```

```toml [wrangler.toml]
compatibility_flags = ["nodejs_compat"]
```

:::

### 3. 定义模型并创建数据表 {#_3-define-your-models-and-create-the-tables}

将 `src/prisma/contract.prisma` 中的起始模型替换为自己的模型。例如 `User` 模型：

::: code-group

```prisma [src/prisma/contract.prisma]
// use prisma-8

model User {
  id    Int     @id @default(autoincrement())
  email String  @unique
  name  String?
}
```

:::

生成契约，然后在数据库中创建数据表：

```bash
npm run contract:emit
npx prisma db init
```

`db init` 会创建 `User` 表并为数据库签名，以便确认它与生成的契约匹配。在开发期间对模式进行后续修改时，请使用 `npx prisma db update`。

### 4. 通过 Hono 查询数据库 {#_4-query-the-database-from-hono}

为每个请求创建一个 Prisma 客户端，并在响应后关闭。Cloudflare Workers 不允许其他请求复用连接，因此模块级共享客户端只能处理首个请求，下一个请求会挂起。可用 Hono 中间件集中处理：

::: code-group

```ts [src/index.ts]
import { Hono } from 'hono'
import postgres from '@prisma/orm-postgres/runtime'
import { contractFromJson } from '@prisma/orm-postgres/static'
import type { Contract } from './prisma/contract.d'
import contractJson from './prisma/contract.json' with { type: 'json' }

const contract = contractFromJson<Contract>(contractJson)

type Env = {
  Bindings: CloudflareBindings
  Variables: { db: ReturnType<typeof postgres<Contract>> }
}

const app = new Hono<Env>()

app.use(async (c, next) => {
  const db = postgres({ contract, url: c.env.DATABASE_URL })
  c.set('db', db)
  await next()
  c.executionCtx.waitUntil(db.close())
})

app.get('/users', async (c) => {
  const users = await c.var.db.orm.public.User.all()
  return c.json(users)
})

app.post('/users', async (c) => {
  const body = await c.req.json<{ email: string; name?: string }>()
  const user = await c.var.db.orm.public.User.create({
    email: body.email,
    name: body.name ?? null,
  })
  return c.json(user, 201)
})

export default app
```

:::

客户端无法直接接收生成的 JSON，因此 `contractFromJson` 会在模块层级转换一次，供每个请求复用。PostgreSQL 中的模型按命名空间限定，`User` 模型对应 `db.orm.public.User`。`.create(...)` 返回插入的行，其中包含数据库填充的默认值。

生成 `CloudflareBindings` 类型，使其包含 `DATABASE_URL`，再启动开发服务器：

```bash
npm run cf-typegen
npm run dev
```

创建一个用户，再读取其数据：

```bash
curl -X POST http://localhost:8787/users \
  -H "content-type: application/json" \
  -d '{"email":"alice@prisma.io","name":"Alice"}'
curl http://localhost:8787/users
```

部署前，请用 `npx wrangler secret put DATABASE_URL` 将连接字符串保存为密钥，再运行 `npm run deploy`。

<a id="using-prisma-driver-adapters"></a>

## 使用 Prisma 驱动适配器

Prisma 可通过 `@prisma/adapter-d1` 驱动适配器使用 D1 数据库。需要先安装 Prisma，并集成 Wrangler 为 Hono 项目设置绑定。Hono、Prisma 和 Cloudflare D1 有各自独立的文档，因此这里用完整示例串联相应步骤。

### 设置 Prisma

Prisma 和 D1 借助 Wrangler 中的绑定，通过适配器建立连接。本节使用 Prisma ORM 7，因此命令固定了主版本。

```bash
npm install prisma@7 --save-dev
npx prisma init --datasource-provider sqlite
npm install @prisma/client@7 @prisma/adapter-d1 dotenv
```

接下来 Prisma 会为数据库生成模式。请在 `prisma/schema.prisma` 中定义一个简单模型。驱动适配器已经正式可用，无需开启预览功能标志。请使用 `prisma-client` 生成器及 `cloudflare` 运行时。

```prisma [prisma/schema.prisma]
generator client {
  provider = "prisma-client"
  runtime  = "cloudflare"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "sqlite" // d1 is sql base database
}

// Create a simple model database
model User {
  id    String @id  @default(uuid())
  email String  @unique
  name  String?
}
```

### D1 数据库

如果你已经准备好了 D1 数据库，可以跳过这一步。否则，请先创建一个资源，可参考[这里](https://developers.cloudflare.com/d1/get-started/)。

```bash
npx wrangler d1 create __DATABASE_NAME__ # change it with yours
```

确保数据库已在 Wrangler 配置中绑定。

::: code-group

```jsonc [wrangler.jsonc]
{
  "d1_databases": [
    {
      "binding": "DB", // i.e. available in your Worker on env.DB
      "database_name": "__DATABASE_NAME__",
      "database_id": "DATABASE ID",
    },
  ],
}
```

```toml [wrangler.toml]
[[d1_databases]]
binding = "DB" # i.e. available in your Worker on env.DB
database_name = "__DATABASE_NAME__"
database_id = "DATABASE ID"
```

:::

### Prisma Migrate

这个命令用于将 Prisma 迁移到 D1 数据库，无论是本地还是远程。

```bash
npx wrangler d1 migrations create __DATABASE_NAME__ create_user_table # will generate migration folder and sql file

# generate the SQL statement

npx prisma migrate diff \
  --from-empty \
  --to-schema ./prisma/schema.prisma \
  --script \
  --output migrations/0001_create_user_table.sql

```

将数据库模型迁移到 D1。

```bash
npx wrangler d1 migrations apply __DATABASE_NAME__ --local
npx wrangler d1 migrations apply __DATABASE_NAME__ --remote
npx prisma generate

```

### 配置 Prisma Client

要通过 Prisma 查询 D1 数据库，你需要添加类型：

```bash
npx wrangler types
```

这会生成一个 `worker-configuration.d.ts` 文件。

#### Prisma 客户端

如果要全局使用 Prisma，可以创建一个 `lib/prismaClient.ts` 文件，内容如下。

::: code-group

```ts [lib/prismaClient.ts]
import { PrismaClient } from '../src/generated/prisma/client'
import { PrismaD1 } from '@prisma/adapter-d1'

const prismaClients = {
  async fetch(db: D1Database) {
    const adapter = new PrismaD1(db)
    const prisma = new PrismaClient({ adapter })
    return prisma
  },
}

export default prismaClients
```

:::

使用 wrangler 环境变量绑定 Hono：

::: code-group

```ts [src/index.ts]
import { Hono } from 'hono'
import prismaClients from '../lib/prismaClient'

type Bindings = {
  MY_KV: KVNamespace
  DB: D1Database
}

const app = new Hono<{ Bindings: Bindings }>() // 绑定环境变量
```

:::

在 Hono 路由中的使用示例：

::: code-group

```ts [src/index.ts]
import { Hono } from 'hono'
import prismaClients from '../lib/prismaClient'

type Bindings = {
  MY_KV: KVNamespace
  DB: D1Database
}
const app = new Hono<{ Bindings: Bindings }>()

app.get('/', async (c) => {
  const prisma = await prismaClients.fetch(c.env.DB)
  const users = await prisma.user.findMany()
  console.log('users', users)
  return c.json(users)
})

export default app
```

:::

这会在 `/` 路由返回所有用户，你可以用 Postman 或 Thunder Client 查看结果。

## 在 Prisma Compute 上运行 Hono {#running-hono-on-prisma-compute}

Hono 也可在 [Prisma Compute](https://www.prisma.io/docs/compute?utm_source=hono&utm_medium=docs&utm_campaign=hono_prisma_example&utm_content=compute_docs) 上运行。该平台可以在 Prisma Postgres 旁托管 Node.js 与 Bun 服务。这里使用长期运行的 Node.js 进程，因此应用使用 `@hono/node-server` 和单个共享 Prisma 客户端。[Prisma 文档中的 Hono 指南](https://www.prisma.io/docs/guides/frameworks/hono?utm_source=hono&utm_medium=docs&utm_campaign=hono_prisma_example&utm_content=compute_hono_guide)介绍了具体步骤，它参考的 [Hono 示例](https://github.com/prisma/prisma-examples/tree/latest/compute/hono)是开源的。

## 资源

你可以使用以下资源进一步增强应用：

- 查阅 [Prisma Postgres 文档](https://www.prisma.io/docs/postgres?utm_source=hono&utm_medium=docs&utm_campaign=hono_prisma_example&utm_content=next_steps_postgres_docs)。
- Prisma 文档还提供 Prisma ORM 8 的 [Cloudflare Workers](https://www.prisma.io/docs/guides/deployment/cloudflare-workers?utm_source=hono&utm_medium=docs&utm_campaign=hono_prisma_example&utm_content=next_steps_workers_guide) 指南与 Prisma ORM 7 的 [Cloudflare D1](https://www.prisma.io/docs/guides/v7/deployment/cloudflare-d1?utm_source=hono&utm_medium=docs&utm_campaign=hono_prisma_example&utm_content=next_steps_d1_guide) 指南。
