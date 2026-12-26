# JWT 认证中间件

JWT 认证中间件通过验证 JWT 令牌提供身份认证。
如果未设置 `cookie` 选项，中间件将检查 `Authorization` 头。你可以使用 `headerName` 选项自定义头名称。

:::info
客户端发送的 Authorization 头必须具有指定的方案。

例如：`Bearer my.token.value` 或 `Basic my.token.value`
:::

## 导入

```ts
import { Hono } from 'hono'
import { jwt } from 'hono/jwt'
import type { JwtVariables } from 'hono/jwt'
```

## 用法

```ts
// 指定变量类型以推断 `c.get('jwtPayload')`：
type Variables = JwtVariables

const app = new Hono<{ Variables: Variables }>()

app.use(
  '/auth/*',
  jwt({
    secret: 'it-is-very-secret',
    alg: 'HS256',
  })
)

app.get('/auth/page', (c) => {
  return c.text('你已获得授权')
})
```

获取负载：

```ts
const app = new Hono()

app.use(
  '/auth/*',
  jwt({
    secret: 'it-is-very-secret',
    alg: 'HS256',
    verification: {
      iss: 'my-trusted-issuer',
      aud: 'my-api',
    },
  })
)

app.get('/auth/page', (c) => {
  const payload = c.get('jwtPayload')
  return c.json(payload) // 例如：{ "sub": "1234567890", "name": "John Doe", "iat": 1516239022, "iss": "my-trusted-issuer" }
})
```

::: tip

`jwt()` 只是一个中间件函数。如果你想使用环境变量（例如：`c.env.JWT_SECRET`），你可以如下使用：

```js
app.use('/auth/*', (c, next) => {
  const jwtMiddleware = jwt({
    secret: c.env.JWT_SECRET,
    alg: 'HS256',
  })
  return jwtMiddleware(c, next)
})
```

:::

## 选项

### <Badge type="danger" text="必需" /> secret: `string`

你的密钥的值。

### <Badge type="danger" text="必需" /> alg: `string`

用于验证的算法类型。

可用类型包括 `HS256` | `HS384` | `HS512` | `RS256` | `RS384` | `RS512` | `PS256` | `PS384` | `PS512` | `ES256` | `ES384` | `ES512` | `EdDSA`。

### <Badge type="info" text="可选" /> cookie: `string`

如果设置了此值，则使用该值作为键从 cookie 头中检索值，然后将其作为令牌进行验证。

### <Badge type="info" text="可选" /> headerName: `string`

查找 JWT 令牌的头名称。默认为 `Authorization`。

```ts
app.use(
  '/auth/*',
  jwt({
    secret: 'it-is-very-secret',
    alg: 'HS256',
    headerName: 'x-custom-auth-header',
  })
)
```

### <Badge type="info" text="可选" /> realm: `string`

`401` 响应返回的 `WWW-Authenticate` 质询头中，`realm` 参数表示受保护的范围。默认使用请求 URL。

```ts
app.use(
  '/auth/*',
  jwt({
    secret: 'it-is-very-secret',
    alg: 'HS256',
    realm: 'my-protected-api',
  })
)
```

### <Badge type="info" text="optional" /> verification: `VerifyOptions`

控制令牌验证的选项。

[Keep in sync with jwk.md]: #

#### <Badge type="info" text="optional" /> VerifyOptions.iss: `string | RegExp`

用于令牌验证的预期颁发者。如果未设置此项，则 **不会** 检查 `iss` 声明。

#### <Badge type="info" text="optional" /> VerifyOptions.aud: `string | string[] | RegExp`

用于令牌验证的预期受众。如果设置了此项，令牌必须包含 `aud` 声明，并且至少有一个受众值必须匹配。

#### <Badge type="info" text="optional" /> VerifyOptions.nbf: `boolean`

如果存在 `nbf`（not before）声明且此项设置为 `true`，则将对其进行验证。默认为 `true`。

#### <Badge type="info" text="optional" /> VerifyOptions.iat: `boolean`

如果存在 `iat`（issued at）声明且此项设置为 `true`，则将对其进行验证。默认为 `true`。

#### <Badge type="info" text="optional" /> VerifyOptions.exp: `boolean`

如果存在 `exp`（expiration time）声明且此项设置为 `true`，则将对其进行验证。默认为 `true`。

#### <Badge type="info" text="可选" /> VerifyOptions.typ: `string | string[]`

令牌预期使用的 `typ` 头部值，例如 OAuth 2.0 访问令牌的 `at+jwt`（[RFC 9068](https://www.rfc-editor.org/rfc/rfc9068)）。设置后，令牌必须包含 `typ` 且值为其中之一。未设置时，只接受 `JWT` 或不含 `typ` 的令牌，以区分不同种类的令牌。
