# ER図
```mermaid
erDiagram
    USER {
        string id PK "uuid"
        string name "ユーザー名"
        string email "メールアドレス"
        string password "hash化されたパスワード"
        string role_id FK "Roleテーブルのid"
    }
    ROLE{
        string id PK "uuid"
        string name "role名(salse, customer)"
    }
    ITEM {
        string id PK "uuid"
        string user_id FK "Userテーブルのid"
        string name "商品名"
        string description "商品詳細"
        number price "価格"
        string uom "単位(ドルや円)"
        string primary_category "カテゴリ1"
        string secondary_category "カテゴリ2"
    }
    ITEMIMAGE {
        string id PK "uuid"
        string item_id FK "Itemテーブルのid"
        string image_url "画像のURL"
        string description "画像の説明"
        number order "表示順序"
    }

    CART {
        string id PK "uuid"
        string user_id FK "Userテーブルのid"
    }
    CARTITEMS {
        string id PK "uuid"
        string cart_id FK "Cartテーブルのid"
        string item_id FK "Itemテーブルのid"
        number quantity "数量"
        number price "価格"
    }
    ORDER {
        string id PK "uuid"
        string user_id FK "Userテーブルのid"
        string delivery_address_id FK "DeliveryAddressテーブルのid"
        datetime order_date "注文日時"
        string status "注文状態"
        number total_price "総額"
    }
    ORDERITEMS {
        string id PK "uuid"
        string order_id FK "Orderテーブルのid"
        string item_id FK "Itemテーブルのid"
        number quantity "数量"
        number purchase_price "購入時価格"
    }
    DELIVERYADDRESS {
        string id PK "uuid"
        string user_id FK "Userテーブルのid"
        string address "配送先住所"
        string city "市区町村"
        string state "都道府県"
        string postal_code "郵便番号"
        string country "国"
        string phone_number "電話番号"
    }
　　REVIEW {
    　　string id PK "uuid"
    　　string user_id FK "Userテーブルのid"
    　　string item_id FK "Itemテーブルのid"
    　　string review_text "レビューテキスト"
    　　datetime review_date "レビュー日時"
    　　number rating "評価"
　　}
　　LIKE {
    　　string id PK "uuid"
    　　string user_id FK "Userテーブルのid"
    　　string review_id FK "Reviewテーブルのid"
　　}
　　INVENTORY {
    　　string id PK "uuid"
    　　string item_id FK "Itemテーブルのid"
    　　number quantity "在庫数"
    　　datetime last_update "最終更新日時"
　　}

　　USER ||--o{ CART : "creates"
　　USER ||--||ROLE : "has_role"
　　CART ||--o{ CARTITEMS : "contains"
　　ITEM ||--o{ CARTITEMS : "included_in"
    ITEM ||--o{ ITEMIMAGE : "has_images"
　　USER ||--o{ ORDER : "places"
　　ORDER ||--o{ ORDERITEMS : "includes"
　　ITEM ||--o{ ORDERITEMS : "ordered"
　　USER ||--o{ DELIVERYADDRESS : "specifies"
　　ORDER ||--|| DELIVERYADDRESS : "delivered_to"
　　USER ||--o{ REVIEW : "writes"
　　ITEM ||--o{ REVIEW : "reviewed"
　　USER ||--o{ LIKE : "likes"
　　REVIEW ||--o{ LIKE : "liked_by"
　　ITEM ||--o{ INVENTORY : "has_inventory"
   USER ||--o{ ITEM: "has_item"
```