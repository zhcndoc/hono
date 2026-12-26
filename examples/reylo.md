# 在 Cloudflare Workers 上使用 Reylo

[Reylo](https://reylo.dev/docs/d1) 让你可以在 TypeScript 中导入带类型的 `.sql` 文件，并在 Hono 中对 Cloudflare D1 执行查询。使用 Node.js 24.22.x 从 [Cloudflare Workers 起始模板](/docs/getting-started/cloudflare-workers)创建项目，再安装 Reylo 和 TypeScript 7.1：

```bash
npm create hono@latest my-app -- -t cloudflare-workers -i -p npm
cd my-app
npm install reylo@0.13.0
npm install -D typescript@7.1.2
```

## 1. 配置 TypeScript、Vite 和 D1 {#_1-configure-typescript-vite-and-d1}

在 `tsconfig.json` 中添加顶层 `contentMappers` 条目，同时保留起始模板现有的 `compilerOptions` 和 `include`：

```jsonc
"contentMappers": [{ "package": "reylo" }],
```

在 `vite.config.ts` 中，将 `reylo/vite` 注册在 `cloudflare()` 之前：

```ts
import { cloudflare } from '@cloudflare/vite-plugin'
import reylo from 'reylo/vite'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [reylo(), cloudflare()],
  build: { minify: true },
})
```

在 `cloudflare.config.ts` 中使用此占位 UUID 声明本地 D1 绑定（`cf d1 migrations apply --local` 不接受直接将绑定名称作为 ID）：

```ts
import { bindings, defineConfig } from 'cf/config'
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' }

export default defineConfig({
  worker: {
    name: 'my-app',
    compatibilityDate: '2026-12-08',
    entrypoint,
    env: {
      DB: bindings.d1({ id: '00000000-0000-4000-8000-000000000000' }),
    },
  },
})
```

## 2. 添加迁移 {#_2-add-a-migration}

在 `.reylo.yaml` 中配置 Reylo，指向本地 SQLite 文件：

```yaml
direct_url: sqlite:./dev.sqlite
```

在 `reylo/migrations/20260101000000_posts.sql` 中创建带示例数据行的迁移：

```sql
CREATE TABLE posts (
  slug TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  summary TEXT
) STRICT;

INSERT INTO posts (slug, title) VALUES ('hello', 'Hello Hono');
```

无需 Cloudflare 账户即可在本地运行迁移。`reylo migrate deploy` 只更新 `./dev.sqlite`，供本地类型分析与 Vite 构建使用，而 `cf d1 migrations apply --local` 会填充绑定到 `c.env.DB` 的独立本地 D1 数据库：

```bash
npx reylo migrate deploy
npx cf d1 migrations apply 00000000-0000-4000-8000-000000000000 --local --dir reylo/migrations
```

## 3. 通过 Hono 查询 D1 {#_3-query-d1-from-hono}

在 `src/get-post.sql` 中编写查询：

```sql
SELECT title, summary FROM posts WHERE slug = :slug
```

在 `src/index.ts` 中通过相对路径导入它，避免被 Cloudflare 的文本规则拦截：

```ts
import { Hono } from 'hono'
import getPost from './get-post.sql'

const app = new Hono<{ Bindings: Env }>()

app.get('/posts/:slug', async (c) => {
  const slug = c.req.param('slug')
  // post: { title: string; summary: string | null; } | null
  const post = await getPost.run(c.env.DB, { slug })
  return post ? c.json(post) : c.notFound()
})

export default app
```

## 4. 在本地检查类型并测试 {#_4-type-check-and-test-locally}

生成 `Env` 类型，运行类型检查，再通过 Hono CLI 发送请求。CLI 通过 Vite 运行本地 Worker，无需独立的开发服务器：

```bash
npm run typecheck -- --runExternalCode
npx hono request /posts/hello
npx hono request /posts/missing
```

请求 `/posts/hello` 返回状态 200，响应体为 `{"title":"Hello Hono","summary":null}`；请求 `/posts/missing` 返回 404（`404 Not Found`）。
