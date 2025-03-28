```mermaid
classDiagram
    class User {
        +int id
        +string username
        +string email
        +datetime date_joined
    }

    class Product {
        +int id
        +string name
        +decimal price
    }

    class Order {
        +int id
        +User user
        +datetime created_at
    }

    class OrderItem {
        +int id
        +Order order
        +Product product
        +int quantity
    }

    class UserViewSet {
        +list queryset
        +UserSerializer serializer_class
    }

    class ProductViewSet {
        +list queryset
        +ProductSerializer serializer_class
    }

    class OrderViewSet {
        +list queryset
        +OrderSerializer serializer_class
    }

    class OrderItemViewSet {
        +list queryset
        +OrderItemSerializer serializer_class
    }

    class api_home {
        +GET Возвращает список всех маршрутов API
    }

    class collect_routes {
        +Рекурсивно собирает маршруты API
    }

    class get_base_url {
        +Определяет базовый URL (локально или GitHub Codespaces)
    }

    User "1" --> "many" Order : создает
    Order "1" --> "many" OrderItem : содержит
    OrderItem "1" --> "1" Product : относится к
    OrderItem "many" --> "1" Order : принадлежит

    UserViewSet --> User : управляет
    ProductViewSet --> Product : управляет
    OrderViewSet --> Order : управляет
    OrderItemViewSet --> OrderItem : управляет

    api_home --> collect_routes : вызывает
    collect_routes --> get_base_url : использует