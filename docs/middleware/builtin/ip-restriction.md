# IP 限制中间件

IP 限制中间件是一种根据用户的 IP 地址限制资源访问的中间件。

## 导入

```ts
import { Hono } from 'hono'
import { ipRestriction } from 'hono/ip-restriction'
```

## 用法

对于运行在 Bun 上的应用程序，如果只想允许本地访问，可以如下编写。在 `denyList` 中指定要拒绝的规则，在 `allowList` 中指定要允许的规则。

```ts
import { Hono } from 'hono'
import { getConnInfo } from '@hono/bun'
import { ipRestriction } from 'hono/ip-restriction'

const app = new Hono()

app.use(
  '*',
  ipRestriction(getConnInfo, {
    denyList: [],
    allowList: ['127.0.0.1', '::1'],
  })
)

app.get('/', (c) => c.text('Hello Hono!'))
```

将适合您环境的 [ConnInfo 辅助函数](/docs/helpers/conninfo) 中的 `getConninfo` 作为 `ipRestriction` 的第一个参数传递。例如，对于 Deno，看起来像这样：

```ts
import { getConnInfo } from '@hono/deno'
import { ipRestriction } from 'hono/ip-restriction'

//...

app.use(
  '*',
  ipRestriction(getConnInfo, {
    // ...
  })
)
```

## 规则

请遵循以下说明编写规则。

### IPv4

- `192.168.2.0` - 静态 IP 地址
- `192.168.2.0/24` - CIDR 表示法
- `*` - 所有地址

### IPv6

- `::1` - 静态 IP 地址
- `::1/10` - CIDR 表示法
- `*` - 所有地址

### 函数 {#function}

规则也可以是函数。它接收含客户端 `addr` 与 `type`（`'IPv4'` 或 `'IPv6'`）的对象，地址匹配时返回 `true`。函数规则可以和字符串规则出现在同一个列表中，适合不仅依据地址范围判断的场景，例如在其他位置维护的允许列表：

```ts
app.use(
  '*',
  ipRestriction(getConnInfo, {
    allowList: ['127.0.0.1', ({ addr }) => isAllowed(addr)],
  })
)
```

## 错误处理

要自定义错误，请在第三个参数中返回一个 `Response`。

```ts
app.use(
  '*',
  ipRestriction(
    getConnInfo,
    {
      denyList: ['192.168.2.0/24'],
    },
    async (remote, c) => {
      return c.text(`Blocking access from ${remote.addr}`, 403)
    }
  )
)
```
