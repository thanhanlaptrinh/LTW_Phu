# Kiến Trúc Hệ Thống (System Architecture) — Lá & Nụ Flower Shop

Tài liệu này mô tả cấu trúc phân tầng, luồng xử lý nghiệp vụ và sơ đồ thực thể liên kết (ERD) thực tế của dự án ASP.NET Core MVC **Lá & Nụ**.

---

## 1. Sơ đồ Kiến trúc Phân tầng (MVC Layers)

```mermaid
flowchart TD
    subgraph Client["Trình duyệt Client"]
        Browser["Trình duyệt (HTML5 / Bootstrap 5 / Vanilla JS)"]
        LocalStorage["Client Storage (Giỏ hoa, Yêu thích)"]
    end

    subgraph Presentation["Tầng Trình diễn (Presentation Layer)"]
        Controllers["Controllers (Home, Products, Orders, Admin...)"]
        Views["Razor Views (.cshtml)"]
        ViewComponents["ViewComponents (FeaturedProducts, CategoryNav)"]
    end

    subgraph Security["Tầng Bảo mật & Phân quyền"]
        Identity["ASP.NET Core Identity (Role-based: Admin, Staff, Customer)"]
        Antiforgery["AutoValidateAntiforgeryToken"]
    end

    subgraph DataAccess["Tầng Truy cập Dữ liệu (Data Access Layer)"]
        DbContext["FlowerShopDbContext (EF Core)"]
        Upgrade["SqliteSchemaUpgrade (Idempotent Schema Migration)"]
    end

    subgraph Storage["Tầng Lưu trữ (Persistence)"]
        SQLite[("CSDL SQLite: App_Data/FlowerShop.db")]
    end

    Browser <-->|HTTP GET / POST| Controllers
    Browser <--> LocalStorage
    Controllers --> Views
    Controllers --> ViewComponents
    Controllers --> Security
    Controllers --> DbContext
    DbContext --> Upgrade
    DbContext --> SQLite
```

---

## 2. Luồng Nghiệp vụ Đặt hàng & Xử lý Khuyến mãi (Order & Promotion Workflow)

Quy tắc bất biến: **Server luôn là nơi kiểm tra và tính toán giá cuối cùng (`EffectivePrice`). Client không thể can thiệp giá.**

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Khách hàng
    participant Browser as Trình duyệt (Cart)
    participant OrdersCtrl as OrdersController (Server)
    participant Db as FlowerShopDbContext
    participant SQLite as CSDL SQLite

    Customer->>Browser: Chọn hoa & Bấm đặt hàng (Checkout)
    Browser->>OrdersCtrl: POST /Orders/Checkout (Gửi danh sách ProductId + Số lượng)
    Note over OrdersCtrl: Server bắt đầu Transaction
    OrdersCtrl->>Db: Query Products theo ProductId
    Db->>SQLite: SELECT * FROM Products WHERE Id IN (...)
    SQLite-->>OrdersCtrl: Trả về dữ liệu sản phẩm gốc
    Note over OrdersCtrl: Kiểm tra tồn kho & Kiểm tra khuyến mãi:<br/>IsDiscountActive = (UtcNow >= Start && UtcNow <= End)<br/>EffectivePrice = Price * (100 - DiscountPercent) / 100
    OrdersCtrl->>Db: Tạo ShopOrder & ShopOrderItems (Lưu cố định UnitPrice = EffectivePrice)
    OrdersCtrl->>Db: Trừ tồn kho (StockQuantity -= Quantity)
    OrdersCtrl->>Db: Ghi nhận biến động kho InventoryMovement ("Sale")
    OrdersCtrl->>SQLite: COMMIT Transaction
    OrdersCtrl-->>Browser: RedirectToAction Confirmation (Mã đơn hàng)
    Browser-->>Customer: Hiển thị trang xác nhận đơn hàng thành công
```

---

## 3. Sơ đồ Quan hệ Thực thể Thực tế (ERD)

```mermaid
erDiagram
    AspNetUsers ||--o{ ProductReviews : "viết"
    Categories ||--o{ Products : "chứa"
    Products ||--o{ ProductReviews : "nhận"
    Products ||--o{ InventoryMovements : "biến động"
    Products ||--o{ OrderItems : "thuộc"
    Customers ||--o{ ShopOrders : "đặt"
    ShopOrders ||--|{ OrderItems : "bao gồm"

    Categories {
        int CategoryId PK
        string Name "Unique"
        string Slug "Unique"
        string Description
        bool IsActive
        datetime CreatedAt
    }

    Products {
        int ProductId PK
        int CategoryId FK
        string Name
        string Slug "Unique"
        string Description
        string Label
        int Price "Lưu INTEGER (VND x 100)"
        int DiscountPercent "0 đến 90%"
        datetime DiscountStartUtc "Nullable"
        datetime DiscountEndUtc "Nullable"
        int StockQuantity
        string ImageUrl
        bool IsActive
        bool IsFeatured
        datetime CreatedAt
        datetime UpdatedAt
    }

    ShopOrders {
        int OrderId PK
        string OrderCode "Unique"
        int CustomerId FK "Nullable"
        string RecipientName
        string RecipientPhone
        string DeliveryAddress
        datetime DeliveryDate
        string Status "Pending, Shipping, Completed, Cancelled..."
        int Subtotal
        int DeliveryFee
        int TotalAmount
        datetime CreatedAt
    }

    OrderItems {
        int OrderItemId PK
        int OrderId FK
        int ProductId FK "Nullable"
        string ProductName
        string ImageUrl
        int UnitPrice "Giá chốt tại thời điểm đặt"
        int Quantity
        int LineTotal
    }

    InventoryMovements {
        int InventoryMovementId PK
        int ProductId FK
        int QuantityChange
        string MovementType "Initial, Sale, Return, Adjustment"
        string ReferenceCode
        string Note
        datetime CreatedAt
    }
```
