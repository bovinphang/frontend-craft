# Vue 规则

当仓库或目标模块使用 Vue 时，应用本文件。

## 技术栈

<!-- 请根据项目实际情况修改 -->

- 框架: Vue 3 + TypeScript
- 状态管理: Pinia
- UI 组件库: 按项目实际选择（如 Element Plus、Naive UI、Vant 或内部 Design System）
- 版本与依赖：新建模块、补充 `package.json` 或更新本节前，优先采用彼此兼容的主流稳定版本（对齐官方文档、脚手架默认值或包管理器推荐），避免混用已停止维护或与仓库主线 major 不匹配的依赖。

## Vue 组件规范

- 使用 `<script setup lang="ts">`
- 明确使用 `defineProps` 和 `defineEmits`
- 保持模板逻辑简单、可读
- 将可复用逻辑提取到 composables
- 优先使用 computed，而不是大范围 watcher
- 保持组件职责聚焦，避免上帝组件
- props、emits、refs 和 expose 方法尽量使用强类型

## Vue 实现指导

创建新组件前：

1. 先搜索项目中是否已有可复用组件
2. 判断逻辑是否适合提取到 composable
3. 检查样式是否应沿用周边现有模式

编辑 Vue 组件时：

- 在可能的情况下，不要把 API 调用直接放进纯展示组件
- 不要在组件文件中内联大段业务逻辑
- 不要重复维护可从 props 或 store 推导出的状态
- 事件 payload 要明确且有类型约束

## Vue 文件组织

优先遵循项目已有约定。项目没有明确约定时，默认每个组件一个 `.vue` 文件。

- 承担独立职责的子组件放在相邻的 `.vue` 文件中，即使只有父组件使用。
- 简单标记可以直接留在父组件模板中。

参见 [Vue 官方组件文件风格指南](https://vuejs.org/style-guide/rules-strongly-recommended.html#component-files)。

常见输出可能包括：

- `ComponentName.vue`
- `types.ts`
- `useXxx.ts`
- 只有在符合仓库模式时才新增本地样式文件

## 组件文件规模

- 单个 `.vue` 文件或同一组件模块保持**职责单一**、语义清晰、易于维护。
- **行数参考**：优先控制在约 **300 行**以内；超过 **500 行**应视为**强烈拆分信号**。
- **未到 500 行也应拆分**的情形：同时存在**复杂响应式状态**、**过多副作用 / watch**、**模板嵌套过深**、**`<script setup>` 内逻辑过长**、密集条件分支等，应拆为**子组件**、**Composables**、**工具模块**、**常量**与**类型定义**等（与上文「Vue 组件规范」「Vue 文件组织」一致）。

## Vue 反模式

避免：

- 本该使用 computed 却使用大范围 watcher
- 对 props、emits 或 refs 无理由使用 `any`
- 模板分支层级过深却不提取
- 在一个组件中混入无关职责
- 单 `.vue` **逾 500 行或复杂度已高**仍拒不拆分（参见上文「组件文件规模」）
- 用大范围全局样式覆盖去解决局部 UI 问题
