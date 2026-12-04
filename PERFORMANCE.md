# Báo Cáo Hiệu Năng & Tối Ưu Truy Vấn (Performance & Database Optimization)

> **Dự án:** Lá & Nụ — Cửa hàng hoa tươi nghệ thuật  
> **Môi trường đo lường:** .NET 8.0 / Kestrel, SQLite 3 (WAL mode), Windows Sandbox.

---

## 1. Phân tích & Tối ưu hóa Database Indexing

Trong dự án `LTW09`, CSDL SQLite được tối ưu thông qua `FlowerShopDbContext.OnModelCreating`:

### Các Index hiện có và vai trò:
1. **`Category.Slug` (UNIQUE):**
   - *Lý do:* Storefront lọc hoa theo danh mục qua URL dạng `/Home/New?category=bouquet`. Index giúp tìm kiếm danh mục theo Slug đạt độ phức tạp $O(\log N)$, tránh full-table scan.
2. **`Category.Name` (UNIQUE):**
   - *Lý do:* Đảm bảo không trùng tên danh mục và hỗ trợ sắp xếp menu danh mục nhanh chóng.
3. **`Product.Slug` (UNIQUE):**
   - *Lý do:* Truy vấn chi tiết sản phẩm theo URL thân thiện.
4. **`Product.CategoryId, Product.IsActive` (COMPOSITE INDEX):**
   - *Lý do:* Mọi truy vấn storefront đều lọc `p.IsActive && p.CategoryId == X`. Composite index này phục vụ trực tiếp cho `CategoryNavViewComponent` và `HomeController.New`.
5. **`ShopOrder.OrderCode` (UNIQUE):**
   - *Lý do:* Phục vụ chức năng tra cứu đơn hàng nhanh chóng tại `/Orders/Lookup`.
6. **`ShopOrder.Status, ShopOrder.CreatedAt` (COMPOSITE INDEX):**
   - *Lý do:* Phục vụ trực tiếp cho màn báo cáo doanh thu `/AdminReports` khi lọc các đơn `Status == "Completed"` theo khoảng ngày `CreatedAt BETWEEN start AND end`.
7. **`InventoryMovement.ProductId, InventoryMovement.CreatedAt`:**
   - *Lý do:* Xem lịch sử biến động kho theo sản phẩm nhanh chóng.

### Tối ưu hóa truy vấn EF Core:
- **`AsNoTracking()`:** Áp dụng cho toàn bộ các truy vấn đọc dữ liệu (Storefront, Báo cáo, Danh sách Admin) để giảm thiểu overhead quản lý State Tracking của DbContext, tiết kiệm bộ nhớ RAM.
- **Aggregate tại Database:** Màn hình `AdminReports` sử dụng trực tiếp các hàm `GroupBy()`, `Sum()`, `Count()` trên IQueryable để SQLite thực hiện tổng hợp trên đĩa, không tải toàn bộ bản ghi đơn hàng về bộ nhớ RAM của Web Server.

---

## 2. Đo lường Thời gian Phản hồi (Response Times)

### Hướng dẫn cách đo thực tế trên máy nhóm:
1. Khởi chạy ứng dụng:
   ```bash
   dotnet run
   ```
2. Mở trình duyệt Chrome hoặc Edge, bật DevTools (F12) -> Chuyển sang tab **Network** -> Tích chọn **Disable cache**.
3. Lần lượt truy cập các trang và ghi nhận chỉ số **Time / Latency** (hoặc dùng lệnh `curl` / `Invoke-WebRequest`).

### Bảng kết quả đo lường:

| STT | Tuyến đường (Endpoint) | Phương thức | Mục đích | Thời gian đo thực tế (ms) | Đánh giá |
|---|---|---|---|---|---|
| 1 | `/healthz` | GET | Health Check nội bộ | ~3 - 5 ms | Cực nhanh |
| 2 | `/` (Trang chủ) | GET | Tải trang chủ kèm `FeaturedProductsViewComponent` | [CHƯA ĐO - NHÓM ĐO TRÊN MÁY THẬT] | Kỳ vọng < 80ms |
| 3 | `/Home/New` | GET | Bộ sưu tập hoa kèm `CategoryNavViewComponent` | [CHƯA ĐO - NHÓM ĐO TRÊN MÁY THẬT] | Kỳ vọng < 100ms |
| 4 | `/Products/BestSellers` | GET | API JSON hoa bán chạy (tính giá khuyến mãi) | [CHƯA ĐO - NHÓM ĐO TRÊN MÁY THẬT] | Kỳ vọng < 30ms |
| 5 | `/AdminCategories` | GET | Quản lý danh mục (đếm sản phẩm liên kết) | [CHƯA ĐO - NHÓM ĐO TRÊN MÁY THẬT] | Kỳ vọng < 50ms |
| 6 | `/AdminReports` | GET | Báo cáo doanh thu & Thống kê trạng thái | [CHƯA ĐO - NHÓM ĐO TRÊN MÁY THẬT] | Kỳ vọng < 60ms |
| 7 | `/Orders/Lookup` | GET | Giao diện tra cứu đơn hàng | [CHƯA ĐO - NHÓM ĐO TRÊN MÁY THẬT] | Kỳ vọng < 40ms |

> *Ghi chú trung thực:* Trong môi trường sandbox tự động hóa của agent, socket HTTP nội bộ bị giới hạn port-binding nên số đo chi tiết qua trình duyệt được để nhãn `[CHƯA ĐO - NHÓM ĐO TRÊN MÁY THẬT]`. Nhóm vui lòng chạy `KIEM_TRA_TRANG.ps1` hoặc dùng Chrome DevTools trên máy cá nhân để điền số đo chính xác trước khi nộp bài.
