# 超时中间件

超时中间件使您能够轻松管理应用程序中的请求超时。它允许您设置请求的最大持续时间，并可选择在超过指定超时时定义自定义错误响应。

## 导入

```ts
import { Hono } from 'hono'
import { timeout } from 'hono/timeout'
```

## 用法

以下是如何使用默认设置和自定义设置来使用超时中间件的方法：

默认设置：

```ts
const app = new Hono()

// Applying a 5-second timeout
app.use('/api/*', timeout(5000))

// Handling a route
app.get('/api/data', async (c) => {
  // Your route handler logic
  return c.json({ data: 'Your data here' })
})
```

自定义设置：

```ts
import { HTTPException } from 'hono/http-exception'

// Custom exception factory function
const customTimeoutException = (context) =>
  new HTTPException(408, {
    message: `Request timeout after waiting ${context.req.header(
      'Duration'
    )} seconds. Please try again later.`,
  })

// for Static Exception Message
// const customTimeoutException = new HTTPException(408, {
//   message: 'Operation timed out. Please try again later.'
// });

// Applying a 1-minute timeout with a custom exception
app.use('/api/long-process', timeout(60000, customTimeoutException))

app.get('/api/long-process', async (c) => {
  // Simulate a long process
  await new Promise((resolve) => setTimeout(resolve, 61000))
  return c.json({ data: 'This usually takes longer' })
})
```

新的错误堆栈

如果超时错误会报告给可观测性服务，请使用工厂函数：

```ts
timeout(
  5000,
  () => new HTTPException(504, { message: 'Gateway Timeout' })
)
```

传入异常实例时，每次超时都会复用该实例构造时的堆栈，这可能影响堆栈归因和错误指纹。

:::

## 注意事项

- 超时持续时间可以以毫秒为单位指定。如果超过指定的持续时间，中间件将自动拒绝承诺并可能抛出错误。

- 超时中间件不能与 stream 一起使用。因此，请结合使用 `stream.close` 和 `setTimeout`。

```ts
app.get('/sse', async (c) => {
  let id = 0
  let running = true
  let timer: number | undefined

  return streamSSE(c, async (stream) => {
    timer = setTimeout(() => {
      console.log('Stream timeout reached, closing stream')
      running = false
      stream.close()
    }, 3000) as unknown as number

    stream.onAbort(async () => {
      console.log('Client closed connection')
      running = false
      clearTimeout(timer)
    })

    while (running) {
      const message = `It is ${new Date().toISOString()}`
      await stream.writeSSE({
        data: message,
        event: 'time-update',
        id: String(id++),
      })
      await stream.sleep(1000)
    }
  })
})
```

## 中间件冲突

请注意中间件的顺序，尤其是在使用错误处理或其他与计时相关的中间件时，因为它可能会影响此超时中间件的行为。
