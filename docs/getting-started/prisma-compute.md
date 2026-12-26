# Prisma Compute

[Prisma Compute](https://www.prisma.io/compute) 是用于托管 TypeScript 应用的平台。它在 [Bun](https://bun.com) 上运行应用，因此为 Bun 编写的 Hono 应用无需适配器即可运行。

使用 [Prisma Composer](https://www.prisma.io/docs/composer) 在 TypeScript 中描述应用，再由 Prisma CLI 部署。

本指南假定你已安装 Bun 和 Node.js 22.18 或更高版本，因为 Prisma CLI 在 Node.js 上运行。部署还需要一个 [Prisma 账户](https://console.prisma.io)。

## 1. 配置项目 {#_1-setup}

使用“create-hono”命令创建项目。此示例选择 `bun` 模板。

```sh
bun create hono@latest my-app
```

进入 `my-app`，安装 Composer 软件包和 Prisma CLI。

```sh
cd my-app
bun add @prisma/composer @prisma/composer-prisma-cloud
bun add -d prisma
```

Composer 以 ES 模块加载文件，并部署单个构建结果，因此请在 `package.json` 中将 `type` 设置为 `module`，并添加 `build` 脚本。

```json
{
  "type": "module",
  "scripts": {
    "dev": "bun run --hot src/index.ts",
    "build": "bun build src/index.ts --target=bun --outfile dist/server.mjs"
  }
}
```

替换 `tsconfig.json` 中的 `compilerOptions`，使 TypeScript 能解析 Composer 软件包，并支持以 `.ts` 结尾的导入。

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Preserve",
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "noEmit": true,
    "strict": true,
    "skipLibCheck": true,
    "types": ["bun"],
    "jsx": "react-jsx",
    "jsxImportSource": "hono/jsx"
  }
}
```

## 2. Hello World

Composer 应用由服务器代码及三个用于声明它的文件组成。

`src/service.ts` 指定服务名称和构建产物的位置：

```ts
import node from '@prisma/composer/node'
import { compute } from '@prisma/composer-prisma-cloud'

export default compute({
  name: 'api',
  deps: {},
  build: node({
    module: import.meta.url,
    entry: '../dist/server.mjs',
  }),
})
```

项目根目录中的 `module.ts` 即应用本身，其名称会成为 Prisma Compute 的项目名称：

```ts
import { module } from '@prisma/composer'
import apiService from './src/service.ts'

export default module('my-app', ({ provision }) => {
  provision(apiService)
})
```

项目根目录中的 `prisma.config.ts` 保存部署配置。首次部署会在 `region` 指定的区域创建项目：

```ts
import { defineConfig as composer } from '@prisma/composer/config'
import { nodeBuild } from '@prisma/composer/node/control'
import {
  prismaCloud,
  prismaState,
} from '@prisma/composer-prisma-cloud/control'
import { definePrismaConfig } from 'prisma/config'

export default definePrismaConfig({
  composer: composer({
    entry: './module.ts',
    extensions: [
      prismaCloud({ region: 'eu-central-1' }),
      nodeBuild(),
    ],
    state: prismaState(),
  }),
})
```

然后编辑 `src/index.ts`。用 `Bun.serve` 启动服务器，替换 `export default app`。从 `service.port()` 读取端口，并监听 `0.0.0.0`，让 Prisma Compute 可以访问应用：

```ts
import { Hono } from 'hono'
import service from './service.ts'

const app = new Hono()

app.get('/', (c) => {
  return c.text('Hello Prisma Compute!')
})

Bun.serve({
  port: service.port(),
  hostname: '0.0.0.0',
  fetch: app.fetch,
})
```

## 3. 运行 {#_3-run}

在本地运行开发服务器，然后用浏览器打开 `http://localhost:3000`。

```sh
bun run dev
```

## 4. 部署 {#_4-deploy}

登录 Prisma 账户。此命令会打开浏览器。

```sh
npx prisma auth login
```

`deploy` 命令需要已构建的应用，请先构建，再部署。

```sh
bun run build
npx prisma deploy
```

命令结束时会输出服务的公开 URL。

```txt
my-app
└─ api   compute-service cps_xxxxxxxxxxxxxxxxxxxxxxxx
         https://xxxxxxxxxxxxxxxxxxxxxxxx.fra.prisma.build
```

构建与 CLI 会将生成的文件写入 `dist`、`.prisma-composer` 和 `.alchemy`，请将这些目录添加到 `.gitignore`。

## 数据库 {#database}

服务可声明一个 [Prisma Postgres](https://www.prisma.io/postgres) 数据库作为依赖。部署时会创建数据库，并将连接字符串传给服务，无需设置环境变量。

在 `src/service.ts` 中添加依赖：

```ts
import node from '@prisma/composer/node'
import { compute, rawPostgres } from '@prisma/composer-prisma-cloud'

export default compute({
  name: 'api',
  deps: { db: rawPostgres() },
  build: node({
    module: import.meta.url,
    entry: '../dist/server.mjs',
  }),
})
```

在 `module.ts` 中配置数据库，并将其传给服务：

```ts
import { module } from '@prisma/composer'
import { rawPostgres } from '@prisma/composer-prisma-cloud'
import apiService from './src/service.ts'

export default module('my-app', ({ provision }) => {
  const db = provision(rawPostgres({ name: 'database' }))
  provision(apiService, { deps: { db } })
})
```

`service.load()` 将连接字符串作为 `db.url` 返回，可将它传给任意 PostgreSQL 客户端。此示例使用 Bun 内置的 `SQL` 客户端：

```ts
import { SQL } from 'bun'
import { Hono } from 'hono'
import service from './service.ts'

const { db } = service.load()

const app = new Hono()

app.get('/now', async (c) => {
  const sql = new SQL({ url: db.url, max: 1, prepare: false })
  try {
    const [row] = await sql`select now() as now`
    return c.json(row)
  } finally {
    await sql.close()
  }
})

Bun.serve({
  port: service.port(),
  hostname: '0.0.0.0',
  fetch: app.fetch,
})
```

服务没有收到请求时，Prisma Compute 会暂停它。在暂停时仍打开的数据库连接，服务恢复后将无法使用。因此，此示例为每个请求建立连接，完成后关闭连接。

有数据库依赖的服务需要 Composer 提供连接字符串，所以本地运行时请用 `prisma dev` 代替 `bun run dev`。该命令会启动本地 PostgreSQL 数据库，并输出服务的本地 URL。

```sh
bun run build
npx prisma dev
```

再次构建并部署，在 Prisma Compute 上创建数据库。

若要将 Prisma ORM 与 Hono 搭配使用，请参阅 [Prisma 示例](/examples/prisma)。
