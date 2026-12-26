# Cookie 助手

Cookie 助手提供了一个简单的接口来管理 Cookie，使开发者能够无缝地设置、解析和删除 Cookie。

## 导入

```ts
import { Hono } from 'hono'
import {
  deleteCookie,
  getCookie,
  getSignedCookie,
  setCookie,
  setSignedCookie,
  generateCookie,
  generateSignedCookie,
} from 'hono/cookie'
```

## 用法

### 普通 Cookie

```ts
app.get('/cookie', (c) => {
  setCookie(c, 'cookie_name', 'cookie_value')
  const yummyCookie = getCookie(c, 'cookie_name')
  deleteCookie(c, 'cookie_name')
  const allCookies = getCookie(c)
  // ...
})
```

### 签名 Cookie

**注意**：设置和检索签名 Cookie 会返回一个 Promise，这是因为使用了 WebCrypto API 来创建 HMAC SHA-256 签名，该 API 是异步的。

```ts
app.get('/signed-cookie', async (c) => {
  const secret = 'secret' // make sure it's a large enough string to be secure

  await setSignedCookie(c, 'cookie_name0', 'cookie_value', secret)
  const fortuneCookie = await getSignedCookie(
    c,
    secret,
    'cookie_name0'
  )
  deleteCookie(c, 'cookie_name0')
  // `getSignedCookie` will return `false` for a specified cookie if its signature fails verification
  const allSignedCookies = await getSignedCookie(c, secret)
  // ...
})
```

> [!NOTE] `getSignedCookie` 区分两种情况。Cookie 包含签名但未通过验证时，返回 `false`。Cookie 的签名格式不合法时，会按未签名处理，返回 `undefined`，和 Cookie 缺失时一样。此规则适用于按名称获取单个 Cookie，也适用于获取所有已签名的 Cookie。`false` 和 `undefined` 都是假值，可用 `if (!value)` 处理两者。

### Cookie 生成

`generateCookie` 和 `generateSignedCookie` 函数允许你直接创建 Cookie 字符串，而无需将它们设置到响应头中。

#### `generateCookie`

```ts
// 基本 cookie 生成
const cookie = generateCookie('delicious_cookie', 'macha')
// 返回：'delicious_cookie=macha; Path=/'

// 带选项的 cookie
const cookie = generateCookie('delicious_cookie', 'macha', {
  path: '/',
  secure: true,
  httpOnly: true,
  domain: 'example.com',
})
```

#### `generateSignedCookie`

```ts
// 基本签名 cookie 生成
const signedCookie = await generateSignedCookie(
  'delicious_cookie',
  'macha',
  'secret chocolate chips'
)

// 带选项的签名 cookie
const signedCookie = await generateSignedCookie(
  'delicious_cookie',
  'macha',
  'secret chocolate chips',
  {
    path: '/',
    secure: true,
    httpOnly: true,
  }
)
```

**注意**：与 `setCookie` 和 `setSignedCookie` 不同，这些函数仅生成 Cookie 字符串。如果需要，你需要手动将它们设置到头中。

## 选项

### `setCookie` & `setSignedCookie`

- domain: `string`
- expires: `Date`
- httpOnly: `boolean`
- maxAge: `number`
- path: `string`
- secure: `boolean`
- sameSite: `'Strict'` | `'Lax'` | `'None'`
- priority: `'Low' | 'Medium' | 'High'`
- prefix: `secure` | `'host'`
- partitioned: `boolean`

示例：

```ts
// 普通 cookie
setCookie(c, 'great_cookie', 'banana', {
  path: '/',
  secure: true,
  domain: 'example.com',
  httpOnly: true,
  maxAge: 1000,
  expires: new Date(Date.UTC(2000, 11, 24, 10, 30, 59, 900)),
  sameSite: 'Strict',
})

// 签名 cookie
await setSignedCookie(
  c,
  'fortune_cookie',
  'lots-of-money',
  'secret ingredient',
  {
    path: '/',
    secure: true,
    domain: 'example.com',
    httpOnly: true,
    maxAge: 1000,
    expires: new Date(Date.UTC(2000, 11, 24, 10, 30, 59, 900)),
    sameSite: 'Strict',
  }
)
```

### `deleteCookie`

- path: `string`
- secure: `boolean`
- domain: `string`

示例：

```ts
deleteCookie(c, 'banana', {
  path: '/',
  secure: true,
  domain: 'example.com',
})
```

`deleteCookie` 返回被删除的值：

```ts
const deletedCookie = deleteCookie(c, 'delicious_cookie')
```

## `__Secure-` 和 `__Host-` 前缀

Cookie 帮助器支持 Cookie 名称使用 `__Secure-` 和 `__Host-` 前缀。

如果你想验证 Cookie 名称是否有前缀，请指定 prefix 选项。

```ts
const securePrefixCookie = getCookie(c, 'yummy_cookie', 'secure')
const hostPrefixCookie = getCookie(c, 'yummy_cookie', 'host')

const securePrefixSignedCookie = await getSignedCookie(
  c,
  secret,
  'fortune_cookie',
  'secure'
)
const hostPrefixSignedCookie = await getSignedCookie(
  c,
  secret,
  'fortune_cookie',
  'host'
)
```

另外，如果你希望在设置 Cookie 时指定前缀，请为 prefix 选项指定一个值。

```ts
setCookie(c, 'delicious_cookie', 'macha', {
  prefix: 'secure', // 或 `host`
})

await setSignedCookie(
  c,
  'delicious_cookie',
  'macha',
  'secret choco chips',
  {
    prefix: 'secure', // 或 `host`
  }
)
```

## 遵循最佳实践

新的 Cookie RFC（即 cookie-bis）和 CHIPS 包含了一些开发者应遵循的 Cookie 设置最佳实践。

- [RFC6265bis-13](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis-13)
  - `Max-Age`/`Expires` 限制
  - `__Host-`/`__Secure-` 前缀限制
- [CHIPS-01](https://www.ietf.org/archive/id/draft-cutler-httpbis-partitioned-cookies-01.html)
  - `Partitioned` 限制

Hono 遵循这些最佳实践。
在以下条件下，Cookie 助手在解析 Cookie 时将抛出 `Error`：

- Cookie 名称以 `__Secure-` 开头，但未设置 `secure` 选项。
- Cookie 名称以 `__Host-` 开头，但未设置 `secure` 选项。
- Cookie 名称以 `__Host-` 开头，但 `path` 不是 `/`。
- Cookie 名称以 `__Host-` 开头，但设置了 `domain`。
- `maxAge` 选项值大于 400 天。
- `expires` 选项值晚于当前时间 400 天。
