# UCD Export Models Command

## Usage:
```
/ucd:export <model_type> [--format <format>] [--output <output_path>]
```

## Description:
作成したモデルを様々な形式で出力するコマンドです。ドメインモデル、ユースケース図、ロバストネス図をMermaid、PNG、SVGなどの形式でエクスポートします。

## Model Types:
- `domain` - ドメインモデル（クラス図）
- `usecase` - ユースケース図
- `robustness` - ロバストネス図
- `all` - すべてのモデル

## Export Formats:
- `mermaid` - Mermaidマークダウン形式（デフォルト）
- `markdown` - 説明付きMarkdown形式
- `json` - JSON形式（プログラム処理用）
- `png` - PNG画像形式
- `svg` - SVG画像形式

## Process:
1. 指定されたモデルタイプのデータを取得
2. 指定された形式に変換
3. 出力ファイルに保存または表示

## Interactive Features:
- エクスポート前のモデル確認
- 出力形式の推奨
- 複数モデルの一括エクスポート
- 出力カスタマイズオプション

## Example:
```
/ucd:export domain --format svg --output ./models/domain_model.svg
```

## Output:
指定された形式でモデルをエクスポート

```
## エクスポート完了

ドメインモデルを SVG 形式で ./models/domain_model.svg に出力しました。

他のモデルもエクスポートしますか？以下のコマンドを使用できます：
- `/ucd:export usecase --format svg --output ./models/usecase_diagram.svg`
- `/ucd:export robustness --format svg --output ./models/robustness_diagram.svg`
- `/ucd:export all --format markdown --output ./models/all_models.md`
```