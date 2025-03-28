```mermaid
graph TD;
    User -->|создает| Order;
    Order -->|содержит| OrderItem;
    OrderItem -->|ссылается на| Product;
```