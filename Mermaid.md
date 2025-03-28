```mermaid
graph TD;
    User -->|создает| Order;
    Order -->|содержит| OrderItem;
    OrderItem -->|ссылается на| Product;
    User -->|управляет| UserViewSet;
    Product -->|управляется| ProductViewSet;
    Order -->|управляется| OrderViewSet;
    OrderItem -->|управляется| OrderItemViewSet;
    api_home -->|вызывает| collect_routes;
    collect_routes -->|использует| get_base_url;
```