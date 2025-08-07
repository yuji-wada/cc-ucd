# UCD Interactive Modeling Command

## Usage:
```
/ucd:interact <model_type> [--file <file_path>]
```

## Description:
インタラクティブなモデリングセッションを開始するコマンドです。ユーザーとの対話的な会話を通じて、ドメインモデル、ユースケース図、ロバストネス図の作成・改良を行います。

## Model Types:
- `domain` - ドメインモデル（クラス図）
- `usecase` - ユースケース図
- `robustness` - ロバストネス図

## Process:
1. 選択されたモデルタイプに基づく対話セッションを開始
2. モデルの要素について質問・提案
3. ユーザーの回答に基づくモデルの改善・詳細化
4. 最終モデルの生成と保存

## Interactive Features:
- ステップバイステップのガイダンス
- 不明確な点の明確化
- 具体例の提示と質問
- モデル要素間の関連性の確認
- リアルタイムのフィードバックと修正提案

## Example:
```
/ucd:interact domain
```

## Output:
対話セッションの結果として改良されたモデル図（Mermaid形式）
すでにあるモデルファイルを更新する

```
## インタラクティブセッション

Claude: このプロジェクトの主要な概念（エンティティ）には何がありますか？

ユーザー: 顧客、商品、注文、カテゴリー

Claude: ありがとうございます。これらのエンティティ間の関係について教えていただけますか？例えば、「顧客」と「注文」の関係は？

ユーザー: 顧客は複数の注文を行うことができます。1対多の関係です。

Claude: わかりました。「商品」と「カテゴリー」の関係はいかがでしょうか？

ユーザー: 商品は1つのカテゴリーに属します。カテゴリーには複数の商品が含まれます。

Claude: 理解しました。これらの情報に基づいて以下のドメインモデルを作成しました：

```mermaid
classDiagram
    class Customer {
        +String name
        +String email
    }
    class Order {
        +Date orderDate
        +Number totalAmount
    }
    class Product {
        +String name
        +Number price
    }
    class Category {
        +String name
    }
    
    Customer "1" --> "many" Order : places
    Order "1" --> "many" Product : contains
    Category "1" --> "many" Product : includes
```

この図は正確ですか？他に追加すべき重要な属性やメソッドはありますか？
```