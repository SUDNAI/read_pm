# 整体架构设计

## 项目架构

本项目采用 **Taro 3 + Vue 3** 跨端框架，编译目标为微信小程序平台。

## 分层架构

```
┌─────────────────────────────────────┐
│              Pages（页面层）           │
│  首页 / 课程 / 成绩 / 班级 / 个人中心    │
├─────────────────────────────────────┤
│          Components（组件层）          │
│  CustomNavBarPage / SmartScrollView  │
│  CourseCard / AssistantModal / ...   │
├─────────────────────────────────────┤
│            Stores（状态层）            │
│     Pinia: auth / magic-parent /     │
│     private-score / teacher-filter   │
├─────────────────────────────────────┤
│           API Layer（接口层）          │
│  12 个 API 模块 / 请求封装 / 错误处理   │
├─────────────────────────────────────┤
│           Utils（工具层）              │
│  日期处理 / 扫码 / 缓存 / 页面配置      │
└─────────────────────────────────────┘
```

## 关键设计决策

### 1. Taro 跨端框架

选用 Taro 而非原生微信小程序开发，原因：
- Vue 3 Composition API 提供更好的逻辑复用能力
- TypeScript 提供类型安全
- 组件化开发效率更高
- 未来可扩展至 H5 等其他平台

### 2. Pinia 状态管理

- 替代 Vuex，API 更简洁，TypeScript 支持更好
- 按业务模块拆分 store（auth、magic-parent、private-score）
- 支持跨页面的角色切换状态保持

### 3. 组件设计原则

- **插槽透出布局参数**：如 CustomNavBarPage 通过默认插槽透出 `navBarHeight`、`menuButtonLeft` 等，让调用方自由布局
- **函数式 prop 注入**：如 SmartScrollView 通过 `requestFunc` prop 注入请求逻辑，与具体业务解耦
- **兜底优先**：所有组件都处理了数据为空、字段缺失等异常场景

## 分包策略

利用微信小程序分包加载能力，按业务域拆分：
- 主包：首页、登录
- 分包：magic-parent（课程/直播/报告）、private-score（成绩）、profile（个人中心）、teacher（教师功能）
