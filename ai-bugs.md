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

---

## 2026-12-24 | register-app | 保存成功后再次提交非法金额，表单输入被清空

- 现象：成功保存一笔记录后，再输入非法金额（如 `abc`）提交，错误提示出现了，但金额和备注输入框被清空，用户需要重新填写。
- 原因：表单组件用 `state?.ok && state.savedAt ? state.savedAt : "initial"` 作为 React `key` 来触发成功后的重置。成功保存后 key 变成 `savedAt`，下一次校验失败返回的 state 没有 `savedAt`，key 又变回 `"initial"`，导致整个表单重新挂载、受控输入状态被重置。
- 怎么发现：在 Chrome 里做“成功保存后再提交非法金额”的回归测试时，发现错误提示正常但输入内容丢失。
- 修复：Server Action 在失败返回中保留上一次的 `savedAt`（`previousSavedAt`），前端统一使用 `state?.savedAt ?? "initial"` 作为 key；只有成功保存才更换 key 触发重置。重新实测失败后 `abc` 和备注内容都能保留。
