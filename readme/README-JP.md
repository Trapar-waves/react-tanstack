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

[English](../README.md) | [中文](./README-CN.md) | [Русский язык](./README-RU.md)

> TanStack Router、TanStack Query、Tailwind CSS を備えた型安全な React テンプレート。

![React TanStack](../assets/readme/hero.svg)

![React TanStack プレビュー](../assets/readme/preview.jpeg)

## 🚀 ライブデモ

[trapar-waves.github.io/react-tanstack](https://trapar-waves.github.io/react-tanstack/)

![Features](../assets/readme/headers/features.svg)

- **モダン React アーキテクチャ：** React 19.x を使用したコンポーネント駆動開発。
- **包括的な状態管理：** [@tanstack/react-query](https://tanstack.com/query) によるサーバー状態管理、キャッシュ、バックグラウンド更新、データ同期。
- **高度なルーティング：** [@tanstack/react-router](https://tanstack.com/router) による型安全なクライアントサイドナビゲーション、ネストされたルートサポート。
- **最適化されたスタイリング：** [Tailwind CSS](https://tailwindcss.com/) によるユーティリティファーストのスタイリング、最小限の設定。
- **型安全性：** コードベース全体にわたる完全な TypeScript 統合。
- **パフォーマンス最適化：** 組み込みのコード分割と遅延読み込み；Rsbuild による最適化されたバンドルサイズ。
- **開発者エクスペリエンス：** 開発中の高速リフレッシュ。
- **CI/CD 準備済み：** 自動テストとリリースのための GitHub Actions ワークフロー。
- **国際化：** 多言語サポートのための構造。
- **本番環境対応：** 最適化されたビルドプロセスとベストプラクティスの実装。

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **フレームワーク：** React 19.x
- **型システム：** TypeScript 5.x
- **状態管理：** `@tanstack/react-query`
- **ルーティング：** `@tanstack/react-router`
- **スタイリング：** Tailwind CSS
- **ビルドツール：** Rsbuild
- **リンティング：** ESLint（`@antfu/eslint-config`）
- **パッケージマネージャー：** pnpm

依存関係の完全なリストは [package.json](../package.json) を参照してください。

![Getting Started](../assets/readme/headers/getting-started.svg)

### 前提条件

- Node.js >= 24
- pnpm、npm、bun のいずれか

### インストール

```bash
pnpm create trapar-waves
```

その他のパッケージマネージャー：

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

次にテンプレート一覧から `react-tanstack` を選び、`pnpm install` で依存関係をインストールして、`pnpm dev` で起動します。

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── public/             # 静的アセット
├── src/                # ソースコード
│   ├── routes/         # ファイルベースのルート定義
│   │   └── __root.tsx  # ルートレイアウトコンポーネント
│   ├── global.css      # グローバルスタイルと Tailwind インポート
│   ├── index.tsx       # エントリーポイント
│   ├── router.ts       # ルーター設定
│   ├── routeTree.gen.ts # 自動生成されたルートツリー
│   └── env.d.ts        # 環境型宣言
├── rsbuild.config.ts   # Rsbuild 設定
├── tsconfig.json       # TypeScript 設定
├── eslint.config.js    # ESLint 設定
└── package.json        # プロジェクトの依存関係とスクリプト
```

## 🧹 チェックリスト

- [ ] `package.json` の `name` と `description` を変更する
- [ ] ページタイトルと favicon を差し替える
- [ ] `LICENSE` の著作権者を変更する
- [ ] `release.yml`（npm へ公開されます）と不要な `pages.yml` を削除する
- [ ] サブパス配下にデプロイする場合は `BASE_PATH` を設定する
- [ ] サンプルデータを削除する

## 🧭 どれを選ぶか

| テンプレート | こんなときに |
|---|---|
| React Tailwind | 最小構成の React + Tailwind ベースが欲しい |
| React Mantine Tailwind | 既製の Mantine コンポーネントと Tailwind ユーティリティを併用したい |
| React TanStack | 型安全なルーティングとサーバー状態キャッシュが欲しい |
| React Ant Design Pro | エンタープライズ向け管理画面の骨組みが欲しい |
| React Three MapLibre | MapLibre 上で 3D マップを描きたい |
| React VisGL MapLibre | Deck.gl で大規模な地理空間可視化をしたい |
| Vue Tailwind | 最小構成の Vue 3 ベースが欲しい |
| CLI Template | バンドルと色付きログを備えた Node CLI が欲しい |
| LLM Template | テスト付きの型安全な AI アプリが欲しい |

![Contributing](../assets/readme/headers/contributing.svg)

コントリビュートを歓迎します！以下の手順に従ってコントリビュートしてください：

1. リポジトリをフォーク
2. 機能ブランチを作成（`git checkout -b feature/amazing-feature`）
3. 変更をコミット（`git commit -m 'Add some amazing feature'`）
4. ブランチにプッシュ（`git push origin feature/amazing-feature`）
5. Pull Request を作成

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 作者

- **Rikka：** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub プロフィール：** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 リンク

- **リポジトリ：** https://github.com/Trapar-waves/react-tanstack
- **Issues：** https://github.com/Trapar-waves/react-tanstack/issues
- **ウェブサイト：** https://trapar-waves.github.io/website/
- **ドキュメント：** https://trapar-waves.github.io/website/docs/

---

名前は『エウレカセブン』のトラパー・ウェイヴに由来しています。
