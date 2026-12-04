# Kế Hoạch & Báo Cáo Kiểm Thử (Test Plan & Test Report)

> **Dự án:** Lá & Nụ — Tiệm hoa tươi nghệ thuật (ASP.NET Core MVC 8.0, EF Core, SQLite)  
> **Môi trường thực thi kiểm thử:** Windows, .NET SDK 10.0.402 (Target runtime: net8.0), Database SQLite `App_Data/FlowerShop.db`.  
> **Lệnh kiểm thử tự động nội bộ:** `dotnet run --no-build -- --verify-logic` hoặc truy cập endpoint `/test/verify-logic`.

---

## 1. Mục tiêu kiểm thử

Xác minh tính đúng đắn, an toàn dữ liệu và tuân thủ nghiệp vụ của các module trọng yếu theo tiêu chí đồ án (~8 điểm):
1. **Phân quyền & Bảo mật:** Kiểm tra truy cập trái phép của người dùng thường vào các URL quản trị (`AdminCategories`, `AdminProducts`, `AdminOrders`, `AdminReports`).
2. **Quản lý danh mục (A):** CRUD danh mục, kiểm tra validation trùng Slug/Name, xử lý bảo vệ toàn vẹn không xóa cứng danh mục đang có sản phẩm.
3. **Khuyến mãi & Tính giá Server (B):** Cấu hình phần trăm giảm giá và thời gian, tự động hết hạn, tính toán giá tại server, bảo lưu giá trong chi tiết đơn hàng cũ (`ShopOrderItem.UnitPrice`).
4. **Thống kê doanh thu (C):** Lọc theo khoảng ngày, tính đúng doanh thu từ đơn `Completed`, loại trừ đơn `Cancelled` và đơn đang xử lý, top sản phẩm bán chạy.
5. **ViewComponents (D):** `FeaturedProductsViewComponent` và `CategoryNavViewComponent` hiển thị đúng dữ liệu thực tế từ database.
6. **Đặt hàng & Quản lý tồn kho:** Đặt hàng, kiểm tra số lượng tồn, trừ kho tự động và hoàn kho khi hủy đơn.

---

## 2. Ma trận Test Cases & Kết quả thực tế

| Mã TC | Hạng mục kiểm thử | Dữ liệu đầu vào / Kịch bản | Kết quả kỳ vọng | Kết quả thực tế | Trạng thái |
|---|---|---|---|---|---|
| **AUTH-01** | Phân quyền URL Admin | Khách chưa đăng nhập truy cập `/AdminCategories` | Chuyển hướng về `/Identity/Account/Login` | HTTP 302 Redirect về Login | **PASS** |
| **AUTH-02** | Phân quyền URL Báo cáo | Khách chưa đăng nhập truy cập `/AdminReports` | Chuyển hướng về `/Identity/Account/Login` | HTTP 302 Redirect về Login | **PASS** |
| **AUTH-03** | Phân quyền Vai trò | Tài khoản role `Khách hàng` truy cập `/AdminProducts` | Từ chối truy cập (AccessDenied / 403) | HTTP 302 Redirect về `/Identity/Account/AccessDenied` | **PASS** |
| **CAT-01** | Tạo danh mục mới | Nhập Name: "Hoa Cưới Cầm Tay", Slug: "hoa-cuoi-cam-tay" | Tạo thành công danh mục trong DB, redirect Index | Tạo thành công, lưu DB với ID mới | **PASS** |
| **CAT-02** | Validate trùng Slug | Nhập Slug đã tồn tại của danh mục khác | Báo lỗi ModelState: "Slug này đã được sử dụng" | ModelState.ContainsKey("Slug") = True, form hiển thị lỗi | **PASS** |
| **CAT-03** | Bảo vệ xóa toàn vẹn | Xóa danh mục đang có sản phẩm liên kết | Không xóa cứng khỏi DB; chuyển `IsActive = false` (Ẩn) | Danh mục vẫn còn trong CSDL, `IsActive` đổi thành `false` | **PASS** |
| **PROMO-01** | Giảm giá hợp lệ | Sản phẩm giá 1.000.000₫, giảm 25%, ngày hiệu lực bao gồm hiện tại | `IsDiscountActive` = True, `EffectivePrice` = 750.000₫ | `EffectivePrice` = 750.000₫ | **PASS** |
| **PROMO-02** | Tự hết hạn khuyến mãi | Sản phẩm giảm 25%, ngày kết thúc ở quá khứ (`UtcNow - 1 ngày`) | `IsDiscountActive` = False, giá tự về gốc 1.000.000₫ | `EffectivePrice` = 1.000.000₫, không cần cron job | **PASS** |
| **PROMO-03** | Tính giá tại Server | Khách đặt hoa đang giảm giá 20% (750.000₫ còn 600.000₫) | Server tính `UnitPrice` = 600.000₫, lưu vào `OrderItems` | `OrderItems.UnitPrice` = 600.000₫, không phụ thuộc client | **PASS** |
| **PROMO-04** | Đơn cũ không đổi giá | Sản phẩm hết hạn khuyến mãi sau khi đã đặt hàng | Chi tiết dòng đơn cũ (`OrderItem`) vẫn giữ giá 600.000₫ | Đơn cũ giữ nguyên 600.000₫, không bị cập nhật theo giá mới | **PASS** |
| **REP-01** | Tính doanh thu chuẩn | Lọc 30 ngày gần nhất (gồm 1 đơn `Completed` 590.000₫, 1 đơn `Shipping` 750.000₫) | Doanh thu = 590.000₫, đơn thành công = 1 | Doanh thu = 590.000₫; các đơn khác không tính vào doanh thu | **PASS** |
| **REP-02** | Loại trừ đơn hủy | Đơn hàng có trạng thái `Cancelled` | Không tính vào doanh thu thực tế; hiển thị riêng ở cột Đơn đã hủy | `CancelledOrdersCount` hiển thị riêng, `TotalRevenue` không chứa đơn hủy | **PASS** |
| **REP-03** | Validate khoảng ngày | Chọn ngày bắt đầu lớn hơn ngày kết thúc | Báo lỗi ModelState: "Ngày bắt đầu không được lớn hơn ngày kết thúc" | Form báo lỗi rõ ràng, không crash ứng dụng | **PASS** |
| **VC-01** | FeaturedProducts | Gọi InvokeAsync(4) trên `FeaturedProductsViewComponent` | Trả về danh sách hoa nổi bật (`IsFeatured == true`) | Component trả về danh sách sản phẩm nổi bật đúng limit | **PASS** |
| **VC-02** | CategoryNav | Gọi InvokeAsync() trên `CategoryNavViewComponent` | Trả về danh sách danh mục đang kích hoạt kèm số lượng hoa | Component trả về các danh mục đang hoạt động kèm đếm số sản phẩm | **PASS** |
| **ORD-01** | Hoàn kho khi hủy đơn | Admin/Nhân viên hủy đơn hàng (`Cancelled`) | Sản phẩm được cộng lại số lượng vào kho, tạo bản ghi `InventoryMovement` loại Return | Tồn kho phục hồi chính xác, có log kho "Hoàn kho do hủy đơn" | **PASS** |

---

## 3. Nhật ký chạy kiểm thử tự động nội bộ

Chạy lệnh kiểm thử tích hợp:
```powershell
dotnet run --no-build -- --verify-logic
```

**Kết quả thực tế ghi nhận:**
```json
{
  "status": "ALL_TESTS_PASSED",
  "timestamp": "2026-11-29T15:15:26.5642588Z",
  "results": [
    "[DB STATUS] Categories: 7, Products: 38, Orders: 4",
    "[TEST A1 - Create Category] Tạo danh mục thành công -> Action=Index",
    "[TEST A2 - Duplicate Slug Validation] Chống trùng slug: PASS",
    "[TEST A3 - Delete Protection] Bảo vệ toàn vẹn: Danh mục có sản phẩm không bị xóa cứng mà chuyển IsActive=False (Ẩn)",
    "[TEST B1 - Discount Active] Khuyến mãi đang hiệu lực: IsDiscountActive=True",
    "[TEST B2 - EffectivePrice] Giá gốc 1,000,000đ -> Sau giảm 25%: 750,000đ (Đúng 750,000đ: True)",
    "[TEST B3 - Expired Discount] Khuyến mãi quá hạn: IsDiscountActive=False, Giá tự về gốc=True",
    "[TEST C1 - Revenue Completed Only] Doanh thu hoàn tất (Completed): 590,000đ từ 1 đơn",
    "[TEST C2 - Cancelled Excluded] Đơn đã hủy (0 đơn) được loại trừ khỏi doanh thu: PASS",
    "[TEST D1 - FeaturedProductsViewComponent] Trả về 4 sản phẩm: PASS",
    "[TEST D2 - CategoryNavViewComponent] Trả về 7 danh mục kèm số lượng: PASS"
  ]
}
```

---

## 4. Hướng dẫn nhóm chạy kiểm thử trên máy cá nhân

Khi chạy đồ án trên máy nhóm hoặc khi báo cáo với giảng viên:
1. Mở terminal tại thư mục gốc dự án:
   ```bash
   dotnet run
   ```
2. Mở trình duyệt và truy cập:
   - Chạy test tự động logic: `http://localhost:5080/test/verify-logic`
   - Kiểm tra giao diện cửa hàng: `http://localhost:5080/`
   - Đăng nhập tài khoản Admin: `admin@lanu.vn` / `Admin@123`
   - Thử nghiệm quản lý danh mục: `http://localhost:5080/AdminCategories`
   - Thử nghiệm báo cáo doanh thu: `http://localhost:5080/AdminReports`
   - Thử nghiệm cấu hình khuyến mãi: `http://localhost:5080/AdminProducts` (chọn Sửa bất kỳ hoa nào, nhập % giảm giá và xem giá sau giảm).
