# 利益管理ツール DB設計

```mermaid
erDiagram
  STOCK {
    int stock_id PK
    string symbol
    string name
  }
  ORDER {
    int order_id PK
    int stock_id FK
    int order_type "BUY/SELL"
    int quantity
    decimal price "decimal(14,4)"
    decimal target_rate "DECIMAL(6,4)"
    date order_date
  }
  DIVIDENDS{
    int dividends_id PK
    int stock_id FK
    decimal amount "decimal(14,4)"
    date dividends_date
  }
    STOCK ||--o{ ORDER : 注文
    STOCK ||--o{ DIVIDENDS : 配当
``` 
