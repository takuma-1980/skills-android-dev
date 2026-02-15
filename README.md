# Android Development Skills for Claude Code

Claude CodeでAndroidアプリ開発を効率化するためのスキルセットです。
要件定義からプロジェクトセットアップ、UI実装、テスト、リリースまで、モダンなAndroid開発の全フェーズをカバーします。

## 📱 技術スタック

| カテゴリ | 技術 |
|---|---|
| 言語 | Kotlin |
| UI | Jetpack Compose + Material 3 |
| アーキテクチャ | MVVM (ViewModel + StateFlow) |
| DI | Hilt |
| ネットワーク | Retrofit + OkHttp + Moshi/kotlinx.serialization |
| ローカルDB | Room |
| ナビゲーション | Compose Navigation |
| 非同期処理 | Kotlin Coroutines + Flow |
| 画像 | Coil |
| テスト | JUnit 5 + MockK + Compose UI Test |

## 🛠️ スキル一覧

### 1. android-design
**要件定義・アーキテクチャ設計**
- アプリの機能分解と優先度付け
- MVVM アーキテクチャに基づくディレクトリ構成設計
- データモデル案の作成

**使用例:**
- 「タスク管理アプリの機能を整理して」
- 「MVVMでディレクトリ構成を提案して」

### 2. android-project-setup
**新規プロジェクトの基盤構築**
- Gradle (Kotlin DSL) + Version Catalog による依存関係管理
- Hilt/Compose の初期設定
- モダンなプロジェクト構造の生成

**使用例:**
- 「新規プロジェクトをセットアップして」
- 「Version Catalog の設定を作成して」

### 3. android-dev
**UI実装・データ層設計**
- Jetpack Compose によるUI実装
- Retrofit/Room によるAPI/Repository設計
- MVVM パターンに基づく状態管理

**使用例:**
- 「ログイン画面をComposeで実装して」
- 「ユーザー一覧取得のRepositoryを作って」

### 4. android-testing
**テストコード実装・品質保証**
- Unit/Integration/UIテストの実装
- テスト戦略の策定
- リリース前チェックリスト

**使用例:**
- 「ViewModelのユニットテストを書いて」
- 「リリース前のチェック項目を教えて」

### 5. android-review
**コードレビュー**
- Kotlinイディオムのチェック
- Compose 再コンポジション効率の検証
- メモリリーク・エラーハンドリングの確認

**使用例:**
- 「このコードをレビューして」
- 「Composeの実装を最適化して」

## 📁 ディレクトリ構造

```
android-dev/
├── README.md
├── .gitignore
├── android-design/
│   ├── SKILL.md
│   └── references/
│       └── architecture.md
├── android-dev/
│   ├── SKILL.md
│   └── references/
│       ├── api-repository.md
│       └── ui-patterns.md
├── android-project-setup/
│   ├── SKILL.md
│   └── references/
│       └── project-setup.md
├── android-testing/
│   ├── SKILL.md
│   └── references/
│       ├── testing.md
│       └── release-checklist.md
└── android-review/
    └── SKILL.md
```

## 🚀 使い方

Claude Codeで各スキルを呼び出すには、以下のようにリクエストしてください：

```bash
# 要件定義・設計
「ToDoアプリの機能分解をお願い」

# プロジェクトセットアップ
「新規プロジェクトを作成して。パッケージは com.example.todo」

# UI実装
「ログイン画面をComposeで実装して」

# テスト
「MainViewModelのテストを書いて」

# コードレビュー
「このコードをレビューして」
```

## 📝 開発フロー

1. **android-design** で要件整理・アーキテクチャ設計
2. **android-project-setup** でプロジェクトの基盤構築
3. **android-dev** でUI・データ層を実装
4. **android-testing** でテストコード作成
5. **android-review** でコードレビュー
6. リリース前に **android-testing** のチェックリストで品質確認

## 🎯 特徴

- **モダンな技術スタック**: Jetpack Compose、Kotlin Coroutines、Hilt など最新のAndroid開発技術に対応
- **フェーズ別スキル**: 開発の各段階に特化したスキルで効率的な実装が可能
- **ベストプラクティス**: State Hoisting、エラーハンドリング、テスタビリティを重視した設計
- **日本語対応**: すべてのドキュメントとサンプルコードが日本語で記述

## 📚 リファレンス

各スキルの `references/` ディレクトリに詳細なパターンとコード例を用意しています：

- `architecture.md` - MVVMアーキテクチャの詳細設計
- `ui-patterns.md` - Composeの実装パターン
- `api-repository.md` - API/Repository設計パターン
- `project-setup.md` - プロジェクト構成のテンプレート
- `testing.md` - テストコードのボイラープレート
- `release-checklist.md` - リリース前の確認項目

## 🤝 貢献

このスキルセットは継続的に改善されます。フィードバックや改善案があればお知らせください。

## 📄 ライセンス

MIT License
