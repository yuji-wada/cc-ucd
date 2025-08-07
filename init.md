# UCD Project Initialization Command

## Usage:
```
/ucd:init <project_name>
```

## Description:
ユースケース駆動開発プロジェクトを初期化するコマンドです。プロジェクト用のディレクトリ構造を作成し、必要なファイルテンプレートを生成します。

## Process:
1. プロジェクトディレクトリの作成
2. 基本的なドキュメントテンプレートの生成
3. プロジェクト構成ファイルの初期化
4. ユースケース駆動開発プロセスの説明

## Generated Structure:
```
<project_name>/
  ├── docs/
  │   ├── requirements/
  │   ├── domain/
  │   ├── usecases/
  │   └── design/
  ├── models/
  │   ├── domain_model.md
  │   ├── usecase_diagram.md
  │   └── robustness_diagrams/
  └── ucd_project.json
```

## Interactive Features:
- プロジェクトの目的と範囲の定義
- 主要ステークホルダーの特定
- 初期ユースケースのブレインストーミング
- プロジェクト計画の立案支援

## 注意点
- テンプレートを作成するとき、対象ドメインの中身を記述しないこと

## Example:
```
/ucd:init online_shop_system
```

## Output:
プロジェクト初期化結果と次のステップの提案

```
## プロジェクト初期化完了

プロジェクト 'online_shop_system' を初期化しました。

### 次のステップ:
1. ドキュメントを docs/requirements/ ディレクトリに配置してください
2. `/ucd:analyze <document_path>` コマンドでドキュメント分析を実行
3. `/ucd:domain <document_path>` コマンドでドメインモデリングを実行
4. `/ucd:usecase <document_path>` コマンドでユースケース図を作成
5. `/ucd:robustness <document_path>` コマンドでロバストネス図を作成

詳細なヘルプは `/ucd:help` で確認できます。
```