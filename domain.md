# UCD Domain Modeling Command

## Usage:
```
/ucd:domain <document_path>
```

## Description:
プロジェクトの用語集としてのドメインモデルを分析・作成するコマンドです。指定されたドキュメントを解析し、主要な概念（クラス）とそれらの関連性を特定して、クラス図形式で表現します。

## Process:
1. ドキュメントを読み込み、主要な名詞や概念を抽出
2. 各概念をクラスとして定義
3. クラス間の関連性を特定（関連、集約、継承など）
4. Mermaid形式でクラス図を生成

## Interactive Features:
- ユーザーに主要概念の確認を求める
- 見つからなかった可能性のある概念について質問
- クラス間の関係性の精緻化を支援
- 属性やメソッドの追加提案

## 注意点
ドメインモデルはプログラミング言語上のクラスではありません。あくまでドメイン上の概念です
入力に存在する単語のみで表現してください
入力に存在しない概念は書き込まないでください

## Example:
```
/ucd:domain docs/requirements.md
```

## Output:
ドキュメントから抽出した主要概念に基づくクラス図（Mermaid形式）
テンプレートファイルを上書きする

```mermaid
classDiagram
    class Customer {
        +String name
        +String email
        +placeOrder()
    }
    class Order {
        +Date orderDate
        +calculateTotal()
    }
    class Product {
        +String name
        +Number price
    }
    Customer "1" --> "many" Order : places
    Order "1" --> "many" Product : contains
```