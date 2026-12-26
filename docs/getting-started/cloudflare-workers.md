# Cloudflare Workers

[Cloudflare Workers](https://workers.cloudflare.com) 是 Cloudflare CDN 上的 JavaScript 边缘运行时。

起始模板使用 [Vite](https://vite.dev)、[`@cloudflare/vite-plugin`](https://developers.cloudflare.com/workers/vite-plugin/) 及 Cloudflare 的 `cf` CLI。你可以在本地开发，只需几条命令即可发布。`cf` CLI 处于 beta 阶段，需要 Node.js `^22.23.0`、`^24.22.0` 或 `^26.12.0`。

如果你的项目使用 [Wrangler](https://developers.cloudflare.com/workers/wrangler/)，请参阅[使用 Wrangler](#using-wrangler)。

## 1. 设置

Cloudflare Workers 的启动器可用。
使用 "create-hono" 命令开始您的项目。
为本示例选择 `cloudflare-workers` 模板。

::: code-group

```sh [npm]
npm create hono@latest my-app
```

```sh [yarn]
yarn create hono my-app
```

```sh [pnpm]
pnpm create hono my-app
```

```sh [bun]
bun create hono@latest my-app
```

```sh [deno]
deno init --npm hono my-app
```

:::

进入 `my-app` 并安装依赖。

::: code-group

```sh [npm]
cd my-app
npm i
```

```sh [yarn]
cd my-app
yarn
```

```sh [pnpm]
cd my-app
pnpm i
```

```sh [bun]
cd my-app
bun i
```

:::

基本目录结构如下。

```text
./
├── AGENTS.md // How a coding agent runs and checks the app.
├── cloudflare.config.ts // The Worker and its bindings.
├── package.json
├── src
│   └── index.ts // The Hono app.
├── tsconfig.json
└── vite.config.ts
```

## 2. 你好世界

如下编辑 `src/index.ts`。

```ts
import { Hono } from 'hono'
const app = new Hono()

app.get('/', (c) => c.text('Hello Cloudflare Workers!'))

export default app
```

## 3. 运行

在本地运行开发服务器。然后，在你的网页浏览器中访问 `http://localhost:5173`。

::: code-group

```sh [npm]
npm run dev
```

```sh [yarn]
yarn dev
```

```sh [pnpm]
pnpm dev
```

```sh [bun]
bun run dev
```

:::

起始模板包含 [Hono CLI](/docs/agents/cli)，也可以用它发送请求，无需启动服务器。

```sh
npx hono request /
```

## 4. 部署

如果你有 Cloudflare 账户，就可以部署到 Cloudflare。

::: code-group

```sh [npm]
npm run deploy
```

```sh [yarn]
yarn deploy
```

```sh [pnpm]
pnpm run deploy
```

```sh [bun]
bun run deploy
```

:::

就是这样！

<a id="bindings"></a>

## 绑定

在 Cloudflare Workers 中，可以绑定环境变量、KV 命名空间、R2 存储桶或 Durable Object。通过 `cloudflare.config.ts` 中的 `bindings` 助手声明绑定。本地开发无需 ID。

```ts
import { bindings, defineConfig } from 'cf/config'
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' }

export default defineConfig({
  worker: {
    name: 'my-app',
    compatibilityDate: '2026-10-06',
    entrypoint,
    env: {
      MY_KV: bindings.kv(),
      MY_BUCKET: bindings.r2(),
      MY_NAME: bindings.text('Hono'),
    },
  },
})
```

然后生成类型。`typecheck` 脚本会根据配置生成 `Env` 类型。

::: code-group

```sh [npm]
npm run typecheck
```

```sh [yarn]
yarn typecheck
```

```sh [pnpm]
pnpm run typecheck
```

```sh [bun]
bun run typecheck
```

:::

将 `Env` 作为泛型传给 `Hono`，即可在 `c.env` 中访问绑定。

```ts
const app = new Hono<{ Bindings: Env }>()

app.put('/upload/:key', async (c) => {
  const key = c.req.param('key')
  await c.env.MY_BUCKET.put(key, c.req.raw.body)
  return c.text(`Put ${key} successfully!`)
})
```

使用 `hono request` 时，也可以从 `c.env` 访问本地绑定。

### 密钥 {#secrets}

用 `bindings.secret()` 声明密码、API 令牌等密钥。

```ts
env: {
  API_TOKEN: bindings.secret(),
}
```

在本地开发时，将实际值放在项目根目录的 `.dev.vars` 文件中。请勿提交该文件。

```
API_TOKEN=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
```

然后从 `c.env.API_TOKEN` 读取它。

::: info
默认情况下，`process.env` 在 Cloudflare Workers 中不可用，因此建议从 `c.env` 获取环境变量。如果您想使用它，需要启用 [`nodejs_compat_populate_process_env`](https://developers.cloudflare.com/workers/configuration/compatibility-flags/#enable-auto-populating-processenv) 标志。您也可以从 `cloudflare:workers` 导入 `env`。详细信息请参阅 [Cloudflare 文档上如何访问 `env`](https://developers.cloudflare.com/workers/runtime-apis/bindings/#how-to-access-env)
:::

## 在中间件中使用变量

如果要在中间件中使用变量或密钥变量，例如 Basic Authentication 中间件中的“username”或“password”，可如下编写。

```ts
import { basicAuth } from 'hono/basic-auth'

const app = new Hono<{ Bindings: Env }>()

//...

app.use('/auth/*', async (c, next) => {
  const auth = basicAuth({
    username: c.env.USERNAME,
    password: c.env.PASSWORD,
  })
  return auth(c, next)
})
```

同样适用于 Bearer 认证中间件、JWT 认证或其他。

## 将 Hono 与其他事件处理程序一起使用

您可以在 _模块 Worker 模式_ 中将 Hono 与其他事件处理程序（例如 `scheduled`）集成。

为此，将 `app.fetch` 导出为模块的 `fetch` 处理程序，然后根据需要实现其他处理程序：

```ts
const app = new Hono()

export default {
  fetch: app.fetch,
  scheduled: async (batch, env) => {},
}
```

## 测试

测试时推荐使用 `@cloudflare/vitest-plugin`。有关配置方法，参阅 [Cloudflare 测试](/examples/cloudflare-vitest)。

如果有以下应用程序。

```ts
import { Hono } from 'hono'

const app = new Hono()
app.get('/', (c) => c.text('请测试我！'))
```

我们可以用这段代码测试它是否返回 "_200 OK_" 响应。

```ts
describe('测试应用程序', () => {
  it('应该返回 200 响应', async () => {
    const res = await app.request('http://localhost/')
    expect(res.status).toBe(200)
  })
})
```

## 使用 Wrangler {#using-wrangler}

Hono 也适用于使用 [Wrangler](https://developers.cloudflare.com/workers/wrangler/) 和 `wrangler.jsonc` 的项目。应用代码相同，差异见下文。

- `wrangler dev` 在 `http://localhost:8787` 启动开发服务器，`wrangler deploy` 用于部署。
- 在 `wrangler.jsonc` 中声明绑定。
- 本地开发变量放在 `.dev.vars` 或 `.env` 文件中。

### 绑定的类型 {#types-of-the-bindings}

通过 `wrangler types` 命令根据 Wrangler 配置生成类型。使用 `--env-interface` 标志可避免与 Hono 内置的 `Env` 类型重名：

```sh
wrangler types --env-interface CloudflareBindings
```

这会生成一个名为 `worker-configuration.d.ts` 的文件，其中包含你指定的接口名称。然后将其传递给 Hono：

```ts
const app = new Hono<{ Bindings: CloudflareBindings }>()
```

### 提供静态文件 {#serve-static-files}

如果你想提供静态文件，可以使用 Cloudflare Workers 的 [静态资源功能](https://developers.cloudflare.com/workers/static-assets/)。在 `wrangler.jsonc` 中为这些文件指定目录：

```jsonc
"assets": { "directory": "public" }
```

然后创建 `public` 目录并将文件放在那里。例如，`./public/static/hello.txt` 将作为 `/static/hello.txt` 提供。

```
.
├── package.json
├── public
│   ├── favicon.ico
│   └── static
│       └── hello.txt
├── src
│   └── index.ts
└── wrangler.jsonc
```

### 从 GitHub Actions 部署 {#deploy-from-github-actions}

在通过 CI 将代码部署到 Cloudflare 之前，您需要一个 Cloudflare 令牌。您可以从 [用户 API 令牌](https://dash.cloudflare.com/profile/api-tokens) 管理它。

如果这是一个新创建的令牌，请选择 **Edit Cloudflare Workers** 模板。如果您已经有其他令牌，请确保该令牌具有相应的权限。

然后转到您的 GitHub 仓库设置仪表板：`Settings->Secrets and variables->Actions->Repository secrets`，并添加一个名为 `CLOUDFLARE_API_TOKEN` 的新秘密。

然后在您的 Hono 项目根文件夹中创建 `.github/workflows/deploy.yml`，粘贴以下代码：

```yml
name: Deploy

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    name: Deploy
    steps:
      - uses: actions/checkout@v4
      - name: Deploy
        uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

然后编辑 `wrangler.jsonc`，并在 `compatibility_date` 行之后添加以下代码。

```jsonc
"main": "src/index.ts",
"minify": true
```

一切都准备好了！现在推送代码并享受它。
