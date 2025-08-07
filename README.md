# UCD - ユースケース駆動開発支援コマンド

## 概要
UCDコマンドは、ユースケース駆動開発（Use Case Driven Development）プロセスを支援するためのツールセットです。ドキュメントからドメインモデル、ユースケース図、ロバストネス図を作成し、要件からシステム設計への移行をスムーズに行うことができます。

## 主要コマンド
- `/ucd:help` - 使用可能なコマンドとヘルプ情報の表示
- `/ucd:init <project_name>` - UCDプロジェクトの初期化
- `/ucd:analyze <document_path>` - ドキュメント分析
- `/ucd:domain <document_path>` - ドメインモデリング
- `/ucd:usecase <document_path>` - ユースケース図の作成
- `/ucd:robustness <document_path>` - ロバストネス図の作成
- `/ucd:interact <model_type>` - インタラクティブなモデリングセッション
- `/ucd:export <model_type>` - モデルのエクスポート

## ワークフロー
UCDコマンドの一般的なワークフローは以下の通りです：

1. プロジェクト初期化: `/ucd:init <project_name>`
2. ドキュメント分析: `/ucd:analyze <document_path>`
3. ドメインモデリング: `/ucd:domain <document_path>`
4. ユースケース図作成: `/ucd:usecase <document_path>`
5. ロバストネス図作成: `/ucd:robustness <document_path>`
6. モデルのエクスポート: `/ucd:export <model_type> --format <format>`

## インタラクティブ機能
各コマンドはインタラクティブに実行できます。ユーザーとの対話を通じてモデルを改善し、理解を深めることができます。インタラクティブセッションを明示的に開始するには、`/ucd:interact <model_type>` コマンドを使用します。

## 例
```
# プロジェクトの初期化
/ucd:init online_shop_system

# 要件ドキュメントの分析
/ucd:analyze docs/requirements.md

# ドメインモデルの作成（インタラクティブモード）
/ucd:interact domain

# ユースケース図の作成
/ucd:usecase docs/requirements.md

# ロバストネス図の作成
/ucd:robustness docs/requirements.md --usecase "商品を購入する"

# モデルのエクスポート
/ucd:export all --format markdown --output ./models/all_models.md
```

## 詳細情報
各コマンドの詳細情報は `/ucd:help [command]` で確認できます。