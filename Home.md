---

## ✔ GitHub Wiki で ER 図を描くときの注意点
- Mermaid が GitHub Wiki で動くようになったので **普通に描ける**
- ただし **巨大な ER 図はレンダリングが遅い**
- スマホ閲覧時は図が折り返されにくく読みづらい  
  → 分割運用（User 周り、Order 周りなど）もアリ

---

## 必要なら…
- **あなたの DB 設計に合わせて ER 図を生成**
- **Mermaid をあなたの構成に合わせて最適化**
- **正規化（第1〜3正規形）を踏まえた改善案**

も全部手伝える。

もし今作ってるチャットアプリや API のテーブル構成があれば、  
そのまま書いてくれれば **完全版の ER 図にして返すよ。**
```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--o{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : included_in

    USER {
        int id
        string username
        string email
    }

    ORDER {
        int id
        int user_id
        datetime created_at
    }

    ORDER_ITEM {
        int id
        int order_id
        int product_id
        int quantity
    }

    PRODUCT {
        int id
        string name
        int price
    }