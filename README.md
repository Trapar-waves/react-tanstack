<p align="center">
  <img src="assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/react-tanstack

![npm version](https://img.shields.io/npm/v/@trapar-waves/react-tanstack)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/react-tanstack)
![License](https://img.shields.io/github/license/Trapar-waves/react-tanstack)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/react-tanstack)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/react-tanstack/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[中文](./readme/README-CN.md) | [日本語](./readme/README-JP.md) | [Русский язык](./readme/README-RU.md)

> Type-safe React template with TanStack Router, TanStack Query, and Tailwind CSS.

![React TanStack](assets/readme/hero.svg)

![React TanStack preview](assets/readme/preview.jpeg)

## 🚀 Live demo

[trapar-waves.github.io/react-tanstack](https://trapar-waves.github.io/react-tanstack/)

![Features](assets/readme/headers/features.svg)

- **Modern React Architecture:** Built with React 19.x for component-driven development.
- **Comprehensive State Management:** Server state via [@tanstack/react-query](https://tanstack.com/query) for caching, background updates, and data synchronization.
- **Advanced Routing:** [@tanstack/react-router](https://tanstack.com/router) for type-safe client-side navigation with nested route support.
- **Optimized Styling:** [Tailwind CSS](https://tailwindcss.com/) for utility-first styling with minimal configuration.
- **Type Safety:** Full TypeScript integration throughout the codebase.
- **Performance Optimization:** Built-in code splitting and lazy loading; optimized bundle size with Rsbuild.
- **Developer Experience:** Fast refresh during development.
- **CI/CD Ready:** GitHub Actions workflow for automated testing and releases.
- **Internationalization:** Structure for multi-language support.
- **Production-Ready:** Optimized build process and best practices implementation.

![Tech Stack](assets/readme/headers/tech-stack.svg)

- **Framework:** React 19.x
- **Type System:** TypeScript 5.x
- **State Management:** `@tanstack/react-query`
- **Routing:** `@tanstack/react-router`
- **Styling:** Tailwind CSS
- **Build Tool:** Rsbuild
- **Linting:** ESLint with `@antfu/eslint-config`
- **Package Manager:** pnpm

See the [package.json](./package.json) for a full list of dependencies.

![Getting Started](assets/readme/headers/getting-started.svg)

### Prerequisites

- Node.js >= 24
- pnpm, npm, or bun

### Installation

```bash
pnpm create trapar-waves
```

Alternative package managers:

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

Then pick the `react-tanstack` template, install dependencies with `pnpm install`, and start with `pnpm dev`.

![Project Structure](assets/readme/headers/project-structure.svg)

```
├── public/             # Static assets
├── src/                # Source code
│   ├── routes/         # File-based route definitions
│   │   └── __root.tsx  # Root layout component
│   ├── global.css      # Global styles and Tailwind imports
│   ├── index.tsx       # Entry point
│   ├── router.ts       # Router configuration
│   ├── routeTree.gen.ts # Auto-generated route tree
│   └── env.d.ts        # Environment type declarations
├── rsbuild.config.ts   # Rsbuild configuration
├── tsconfig.json       # TypeScript configuration
├── eslint.config.js    # ESLint configuration
└── package.json        # Project dependencies and scripts
```

## 🧹 Checklist

- [ ] Update `name` and `description` in `package.json`
- [ ] Replace the page title and favicon
- [ ] Change the copyright holder in `LICENSE`
- [ ] Delete `release.yml` (it publishes to npm) and any `pages.yml` you do not need
- [ ] Set `BASE_PATH` when deploying under a sub-path
- [ ] Remove the demo data

## 🧭 Which template?

| Template | Choose it when you need |
|---|---|
| React Tailwind | the smallest React + Tailwind base |
| React Mantine Tailwind | ready-made Mantine components plus Tailwind utilities |
| React TanStack | type-safe routing and server-state caching |
| React Ant Design Pro | an enterprise admin or dashboard shell |
| React Three MapLibre | 3D maps on MapLibre |
| React VisGL MapLibre | large-scale geospatial visualisation with Deck.gl |
| Vue Tailwind | a minimal Vue 3 base |
| CLI Template | a Node CLI with bundling and colored logs |
| LLM Template | a typed AI app with tests |

![Contributing](assets/readme/headers/contributing.svg)

Contributions are welcome and greatly appreciated! Please follow these steps to contribute:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

![License](assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 Author

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub Profile:** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 Links

- **Repository:** https://github.com/Trapar-waves/react-tanstack
- **Issues:** https://github.com/Trapar-waves/react-tanstack/issues
- **Website:** https://trapar-waves.github.io/website/
- **Docs:** https://trapar-waves.github.io/website/docs/

---

Named after the trapar waves of Eureka Seven — we just build templates that ride them.
