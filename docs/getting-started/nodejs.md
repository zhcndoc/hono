# Node.js

[Node.js](https://nodejs.org/) 是一个开源、跨平台的 JavaScript 运行时环境。

Hono 最初并非为 Node.js 设计，但通过 [Node.js Adapter](https://github.com/honojs/node-server)，它也可以在 Node.js 上运行。

::: info
它适用于大于 18.x 的 Node.js 版本。具体所需的 Node.js 版本如下：

- 18.x => 18.14.1+
- 19.x => 19.7.0+
- 20.x => 20.0.0+

基本上，你可以简单地使用每个主要版本的最新版本。
:::

## 1. 设置

提供了适用于 Node.js 的启动器。
使用 "create-hono" 命令启动你的项目。
本示例请选择 `nodejs` 模板。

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

## 2. 你好世界

编辑 `src/index.ts`：

```ts
import { serve } from '@hono/node-server'
import { Hono } from 'hono'

const app = new Hono()
app.get('/', (c) => c.text('Hello Node.js!'))

serve(app)
```

如果你想优雅地关闭服务器，可以这样写：

```ts
const server = serve(app)

// 优雅关闭
process.on('SIGINT', () => {
  server.close()
  process.exit(0)
})
process.on('SIGTERM', () => {
  server.close((err) => {
    if (err) {
      console.error(err)
      process.exit(1)
    }
    process.exit(0)
  })
})
```

::: info
在 Node.js 上，`serve()` 包装 `node:http` 模块，并返回底层服务器实例，需要自行关闭。Bun 和 Deno 原生提供 Fetch 处理程序并自行管理服务器，因此对应的指南没有这一步。
:::

## 3. 运行

在本地运行开发服务器。然后，在 Web 浏览器中访问 `http://localhost:3000`。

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

:::

## 更改端口号

你可以使用 `port` 选项指定端口号。

```ts
serve({
  fetch: app.fetch,
  port: 8787,
})
```

## WebSocket

WebSocket 支持内置于 `@hono/node-server` 中。安装 `ws`，如果你使用 TypeScript，再安装 `@types/ws`。然后使用 `{ noServer: true }` 创建一个 `WebSocketServer`，并通过 `websocket` 选项将其传递给 `serve()`。

`@hono/node-ws` 已弃用。

```ts
import { serve, upgradeWebSocket } from '@hono/node-server'
import { Hono } from 'hono'
import { WebSocketServer } from 'ws'

const app = new Hono()

app.get(
  '/ws',
  upgradeWebSocket(() => ({
    onMessage(event, ws) {
      if (typeof event.data === 'string') {
        ws.send(event.data)
      }
    },
  }))
)

const wss = new WebSocketServer({ noServer: true })

serve({
  fetch: app.fetch,
  websocket: { server: wss },
})
```

## Access the raw Node.js APIs

你可以通过 `c.env.incoming` 和 `c.env.outgoing` 访问 Node.js API。

```ts
import { Hono } from 'hono'
import { serve, type HttpBindings } from '@hono/node-server'
// 如果你使用 HTTP2，则使用 `Http2Bindings`

type Bindings = HttpBindings & {
  /* ... */
}

const app = new Hono<{ Bindings: Bindings }>()

app.get('/', (c) => {
  return c.json({
    remoteAddress: c.env.incoming.socket.remoteAddress,
  })
})

serve(app)
```

## 提供静态文件

你可以使用 `serveStatic` 从本地文件系统提供静态文件。例如，假设目录结构如下：

```sh
./
├── favicon.ico
├── index.ts
└── static
    ├── hello.txt
    └── image.png
```

如果有请求访问路径 `/static/*` 并且你想返回 `./static` 下的文件，你可以这样写：

```ts
import { serveStatic } from '@hono/node-server/serve-static'

app.use('/static/*', serveStatic({ root: './' }))
```

::: warning
`root` 选项相对于当前工作目录（`process.cwd()`）解析路径。这意味着行为取决于**你从何处运行 Node.js 进程**，而不是源文件的位置。如果你从不同的目录启动服务器，文件解析可能会失败。

为了可靠的路径解析，始终指向与源文件相同的目录，请使用 `import.meta.url`：

```ts
import { fileURLToPath } from 'node:url'
import { serveStatic } from '@hono/node-server/serve-static'

app.use(
  '/static/*',
  serveStatic({ root: fileURLToPath(new URL('./', import.meta.url)) })
)
```

:::

使用 `path` 选项提供目录根目录下的 `favicon.ico`：

```ts
app.use('/favicon.ico', serveStatic({ path: './favicon.ico' }))
```

如果有请求访问路径 `/hello.txt` 或 `/image.png` 并且你想返回名为 `./static/hello.txt` 或 `./static/image.png` 的文件，你可以使用以下内容：

```ts
app.use('*', serveStatic({ root: './static' }))
```

::: warning
路由匹配区分大小写，文件系统则可能不区分。在 Windows 和 macOS 上，`/ADMIN/secret.txt` 会解析为与 `/admin/secret.txt` 相同的文件；Windows 还接受 `/PROTEC~1` 等 8.3 格式的短文件名。`app.use('/admin/*', auth)` 等限定路径的中间件无法匹配这些写法，因此不要依赖它来保护静态根目录下的文件。请将受保护的文件放在静态目录之外，或将中间件应用到 `serveStatic` 处理的所有路径。
:::

### `rewriteRequestPath`

如果你想将 `http://localhost:3000/static/*` 映射到 `./statics`，你可以使用 `rewriteRequestPath` 选项：

```ts
app.get(
  '/static/*',
  serveStatic({
    root: './',
    rewriteRequestPath: (path) =>
      path.replace(/^\/static/, '/statics'),
  })
)
```

## http2

你可以在 [Node.js http2 Server](https://nodejs.org/api/http2.html) 上运行 hono。

### 未加密的 http2

```ts
import { createServer } from 'node:http2'

const server = serve({
  fetch: app.fetch,
  createServer,
})
```

### 加密的 http2

```ts
import { createSecureServer } from 'node:http2'
import { readFileSync } from 'node:fs'

const server = serve({
  fetch: app.fetch,
  createServer: createSecureServer,
  serverOptions: {
    key: readFileSync('localhost-privkey.pem'),
    cert: readFileSync('localhost-cert.pem'),
  },
})
```

## 构建与部署

::: code-group

```sh [npm]
npm run build
```

```sh [yarn]
yarn run build
```

```sh [pnpm]
pnpm run build
```

```sh [bun]
bun run build
```

::: info
带有前端框架的应用可能需要使用 [Hono 的 Vite 插件](https://github.com/honojs/vite-plugins)。
:::

### Dockerfile

这是一个 Node.js Dockerfile 示例。

```Dockerfile
FROM node:22-alpine AS base

FROM base AS builder

RUN apk add --no-cache gcompat
WORKDIR /app

COPY package*json tsconfig.json src ./

RUN npm ci && \
    npm run build && \
    npm prune --production

FROM base AS runner
WORKDIR /app

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 hono

COPY --from=builder --chown=hono:nodejs /app/node_modules /app/node_modules
COPY --from=builder --chown=hono:nodejs /app/dist /app/dist
COPY --from=builder --chown=hono:nodejs /app/package.json /app/package.json

USER hono
EXPOSE 3000

CMD ["node", "/app/dist/index.js"]
```
