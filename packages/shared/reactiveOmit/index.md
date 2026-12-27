---
category: Reactivity
---

# reactiveOmit

从响应式对象中动态地排除字段。

## 用法

### 基本用法

```ts
import { reactiveOmit } from '@vueuse/core'

const obj = reactive({
  x: 0,
  y: 0,
  elementX: 0,
  elementY: 0,
})

const picked = reactiveOmit(obj, 'x', 'elementX') // { y: number, elementY: number }
```

传入键名时，`reactiveOmit` 返回源对象的实时视图。读取、写入、删除、`in` 检查和枚举操作都会作用于源对象，并且这些操作都不会看到被省略的键：

```ts
picked.y = 10 // sets `obj.y`

'x' in picked // false
Object.keys(picked) // ['y', 'elementY']
```

该视图保留源对象的响应性。例如，从组件 props 中省略部分键后的结果仍然是浅响应式的，并且在开发环境中与 props 一样只读。

### 条件用法

```ts
import { reactiveOmit } from '@vueuse/core'

const obj = reactive({
  bar: 'bar',
  baz: 'should be omit',
  foo: 'foo2',
  qux: true,
})

const picked = reactiveOmit(obj, (value, key) => key === 'baz' || value === true)
// { bar: string, foo: string }
```

### 场景

#### 有选择地将属性传递给子组件

```vue
<script setup lang="ts">
import { reactiveOmit } from '@vueuse/core'

const props = defineProps<{
  value: string
  color?: string
  font?: string
}>()

const childProps = reactiveOmit(props, 'value')
</script>

<template>
  <div>
    <!-- 只将 "color" 和 "font" 属性传递给子组件 -->
    <ChildComp v-bind="childProps" />
  </div>
</template>
```
