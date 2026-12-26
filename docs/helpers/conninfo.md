# ConnInfo 助手

ConnInfo 助手帮助您获取连接信息。例如，您可以轻松获取客户端的远程地址。

## 导入

每个运行时的适配器都是独立的软件包（`@hono/cloudflare-workers`、`@hono/deno`、`@hono/bun` 等）。请为你的运行时安装对应的包。

::: code-group

```ts [Cloudflare Workers]
import { Hono } from 'hono'
import { getConnInfo } from '@hono/cloudflare-workers'
```

```ts [Deno]
import { Hono } from 'hono'
import { getConnInfo } from '@hono/deno'
```

```ts [Bun]
import { Hono } from 'hono'
import { getConnInfo } from '@hono/bun'
```

```ts [Vercel]
import { Hono } from 'hono'
import { getConnInfo } from '@hono/vercel'
```

```ts [AWS Lambda]
import { Hono } from 'hono'
import { getConnInfo } from '@hono/aws-lambda'
```

```ts [Netlify]
import { Hono } from 'hono'
import { getConnInfo } from '@hono/netlify'
```

```ts [Lambda@Edge]
import { Hono } from 'hono'
import { getConnInfo } from '@hono/lambda-edge'
```

```ts [Node.js]
import { Hono } from 'hono'
import { getConnInfo } from '@hono/node-server/conninfo'
```

:::

## 用法

```ts
const app = new Hono()

app.get('/', (c) => {
  const info = getConnInfo(c) // info 是 `ConnInfo`
  return c.text(`Your remote address is ${info.remote.address}`)
})
```

## 类型定义

您可以通过 `getConnInfo()` 获取的值的类型定义如下：

```ts
type AddressType = 'IPv6' | 'IPv4' | undefined

type NetAddrInfo = {
  /**
   * Transport protocol type
   */
  transport?: 'tcp' | 'udp'
  /**
   * Transport port number
   */
  port?: number

  address?: string
  addressType?: AddressType
} & (
  | {
      /**
       * Host name such as IP Addr
       */
      address: string

      /**
       * Host name type
       */
      addressType: AddressType
    }
  | {}
)

/**
 * HTTP Connection information
 */
interface ConnInfo {
  /**
   * Remote information
   */
  remote: NetAddrInfo
}
```
