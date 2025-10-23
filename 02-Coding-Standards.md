# 02. 编码与文件规范

## 2.1. 文件命名规范

* **组件 (React Components)**: 采用 **PascalCase**，如 `TicketSearchForm.tsx`。
* **页面/路由 (Pages/Routes)**: 采用 **kebab-case**，如 `search-result.tsx`。
* **配置/工具函数 (Config/Utils)**: 采用 **camelCase**，如 `authUtils.ts`。
* **后端路由/控制器**: 采用 **kebab-case** 或 **snake_case**，如 `user-routes.js`。

## 2.2. 前端目录结构 (基于 React)

```text
frontend/src
├── components/     # 可复用 UI 组件
│   ├── common/     # 全局通用组件 (Header, Footer, Layout)
│   ├── tickets/    # 车票相关组件 (TicketCard, SeatPicker)
│   └── forms/      # 表单相关组件
├── pages/          # 页面级组件/路由
├── store/          # Redux 状态管理文件
├── styles/         # 全局样式
├── api/            # API 客户端和服务封装
└── hooks/          # 自定义 Hooks
```

## 2.3. Ant Design (UI) 使用规范

1.  **主题色：** 严格遵循 12306 官方的红蓝色调，禁止自定义颜色。
2.  **默认组件：** 优先使用 Ant Design 提供的基础组件（Button, Input, Table, Form）。
3.  **样式定制：** 仅使用 CSS Modules 或 Styled Components 进行局部、非侵入性的样式覆盖。

## 2.4. TypeScript 规范

* **接口/类型定义：** 统一使用 `interface` 定义对象结构，使用 `type` 定义复杂类型别名。
* **严格模式：** 必须在严格模式下编译通过。

## 2.5. AI 强制引用规范 (对智能体角色的要求)

AI 在执行任何编码任务时，必须：

1.  在生成文件前，检查本文件定义的**文件命名规范**。
2.  在创建新组件或 API 文件时，检查本文件定义的**目录结构**。