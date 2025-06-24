# createTypedEvent

[![npm version](https://img.shields.io/npm/v/@misaka17535/create-typed-event.svg)](https://www.npmjs.com/package/@misaka17535/create-typed-event)

中文 | [English](https://github.com/Misaka-0x447f/createTypedEvent)


带类型、自动补全、一键解绑。更现代的简单事件管理器，具有内建 react 支持，在内部项目中久经考验。

……而且说真的，飞线有什么不好(

gist 历史：https://gist.github.com/Misaka-0x447f/0c37018ae7bd944cbff54d27b6d4fd9f

## 对比

- redux
  - 太太太太太复杂了。要简单的创建一个事件，你得写 reducer、store、还要用字符串把事件名再写一遍……
- mitt / nodejs `EventEmitter`
  - 需要你用和 node.js 一样风格的 api，也就是要写 key：`emitter.on('xxx'...`。这对自动补全很不友好，而且为什么不把 key 写进 payload 里呢？
  - 不返回取消订阅方法。
  - 也不支持获取当前值。
- jotai
  - 要创建一个等价替代，需要创建 atom，再创建 store 来 sub 这个 atom，而且 sub 一次就要创建一个 store。
- react.js 的 context
  - 响应慢，在高频事件中很不适用。比如左边拖拽右边同步移动的情况，走 react 就会不跟手。
  - 仅限 react 环境，处理不了 vanilla-js 的事件通信需求。
  - 如果隔着非常远的两个组件需要通信，context 可能会写在根组件上，然后就会把根组件变成圣诞树...
- valtio
  - 不错的库，但是用了 Proxy，效率可能不够高并且无法代理复杂的对象。
- rxjs
  - 面向对象：需要你创建一个 Observable/Subject 对象。你大概不喜欢创建对象，对吧？
  - 包体积很大，且 API 很复杂，听起来就需要一本动物书（O'Reilly）才能讲明白。
- 其他库
  - 能同时做到带类型、自动补全、一键解绑的库我还没见到过。
  - 所以我相信我做出来的这个解决方案有自己独特的价值。

## 用法

传统的 unsubscribe 方法：

```typescript
import { createTypedEvent } from '@misaka17535/create-typed-event'

type Payload = { ready: boolean }
const networkStateChange = createTypedEvent<Payload>()

const handler = (payload: Payload) => console.log(payload)
networkStateChange.sub(handler)
networkStateChange.dispatch({ready: true})
networkStateChange.unsub(handler)
```
`>>> { ready: true }`

简化的 unsubscribe 方法：

```typescript
import { createTypedEvent } from '@misaka17535/create-typed-event'

const misakaStateChange = createTypedEvent<{ selfDestructionInProgress: boolean }>()
const unsub = misakaStateChange.sub((payload) => console.log(payload)) // returns unsub function without defining handler outside
misakaStateChange.dispatch({selfDestructionInProgress: true})
unsub()
```
`>>> { selfDestructionInProgress: true }`

创建一个“事件总线”:

```typescript
import { createTypedEvent } from '@misaka17535/create-typed-event'

export const eventBus = {
    alice: createTypedEvent(),
    bob: createTypedEvent<{ isE2eEncryption: boolean }>()
}
eventBus.bob.dispatch({isE2eEncryption: true})
```

具备 React hook 支持：
```typescript
import { createTypedEventMemorized } from '@misaka17535/create-typed-event/react'
const marketPriceUpdateEvent = createTypedEventMemorized<number>();

import { useTypedEventValue } from '@misaka17535/create-typed-event/react'
const [marketPrice, setMarketPrice, marketPriceRef] = useTypedEventValue(marketPriceUpdateEvent);
```

## API

### `import { createTypedEvent, type TypedEvent } from '@misaka17535/create-typed-event'`

- `type TypedEvent<Payload>`  
  - `createTypedEvent` 返回的类型。

- `createTypedEvent<Payload>(dispatchLastValueOnSubscribe?: boolean): TypedEvent<Payload>`  
  创建一个新的事件单元。  
  - **参数：**
    - `dispatchLastValueOnSubscribe`  
      可选，默认为 `false`。  
      如果 `dispatchLastValueOnSubscribe` 为 `true`，会将最新值分发给新订阅者。
  - **返回值：**  
    返回一个包含以下内容的对象：
    - `sub(callback: (payload: Payload) => void): () => void`  
      订阅事件，返回一个无需原始回调的取消订阅方法。
    - `unsub(callback: (payload: Payload) => void): void`  
      使用原始回调取消订阅事件。
    - `dispatch(payload: Payload): void`  
      触发事件，传入指定的 `payload`。
    - `once(callback: (payload: Payload) => void): () => void`  
      仅订阅一次事件，返回一个无需原始回调的取消订阅方法。
    - `get value(): Payload | undefined`  
      提供当前事件值的 [getter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get)。

---

### `import { useTypedEvent, createTypedEventMemorized } from '@misaka17535/create-typed-event/react'`

- `useTypedEvent(event: TypedEvent): HybridState`  
  将 TypedEvent 作为 React State 使用。  
  - **返回值：**  
    返回一个包含以下内容的元组：
    - `value: Payload | undefined`  
      当前事件的值。
    - `setValue: (payload: Payload) => void`  
      更改事件值的函数。
    - `ref: React.MutableRefObject<Payload | undefined>`  
      一个保存当前事件最新值的 `ref`，适用于在 effect 或回调中访问最新状态。

- `createTypedEventMemorized<Payload>(dispatchLastValueOnSubscribe?: boolean)`  
  在 React 组件内部创建 `TypedEvent`，参数和返回值与 `createTypedEvent` 相同。