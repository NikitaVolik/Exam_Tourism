```mermaid
erDiagram
    users ||..o{ items : "создаёт"
    users {
        int id PK
        varchar(50) login UK
        varchar(255) password_hash
        enum role
    }
    items {
        int id PK
        int user_id FK
        varchar(150) title
        varchar(500) description
        varchar(20) status
        timestamp created_at
    }
```