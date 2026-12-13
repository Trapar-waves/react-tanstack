<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/react-tanstack

![npm version](https://img.shields.io/npm/v/@trapar-waves/react-tanstack)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/react-tanstack)
![License](https://img.shields.io/github/license/Trapar-waves/react-tanstack)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/react-tanstack)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/react-tanstack/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[English](../README.md) | [日本語](./README-JP.md) | [Русский язык](./README-RU.md)

> 类型安全的 React 模板，集成 TanStack Router、TanStack Query 与 Tailwind CSS。

![React TanStack](../assets/readme/hero.svg)

![React TanStack 预览](../assets/readme/preview.jpeg)

## 🚀 在线演示

[trapar-waves.github.io/react-tanstack](https://trapar-waves.github.io/react-tanstack/)

![Features](../assets/readme/headers/features.svg)

- **现代 React 架构：** 基于 React 19.x 构建，支持组件驱动开发。
- **全面的状态管理：** 通过 [@tanstack/react-query](https://tanstack.com/query) 实现服务端状态管理，支持缓存、后台更新和数据同步。
- **高级路由功能：** [@tanstack/react-router](https://tanstack.com/router) 提供类型安全的客户端导航，支持嵌套路由。
- **优化的样式方案：** [Tailwind CSS](https://tailwindcss.com/) 实现工具优先的样式开发，配置简洁。
- **类型安全：** 全代码库集成 TypeScript。
- **性能优化：** 内置代码分割和懒加载；使用 Rsbuild 优化包体积。
- **开发体验：** 开发过程中支持快速刷新。
- **CI/CD 就绪：** GitHub Actions 工作流支持自动化测试和发布。
- **国际化：** 多语言支持架构。
- **生产就绪：** 优化的构建流程和最佳实践实现。

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **框架：** React 19.x
- **类型系统：** TypeScript 5.x
- **状态管理：** `@tanstack/react-query`
- **路由：** `@tanstack/react-router`
- **样式：** Tailwind CSS
- **构建工具：** Rsbuild
- **代码检查：** ESLint 配合 `@antfu/eslint-config`
- **包管理器：** pnpm

完整依赖列表参见 [package.json](../package.json)。

![Getting Started](../assets/readme/headers/getting-started.svg)

### 前置条件

- Node.js >= 24
- pnpm、npm 或 bun

### 安装

```bash
pnpm create trapar-waves
```

其他包管理器：

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

然后在模板列表中选择 `react-tanstack`，执行 `pnpm install` 安装依赖，再用 `pnpm dev` 启动。

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── public/             # 静态资源
├── src/                # 源代码
│   ├── routes/         # 基于文件的路由定义
│   │   └── __root.tsx  # 根布局组件
│   ├── global.css      # 全局样式和 Tailwind 导入
│   ├── index.tsx       # 入口点
│   ├── router.ts       # 路由配置
│   ├── routeTree.gen.ts # 自动生成的路由树
│   └── env.d.ts        # 环境类型声明
├── rsbuild.config.ts   # Rsbuild 配置
├── tsconfig.json       # TypeScript 配置
├── eslint.config.js    # ESLint 配置
└── package.json        # 项目依赖和脚本
```

## 🧹 使用清单

- [ ] 修改 `package.json` 的 `name` 与 `description`
- [ ] 替换页面标题与 favicon
- [ ] 修改 `LICENSE` 中的版权持有人
- [ ] 删除 `release.yml`（会发布到 npm）与不需要的 `pages.yml`
- [ ] 部署到子路径时设置 `BASE_PATH`
- [ ] 清掉示例数据

## 🧭 选哪个

| 模板 | 适用场景 |
|---|---|
| React Tailwind | 需要最小的 React + Tailwind 基座 |
| React Mantine Tailwind | 需要现成的 Mantine 组件与 Tailwind 工具类 |
| React TanStack | 需要类型安全路由与服务端状态缓存 |
| React Ant Design Pro | 需要企业级中后台骨架 |
| React Three MapLibre | 需要基于 MapLibre 的 3D 地图 |
| React VisGL MapLibre | 需要 Deck.gl 大规模地理可视化 |
| Vue Tailwind | 需要最小的 Vue 3 基座 |
| CLI Template | 需要带打包与彩色日志的 Node CLI |
| LLM Template | 需要带测试的类型化 AI 应用 |

![Contributing](../assets/readme/headers/contributing.svg)

欢迎贡献，非常感谢！请按照以下步骤贡献：

1. Fork 仓库
2. 创建特性分支（`git checkout -b feature/amazing-feature`）
3. 提交更改（`git commit -m 'Add some amazing feature'`）
4. 推送到分支（`git push origin feature/amazing-feature`）
5. 创建 Pull Request

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 作者

- **Rikka：** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub 主页：** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 链接

- **仓库：** https://github.com/Trapar-waves/react-tanstack
- **Issues：** https://github.com/Trapar-waves/react-tanstack/issues
- **官网：** https://trapar-waves.github.io/website/
- **文档：** https://trapar-waves.github.io/website/docs/

---

名字取自《交响诗篇》中的 trapar 波——我们只是造一些能乘上它们的模板。
