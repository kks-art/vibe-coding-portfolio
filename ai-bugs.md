# AI 翻车记录

记录 AI 生成代码时出的错、我是怎么发现、怎么修的。面试时从里面挑案例讲。

格式：

## YYYY-MM-DD | 项目 | 一句话标题

- 现象：
- 原因：
- 怎么发现：
- 修复：

---

## 2026-12-22 | todo-app | useEffect 里 setState 触发 ESLint 报错

- 现象：第一版用 `useEffect` 在挂载时读取 `localStorage` 并 `setState`，ESLint 规则 `react-hooks/set-state-in-effect` 报错。
- 原因：在 effect 里同步调用 setState 会触发额外渲染，React 19 / React Compiler 的 lint 规则不允许这种写法。
- 怎么发现：运行 `npm run lint` 报错。
- 修复：改用 `useSyncExternalStore` 订阅一个极简 store 读写 localStorage。
