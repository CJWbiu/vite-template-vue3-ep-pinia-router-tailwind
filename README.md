# vite-template-vue3-ep-pinia-router-tailwind

一个最基础的 Vite 模板，集成以下技术栈：

- Vue 3 + TypeScript
- Vue Router
- Pinia
- Tailwind CSS
- Element Plus

## 本地开发

```bash
pnpm install
pnpm dev
```

## 模板结构

- `src/router`：路由配置
- `src/stores`：Pinia store 与入口
- `src/views`：基础页面示例
- `src/styles/index.css`：Tailwind 与全局样式入口

## 发布为 Vite 模板

Vite 模板的 npm 包名格式为：`vite-template-<template-name>`。
当前包名是 `vite-template-vue3-ep-pinia-router-tailwind`，所以 `<template-name>` 为：

`vue3-ep-pinia-router-tailwind`

### 1) 发布到 npm

```bash
npm login
npm publish --access public
```

### 2) 使用模板创建项目

```bash
npm create vite@latest my-app -- --template vue3-ep-pinia-router-tailwind
```
