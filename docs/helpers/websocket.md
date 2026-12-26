# WebSocket Helper

WebSocket Helper 是 Hono 应用中用于服务端 WebSocket 的助手。
目前支持 Cloudflare Workers / Pages、Deno、Bun 和 Node.js 适配器。

## 导入

每个运行时的适配器都是独立的软件包（`@hono/cloudflare-workers`、`@hono/deno`、`@hono/bun` 等）。请为你的运行时安装对应的包。

::: code-group

```ts [Cloudflare Workers]
import { Hono } from 'hono'
import { upgradeWebSocket } from '@hono/cloudflare-workers'
```

```ts [Deno]
import { Hono } from 'hono'
import { upgradeWebSocket } from '@hono/deno'
```

```ts [Bun]
import { Hono } from 'hono'
import { upgradeWebSocket, websocket } from '@hono/bun'

// ...

export default {
  fetch: app.fetch,
  websocket,
}
```

```ts [Node.js]
import { serve, upgradeWebSocket } from '@hono/node-server'
import { Hono } from 'hono'
import { WebSocketServer } from 'ws'
```

:::

在 Node.js 中，WebSocket 支持内置于 `@hono/node-server`。要启用它，请安装 `ws`，如果你使用 TypeScript，还需要安装 `@types/ws`。然后使用 `{ noServer: true }` 创建一个 `WebSocketServer`，并通过 `websocket` 选项将其传递给 `serve()`。

`@hono/node-ws` 已弃用。

## `upgradeWebSocket()`

`upgradeWebSocket()` 返回一个用于处理 WebSocket 的处理程序。

```ts
const app = new Hono()

app.get(
  '/ws',
  upgradeWebSocket((c) => {
    return {
      onMessage(event, ws) {
        console.log(`来自客户端的消息：${event.data}`)
        ws.send('来自服务器的你好！')
      },
      onClose: () => {
        console.log('连接已关闭')
      },
    }
  })
)
```

可用事件：

- `onOpen` - 目前，Cloudflare Workers 不支持它。
- `onMessage`
- `onClose`
- `onError`

::: warning

如果您在使用 WebSocket Helper 的路由上使用修改请求头（例如应用 CORS）的中间件，您可能会遇到无法修改不可变请求头的错误。这是因为 `upgradeWebSocket()` 内部也会更改请求头。

因此，如果您同时使用 WebSocket Helper 和中间件，请小心。

:::

## RPC 模式

使用 WebSocket Helper 定义的处理程序支持 RPC 模式。

```ts
// server.ts
const wsApp = app.get(
  '/ws',
  upgradeWebSocket((c) => {
    //...
  })
)

export type WebSocketApp = typeof wsApp

// client.ts
const client = hc<WebSocketApp>('http://localhost:8787')
const socket = client.ws.$ws() // 客户端的 WebSocket 对象
```

## 示例

请参阅使用 WebSocket Helper 的示例。

### 服务器端和客户端

```ts
// server.ts
import { Hono } from 'hono'
import { upgradeWebSocket } from '@hono/cloudflare-workers'

const app = new Hono().get(
  '/ws',
  upgradeWebSocket(() => {
    return {
      onMessage: (event) => {
        console.log(event.data)
      },
    }
  })
)

export default app
```

```ts
// client.ts
import { hc } from 'hono/client'
import type app from './server'

const client = hc<typeof app>('http://localhost:8787')
const ws = client.ws.$ws(0)

ws.addEventListener('open', () => {
  setInterval(() => {
    ws.send(new Date().toString())
  }, 1000)
})
```

### 使用 JSX 的 Bun

```tsx
import { Hono } from 'hono'
import { upgradeWebSocket, websocket } from '@hono/bun'
import { html } from 'hono/html'

const app = new Hono()

app.get('/', (c) => {
  return c.html(
    <html>
      <head>
        <meta charset='UTF-8' />
      </head>
      <body>
        <div id='now-time'></div>
        {html`
          <script>
            const ws = new WebSocket('ws://localhost:3000/ws')
            const $nowTime = document.getElementById('now-time')
            ws.onmessage = (event) => {
              $nowTime.textContent = event.data
            }
          </script>
        `}
      </body>
    </html>
  )
})

const ws = app.get(
  '/ws',
  upgradeWebSocket((c) => {
    let intervalId: ReturnType<typeof setInterval> | undefined
    return {
      onOpen(_event, ws) {
        intervalId = setInterval(() => {
          ws.send(new Date().toString())
        }, 200)
      },
      onClose() {
        if (intervalId !== undefined) {
          clearInterval(intervalId)
        }
      },
    }
  })
)

export default {
  fetch: app.fetch,
  websocket,
}
```

### Node.js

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
