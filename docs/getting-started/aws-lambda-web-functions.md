# AWS Lambda Web Functions

[AWS Lambda Web Functions](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-create.html) 是 AWS Lambda 的一种形式，可以运行标准 HTTP 服务器。应用监听一个端口，Lambda 将 HTTPS 请求发给应用。

Web Function 运行普通的 Node.js HTTP 服务器，因此可在 Hono 中使用 [Node.js 适配器](/docs/getting-started/nodejs)，无需安装 `@hono/aws-lambda` 等事件到 HTTP 的适配器。

::: tip
AWS 已将原来的 Lambda 函数更名为“Event Functions”。要使用这种函数，请参阅 [AWS Lambda Event Functions](/docs/getting-started/aws-lambda) 指南。
:::

## Hello World

服务器必须监听 `AWS_LAMBDA_HTTP_ENDPOINT` 环境变量指定的主机和端口，其值采用 `host:port` 格式。

```ts
import { serve } from '@hono/node-server'
import { Hono } from 'hono'

const app = new Hono()

app.get('/', (c) => c.text('Hello Hono!'))

const [hostname, port] = (
  process.env.AWS_LAMBDA_HTTP_ENDPOINT || 'localhost:3000'
).split(':')

serve({ fetch: app.fetch, hostname, port: Number(port) })
```

## 流式响应 {#streaming}

Web Functions 支持流式响应，可与 Node.js 中一样使用[流式传输助手](/docs/helpers/streaming)。请求保持打开，直到应用结束响应、客户端断开连接或达到超时。

## 了解更多 {#learn-more}

- [创建 Web Function](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-create.html)
- [Web Function 示例](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-samples.html)，其中包含一个 Hono 示例
