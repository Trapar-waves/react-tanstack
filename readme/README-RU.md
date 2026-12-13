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

[English](../README.md) | [中文](./README-CN.md) | [日本語](./README-JP.md)

> Типобезопасный шаблон React с TanStack Router, TanStack Query и Tailwind CSS.

![React TanStack](../assets/readme/hero.svg)

![React TanStack превью](../assets/readme/preview.jpeg)

## 🚀 Демо

[trapar-waves.github.io/react-tanstack](https://trapar-waves.github.io/react-tanstack/)

![Features](../assets/readme/headers/features.svg)

- **Современная архитектура React:** Построен на React 19.x для компонентно-ориентированной разработки.
- **Полное управление состоянием:** Управление серверным состоянием через [@tanstack/react-query](https://tanstack.com/query) с кэшированием, фоновыми обновлениями и синхронизацией данных.
- **Расширенная маршрутизация:** [@tanstack/react-router](https://tanstack.com/router) для типобезопасной клиентской навигации с поддержкой вложенных маршрутов.
- **Оптимизированная стилизация:** [Tailwind CSS](https://tailwindcss.com/) для утилитарной стилизации с минимальной конфигурацией.
- **Безопасность типов:** Полная интеграция TypeScript по всей кодовой базе.
- **Оптимизация производительности:** Встроенное разделение кода и ленивая загрузка; оптимизированный размер бандла с Rsbuild.
- **Опыт разработчика:** Быстрое обновление во время разработки.
- **Готовность к CI/CD:** Рабочий процесс GitHub Actions для автоматического тестирования и выпусков.
- **Интернационализация:** Структура для поддержки нескольких языков.
- **Готовность к производству:** Оптимизированный процесс сборки и реализация лучших практик.

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **Фреймворк:** React 19.x
- **Система типов:** TypeScript 5.x
- **Управление состоянием:** `@tanstack/react-query`
- **Маршрутизация:** `@tanstack/react-router`
- **Стилизация:** Tailwind CSS
- **Инструмент сборки:** Rsbuild
- **Линтинг:** ESLint с `@antfu/eslint-config`
- **Пакетный менеджер:** pnpm

Полный список зависимостей смотрите в [package.json](../package.json).

![Getting Started](../assets/readme/headers/getting-started.svg)

### Предварительные требования

- Node.js >= 24
- pnpm, npm или bun

### Установка

```bash
pnpm create trapar-waves
```

Другие пакетные менеджеры:

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

Затем выберите шаблон `react-tanstack`, установите зависимости командой `pnpm install` и запустите `pnpm dev`.

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── public/             # Статические ресурсы
├── src/                # Исходный код
│   ├── routes/         # Определения маршрутов на основе файлов
│   │   └── __root.tsx  # Корневой компонент макета
│   ├── global.css      # Глобальные стили и импорты Tailwind
│   ├── index.tsx       # Точка входа
│   ├── router.ts       # Конфигурация маршрутизатора
│   ├── routeTree.gen.ts # Автоматически сгенерированное дерево маршрутов
│   └── env.d.ts        # Объявления типов окружения
├── rsbuild.config.ts   # Конфигурация Rsbuild
├── tsconfig.json       # Конфигурация TypeScript
├── eslint.config.js    # Конфигурация ESLint
└── package.json        # Зависимости и скрипты проекта
```

## 🧹 Чек-лист

- [ ] Измените `name` и `description` в `package.json`
- [ ] Замените заголовок страницы и favicon
- [ ] Укажите своего правообладателя в `LICENSE`
- [ ] Удалите `release.yml` (он публикует пакет в npm) и ненужный `pages.yml`
- [ ] Задайте `BASE_PATH`, если сайт разворачивается по подпути
- [ ] Удалите демонстрационные данные

## 🧭 Какой шаблон выбрать

| Шаблон | Когда выбирать |
|---|---|
| React Tailwind | нужен минимальный каркас React + Tailwind |
| React Mantine Tailwind | нужны готовые компоненты Mantine вместе с утилитами Tailwind |
| React TanStack | нужны типобезопасный роутинг и кэш серверного состояния |
| React Ant Design Pro | нужен корпоративный каркас админки или дашборда |
| React Three MapLibre | нужны 3D-карты на MapLibre |
| React VisGL MapLibre | нужна масштабная геовизуализация на Deck.gl |
| Vue Tailwind | нужен минимальный каркас Vue 3 |
| CLI Template | нужен CLI на Node с бандлингом и цветными логами |
| LLM Template | нужно типизированное AI-приложение с тестами |

![Contributing](../assets/readme/headers/contributing.svg)

Участие приветствуется и высоко ценится! Пожалуйста, следуйте этим шагам для вклада:

1. Fork репозиторий
2. Создайте ветку для новой функции (`git checkout -b feature/amazing-feature`)
3. Зафиксируйте изменения (`git commit -m 'Add some amazing feature'`)
4. Отправьте изменения в ветку (`git push origin feature/amazing-feature`)
5. Откройте Pull Request

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 Автор

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **Профиль GitHub:** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 Ссылки

- **Репозиторий:** https://github.com/Trapar-waves/react-tanstack
- **Issues:** https://github.com/Trapar-waves/react-tanstack/issues
- **Сайт:** https://trapar-waves.github.io/website/
- **Документация:** https://trapar-waves.github.io/website/docs/

---

Название вдохновлено волнами трапар из «Эврики 7» — мы просто делаем шаблоны, которые на них катаются.
