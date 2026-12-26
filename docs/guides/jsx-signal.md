# 信号 <Badge style="vertical-align: middle;" type="warning" text="实验性" />

`hono/jsx/signal` 为 Hono 的 JSX 提供信号。信号保存一个值，值发生变化时会更新读取它的部分。服务端的 `hono/jsx` 和客户端的 `hono/jsx/dom` 均可使用。

在客户端，推荐用信号替代 `useState()` 等钩子。信号体积小，仅更新页面中读取其值的部分。

从 v5 开始，钩子停止添加新功能。如果信号表现良好，能够用信号替代的钩子未来可能弃用。参阅[讨论](https://github.com/honojs/hono/issues/5706)。

::: warning
`hono/jsx/signal` 具有实验性。它在组件中的行为可能在 5.x 中发生变化。
:::

## 用法 {#usage}

```tsx
import { render } from 'hono/jsx/dom'
import { signal, computed } from 'hono/jsx/signal'

const count = signal(0)
const double = computed(() => count.value * 2)

function Counter() {
  return (
    <div>
      <p>
        {count} x 2 = {double}
      </p>
      <button onClick={() => count.value++}>Increment</button>
    </div>
  )
}

render(<Counter />, document.getElementById('root')!)
```

## 传递信号和读取 `.value` {#passing-a-signal-and-reading-value}

在 JSX 中有两种使用信号的方式，更新页面的行为不同。

直接传递信号时，只会更新文本或属性，组件不会重新运行。

```tsx
const name = signal('Hono')
const disabled = signal(false)

function Form() {
  return (
    <div>
      <p>Hello {name}</p>
      <button disabled={disabled}>Send</button>
    </div>
  )
}
```

在组件中读取 `.value` 时，值变化后会重新渲染组件。组件的结构依赖该值时，请使用这种方式。

```tsx
const user = signal<User | null>(null)

function Header() {
  return user.value ? (
    <p>{user.value.name}</p>
  ) : (
    <a href='/login'>Login</a>
  )
}
```

## API

### `signal()`

创建信号。通过 `.value` 读取和写入其值。

```ts
const count = signal(0)
count.value++
```

`peek()` 读取值时不建立追踪。`subscribe()` 会立即用当前值调用函数，在值变化时再次调用，并返回一个用于停止订阅的函数。

```ts
count.peek() // 1
const unsubscribe = count.subscribe((value) => console.log(value))
```

### `computed()`

从其他信号创建一个只读信号。只有读取的信号发生变化才会重新计算。

```ts
const double = computed(() => count.value * 2)
```

### `effect()`

运行函数，当它读取的信号变化时再次运行。如果函数返回另一个函数，将在下次运行之前及副作用被清理时调用它。`effect()` 返回清理副作用的函数。

```ts
const dispose = effect(() => {
  document.title = `Count: ${count.value}`
})
```

### `batch()`

函数内的变化会合并应用，因此读取这些变化的副作用或组件只运行一次。

```ts
batch(() => {
  first.value = 'Hono'
  last.value = 'Framework'
})
```

### `untracked()`

读取函数中的信号，但不追踪它们。

```ts
effect(() => {
  console.log(
    count.value,
    untracked(() => other.value)
  )
})
```

## 在组件中使用信号 {#signals-in-a-component}

可以在组件中调用 `signal()`、`computed()`、`effect()` 和 `subscribe()`。它们只在组件首次运行时创建，后续渲染会复用。组件卸载时会清理副作用。

```tsx
function Counter() {
  const count = signal(0)
  return <button onClick={() => count.value++}>{count}</button>
}
```

它们按调用顺序匹配，因此每次渲染都应按相同顺序调用。请勿在条件或循环中调用。顺序变化会抛出错误。

## 在服务端 {#on-the-server}

信号会按当前值渲染。

```tsx
const title = signal('Hello')

app.get('/', (c) => c.html(<h1>{title}</h1>))
```

组件中的 `effect()` 不会在服务端运行。

### 在组件之外创建信号 {#a-signal-created-outside-a-component}

在组件外（例如模块顶层）创建的信号会被所有请求共享。因此服务端渲染读取的是创建时的值，写入的值会被忽略。有值被忽略时会记录一次警告。

```tsx
const count = signal(0)

app.get('/', (c) => {
  count.value++ // ignored in the server render
  return c.html(<p>{count}</p>) // <p>0</p>
})
```

只在浏览器中写入这个信号。如果值仅适用于单个请求，请在组件内创建信号。

在组件外创建的 `computed()` 根据各信号的初始值进行计算。

在异步组件中，`await` 之后创建的信号也按相同方式处理。请在 `await` 之前创建。

## 限制 {#limitations}

- `style` 对象中不支持信号，例如 <code v-pre>style={{ color: sig }}</code>。请传入 `sig.value`。
- Deno 的 `precompile` JSX 转换会始终渲染传给布尔属性的信号，例如 `disabled={sig}`。请传入 `sig.value`。
- 在异步组件中，`await` 之后的 `effect()` 会在服务端运行。
