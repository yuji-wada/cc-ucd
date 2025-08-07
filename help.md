# UCD Help Command

## Usage:
```
/ucd:help [command]
```

## Description:
ユースケース駆動開発（UCD）コマンドのヘルプ情報を表示します。特定のコマンドを指定した場合はそのコマンドの詳細情報を表示します。

## Available Commands:
- `init` - UCDプロジェクトの初期化
- `analyze` - ドキュメント分析
- `domain` - ドメインモデリング
- `usecase` - ユースケース図の作成
- `robustness` - ロバストネス図の作成
- `interact` - インタラクティブなモデリングセッション
- `export` - モデルのエクスポート
- `help` - ヘルプ情報の表示

## Workflow:
UCDコマンドの一般的なワークフローは以下の通りです：

1. プロジェクト初期化: `/ucd:init <project_name>`
2. ドキュメント分析: `/ucd:analyze <document_path>`
3. ドメインモデリング: `/ucd:domain <document_path>` または `/ucd:interact domain`
4. ユースケース図作成: `/ucd:usecase <document_path>` または `/ucd:interact usecase`
5. ロバストネス図作成: `/ucd:robustness <document_path>` または `/ucd:interact robustness`
6. モデルのエクスポート: `/ucd:export <model_type> --format <format>`

## Example:
```
/ucd:help domain
```

## Output:
```
## UCD Domain Modeling Command

ドメインモデルを作成するコマンド。指定されたドキュメントを分析して、主要な概念とその関係を特定し、クラス図形式で表現します。

### Usage:
```
/ucd:domain <document_path>
```

### Options:
- `--interactive` - インタラクティブモードで実行（/ucd:interact domain と同等）
- `--output <path>` - 出力ファイルのパスを指定

### Examples:
- `/ucd:domain docs/requirements.md`
- `/ucd:domain docs/requirements.md --interactive`
- `/ucd:domain docs/requirements.md --output models/domain_model.md`
```