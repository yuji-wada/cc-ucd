# UCD Robustness Diagram Command

## Usage:
```
/ucd:robustness <document_path> [--usecase <usecase_name>]
```

## Description:
ロバストネス図を作成するコマンドです。指定されたドキュメントとユースケースに基づいて、ユーザーインターフェース要素、コントローラー、エンティティ間の相互作用を図式化します。ユースケースの実現方法を視覚的に表現し、設計の堅牢性を確保します。

## Process:
1. ドキュメントからユースケースのシナリオを抽出
2. 境界オブジェクト（ユーザーインターフェース）を特定
3. エンティティ（データモデル）を特定
4. コントローラー（処理ロジック）を特定
5. これらの要素間の相互作用を分析
6. Mermaid形式でロバストネス図を生成

## Element Types:
- **境界オブジェクト**: ユーザーとシステムの接点となるUI要素
- **エンティティ**: システムが管理する情報・データ
- **コントローラー**: ビジネスロジックを実装する処理

## Interactive Features:
- シナリオの詳細化をサポート
- 不明確な要素の特定を支援
- 相互作用の流れを確認・修正
- 設計上の問題点を指摘

## Example:
```
/ucd:robustness docs/requirements.md --usecase "商品を購入する"
```

## Output:
選択されたユースケースに基づくロバストネス図（Mermaid形式）
テンプレートファイルを上書きする

```mermaid
graph LR
    %% アクター
    Actor((顧客))
    
    %% 境界オブジェクト（UI）
    B1[商品一覧画面]:::boundary
    B2[商品詳細画面]:::boundary
    B3[ショッピングカート画面]:::boundary
    B4[注文確認画面]:::boundary
    
    %% エンティティ（データ）
    E1[(商品)]:::entity
    E2[(ショッピングカート)]:::entity
    E3[(注文)]:::entity
    
    %% コントローラー（処理）
    C1{商品検索処理}:::control
    C2{カート追加処理}:::control
    C3{注文処理}:::control
    
    %% 相互作用
    Actor --> B1
    B1 --> C1
    C1 --> E1
    C1 --> B2
    B2 --> C2
    C2 --> E2
    E2 --> B3
    B3 --> C3
    C3 --> E3
    C3 --> B4
    
    classDef boundary fill:#8ff,stroke:#888
    classDef entity fill:#ffa,stroke:#888
    classDef control fill:#f96,stroke:#888
```