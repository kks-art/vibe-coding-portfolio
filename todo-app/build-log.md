# todo-app Build Log

- **项目目录**：`C:\Users\Lenovo\todo-app`
- **日期**：2026-12-22
- **技术栈**：Next.js 16.5.3（App Router）+ React 19.3.1 + TypeScript + Tailwind CSS 4.3.3
- **环境**：Node v20.19.4 / npm 10.8.2

## 需求（原始提示）

> 用 Next.js（App Router）+ TypeScript + Tailwind 创建一个待办清单页面：输入框添加待办、勾选完成、删除、显示未完成数量，数据存到 localStorage，刷新后不丢。只做一个页面，代码写得简单一点。

## 构建过程

1. **初始化项目**
   - 在空目录 `C:\Users\Lenovo\todo-app` 用 `create-next-app@latest` 生成项目（TypeScript、Tailwind、ESLint、App Router、非 `src` 目录、npm）。
   - 自动生成了 `.git` 仓库、`AGENTS.md`（Next.js 自动写入的双语规则提示）以及默认模板页面。

2. **实现页面**（`app/page.tsx`）
   - 单页面客户端组件（`"use client"`），只包含一个 `main` 区域。
   - 功能：输入框添加待办（自动 trim、空内容不添加）、勾选框切换完成状态（完成项加删除线）、删除按钮、底部显示「未完成：N 项」。
   - 持久化：
     - 第一版用 `useEffect` 挂载时读 `localStorage`，ESLint 的 React Compiler 规则（`react-hooks/set-state-in-effect`）报错。
     - 改为 `useSyncExternalStore` 订阅一个极简内存 store（`subscribe` / `getSnapshot` / `save`），以 JSON 字符串作为快照并用 `useMemo` 解析；既避免水合不一致，也满足 lint。
     - 存储 key：`todos`，格式：`[{ id, text, done }]`。

3. **调整元信息**（`app/layout.tsx`）
   - 标题与描述改为「待办清单」，`lang` 改为 `zh-CN`。

4. **验证**
   - `npm run lint`：通过（0 错误 0 警告）。
   - `npm run build`：通过，`/` 为静态预渲染。
   - 浏览器实测（`next dev --port 3123`）：
     - 添加「买牛奶」「写代码」→ 列表 2 项，未完成 2 项；
     - 勾选「买牛奶」→ 加删除线，未完成变 1 项；
     - 刷新页面 → 2 条数据与勾选状态保留；
     - 删除「写代码」→ 列表剩 1 项，刷新后仍保留；
     - 控制台无报错/警告。
   - 测试完成后清除了浏览器里的测试数据并停掉 dev server。

## 变更文件

| 文件 | 说明 |
| --- | --- |
| `app/page.tsx` | 待办清单页面（核心实现） |
| `app/layout.tsx` | 仅修改标题、描述与 `lang` |
| 其余 | `create-next-app` 脚手架文件，未改动 |

## 运行方式

```bash
cd C:\Users\Lenovo\todo-app
npm run dev
```

打开 http://localhost:3000 即可。
