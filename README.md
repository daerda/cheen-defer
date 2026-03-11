# cheen-defer

> Vue 3 延迟渲染组合式函数，优化首屏白屏时间

## 项目简介

`cheen-defer` 是一个基于 Vue 3 Composition API 的轻量级延迟渲染解决方案。通过利用 `requestAnimationFrame` 将大量组件的渲染任务分散到多个帧中执行，有效减少主线程阻塞，显著提升页面首屏加载性能和用户体验。

## 核心原理

项目核心是一个 `useDefer` 组合式函数，它通过控制计数器逐帧递增，让组件按批次条件渲染：

```js
// useDefer.js
export function useDefer(maxCount = 100) {
  const count = ref(0);
  let raqId = null;
  
  function updateFrame() {
    count.value++;
    if (count.value >= maxCount) return;
    raqId = requestAnimationFrame(updateFrame);
  }
  
  updateFrame();
  
  onUnmounted(() => {
    cancelAnimationFrame(raqId);
  });
  
  return function (n) {
    return count.value >= n;  // 当计数达到 n 时才渲染
  };
}
```

## 使用方法

```vue
<template>
  <div class="container">
    <!-- 使用 defer 控制组件延迟渲染 -->
    <heavy-comp v-for="n in 100" :key="n" v-if="defer(n)" />
  </div>
</template>

<script setup>
import { useDefer } from './useDefer';

// 创建 defer 函数，maxCount 默认为 100
const defer = useDefer(100);
</script>
```

## 项目结构

```
cheen-defer/
├── src/
│   ├── main.js           # 入口文件
│   ├── App.vue           # 演示页面
│   ├── useDefer.js       # 核心延迟渲染逻辑
│   └── components/
│       └── HeavyComp.vue # 模拟重组件示例
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## 技术栈

- **Vue 3** - 渐进式 JavaScript 框架
- **Vite** - 下一代前端构建工具

## 快速开始

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build
```

## 适用场景

- 长列表渲染优化
- 大量图表/卡片同时加载
- 复杂组件按需分帧渲染
- 首屏性能敏感的场景

