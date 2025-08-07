# UCD Use Case Diagram Command

## Usage:
```
/ucd:usecase <document_path>
```

## Description:
ユースケース図を作成するコマンドです。指定されたドキュメントを分析し、アクター、ユースケース、およびそれらの関係を特定して図式化します。システムの機能要件と利害関係者の関係を視覚的に表現します。

## Process:
1. ドキュメントからアクター（システムの利用者）を特定
2. 各アクターが実行するユースケース（機能）を抽出
3. ユースケース間の関係（包含、拡張）を特定
4. Mermaid形式でユースケース図を生成

## Interactive Features:
- アクターとユースケースの確認・修正
- 不明確なユースケースの詳細化をサポート
- ユースケース間の関係性の提案
- システム境界の明確化

## Example:
```
/ucd:usecase docs/requirements.md
```

## Output:
ドキュメントから抽出したアクターとユースケースに基づくユースケース図（Mermaid形式）
テンプレートファイルを上書きする

```mermaid
graph TB
    subgraph "オンラインショップシステム"
    UC1["商品を閲覧する"]
    UC2["商品を検索する"]
    UC3["商品を購入する"]
    UC4["支払いを処理する"]
    UC5["配送を手配する"]
    
    UC3 --> UC4
    UC3 --> UC5
    end
    
    Customer(("顧客")) --> UC1
    Customer --> UC2
    Customer --> UC3
    
    Admin(("管理者")) --> UC5
```