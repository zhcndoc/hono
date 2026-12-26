# Cloudflare 测试

可用 `@cloudflare/vitest-plugin` 测试 Cloudflare Workers 应用。它会在 Workers 运行时内运行测试。配置详见 Cloudflare 文档中的[编写第一个测试](https://developers.cloudflare.com/workers/testing/vitest-integration/write-your-first-test/)。

在测试中，`import { env } from 'cloudflare:workers'` 会提供 Wrangler 配置中定义的绑定。`cloudflare:test` 模块提供 `createExecutionContext()` 等助手，详见 [Cloudflare 测试 API](https://developers.cloudflare.com/workers/testing/vitest-integration/test-apis/)。

下面是可采用的配置示例：

:::code-group

```ts [vitest.config.ts]
import { cloudflareTest } from '@cloudflare/vitest-plugin'
import { defineConfig } from 'vitest/config'

export default defineConfig({
  plugins: [
    cloudflareTest({
      wrangler: { configPath: './wrangler.jsonc' },
    }),
  ],
})
```

```jsonc [wrangler.jsonc]
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "my-app",
  "main": "src/index.ts",
  "compatibility_date": "2024-09-09",
  "compatibility_flags": ["nodejs_compat"],
  "vars": {
    "MY_VAR": "my variable",
  },
}
```

:::

Imagine the application like the following:

```ts
// src/index.ts
import { Hono } from 'hono'

type Bindings = {
  MY_VAR: string
}

const app = new Hono<{ Bindings: Bindings }>()

app.get('/hello', (c) => {
  return c.json({ hello: 'world', var: c.env.MY_VAR })
})

export default app
```

将 `cloudflare:workers` 的 `env` 传给 `app.request()`，即可使用 Cloudflare 绑定测试应用：

```ts
// src/index.test.ts
import { env } from 'cloudflare:workers'
import { describe, expect, it } from 'vitest'
import app from './index'

describe('Example', () => {
  it('Should return 200 response', async () => {
    const res = await app.request('/hello', {}, env)

    expect(res.status).toBe(200)
    expect(await res.json()).toEqual({
      hello: 'world',
      var: 'my variable',
    })
  })
})
```

有关 `cloudflare:workers` 和 `cloudflare:test` 模块的 TypeScript 支持，请参阅 Cloudflare 文档中的[定义类型](https://developers.cloudflare.com/workers/testing/vitest-integration/write-your-first-test/#define-types)。

## 另请参阅

`@cloudflare/vitest-plugin` [GitHub 仓库示例](https://github.com/cloudflare/workers-sdk/tree/main/fixtures/vitest-plugin-examples)\
[从 `@cloudflare/vitest-pool-workers` 迁移](https://developers.cloudflare.com/workers/testing/vitest-integration/migration-guides/migrate-to-vitest-plugin/)\
[从 Vitest 3 迁移到 Vitest 4](https://developers.cloudflare.com/workers/testing/vitest-integration/migration-guides/migrate-from-vitest-3-to-vitest-4/)
