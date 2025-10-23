# 01. 架构与技术选型

## 1.1. 整体架构概览 (The Big Picture)

本项目采用松耦合的**前后端分离架构**：

1.  **前端 (Frontend)**：React 应用，负责用户界面、状态管理、路由和 API 调用。
2.  **后端 (Backend)**：Node.js/Express API 服务，负责业务逻辑、数据持久化、认证和安全。
3.  **数据层 (Data Layer)**：MySQL 负责核心业务数据（如用户信息、车次信息），Redis 负责缓存和会话管理。

## 1.2. 前端 (React) 模块划分

| 模块 | 职责 | 依赖技术 |
| :--- | :--- | :--- |
| **`pages/`** | 页面路由与顶层布局（如 `/login`, `/search`） | React Router, React 18 |
| **`components/`** | 可复用的 UI 组件（如 `Header`, `Footer`, `SearchForm`） | Ant Design, Styled Components |
| **`store/`** | 全局状态管理和异步逻辑 | Redux Toolkit |
| **`services/`** | API 调用封装（Axios 实例和拦截器） | Axios |

## 1.3. 后端 (Node.js/Express) 模块划分

| 模块 | 职责 | 依赖技术 |
| :--- | :--- | :--- |
| **`routes/`** | 定义 API 路由（如 `/api/v1/user`） | Express.Router |
| **`controllers/`** | 处理请求和响应，调用服务层 | Express |
| **`services/`** | 核心业务逻辑（如订票算法、退款逻辑） | Node.js |
| **`models/`** | 数据库 Schema 定义和操作 | Sequelize (ORM) |

## 1.4. 数据流图 (示例：车票查询)

1.  **用户**在 `SearchForm` 组件输入信息并提交。
2.  **前端 Store** 发起 API 调用到 `/api/v1/tickets/search`。
3.  **后端 `routes`** 转发请求到 `TicketController`。
4.  **`TicketController`** 调用 `TicketService`。
5.  **`TicketService`** 检查 **Redis 缓存**。
6.  *若未命中：* 查询 **MySQL 数据库**中的车次和余票信息。
7.  *返回数据：* 经过 Service, Controller, Route 传回前端。
8.  **前端 Store** 更新状态，`TicketList` 组件渲染结果。