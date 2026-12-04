# Bảng Phân Công Công Việc Nhóm (Task Allocation)

> **Dự án:** Lá & Nụ — Website Cửa hàng hoa tươi nghệ thuật (ASP.NET Core MVC)  
> **Quy mô nhóm:** 3 thành viên  
> **Lưu ý:** Bảng dưới đây là mẫu phân công phân chia công việc theo tiêu chí đồ án (~8 điểm). Các trường có nhãn `[NHÓM ĐIỀN]` do nhóm sinh viên tự thống nhất và điền thông tin thực tế của nhóm mình trước khi nộp bài cho Giảng viên.

---

## 1. Danh sách Thành viên & Trách nhiệm chính

| STT | Họ và Tên | Mã số Sinh viên | Vai trò đảm nhiệm | Email liên hệ |
|---|---|---|---|---|
| 1 | [NHÓM ĐIỀN TÊN THÀNH VIÊN 1] | [NHÓM ĐIỀN MSSV 1] | Nhóm trưởng / Backend & Kiến trúc CSDL | [NHÓM ĐIỀN EMAIL 1] |
| 2 | [NHÓM ĐIỀN TÊN THÀNH VIÊN 2] | [NHÓM ĐIỀN MSSV 2] | Thành viên / Quản trị Admin & Nghiệp vụ | [NHÓM ĐIỀN EMAIL 2] |
| 3 | [NHÓM ĐIỀN TÊN THÀNH VIÊN 3] | [NHÓM ĐIỀN MSSV 3] | Thành viên / Storefront, ViewComponent & Kiểm thử | [NHÓM ĐIỀN EMAIL 3] |

---

## 2. Chi tiết Phân công Đầu việc theo Module

| Mã việc | Phân hệ / Module | Nội dung đầu việc chi tiết | Người phụ trách | Hạn hoàn thành | Trạng thái |
|---|---|---|---|---|---|
| **M1-1** | Kiến trúc & CSDL | Thiết kế DbContext, cấu hình ValueConverter tiền tệ và viết `SqliteSchemaUpgrade` tự động nâng cấp schema an toàn | [NHÓM ĐIỀN] | [NHÓM ĐIỀN] | Đã hoàn thành |
| **M1-2** | Phân quyền & Identity | Tích hợp ASP.NET Core Identity, seed 3 vai trò (Admin, Nhân viên, Khách hàng) và 5 tài khoản mẫu | [NHÓM ĐIỀN] | [NHÓM ĐIỀN] | Đã hoàn thành |
| **M2-1** | Quản lý danh mục | Xây dựng CRUD Quản trị danh mục (`AdminCategoriesController`), validate tên/slug trùng, xử lý bảo vệ không xóa cứng danh mục đang có sản phẩm | [NHÓM ĐIỀN] | [NHÓM ĐIỀN] | Đã hoàn thành |
| **M2-2** | Khuyến mãi & Giảm giá | Bổ sung phần trăm giảm giá và thời gian hiệu lực vào model `Product`, kiểm tra tự động hết hạn, tính toán giá tại server (`EffectivePrice`) | [NHÓM ĐIỀN] | [NHÓM ĐIỀN] | Đã hoàn thành |
| **M2-3** | Thống kê doanh thu | Phát triển màn hình báo cáo doanh thu `/AdminReports`, lọc theo khoảng ngày, tính đúng đơn `Completed`, loại trừ đơn `Cancelled` | [NHÓM ĐIỀN] | [NHÓM ĐIỀN] | Đã hoàn thành |
| **M3-1** | ViewComponents | Hiện thực `FeaturedProductsViewComponent` và `CategoryNavViewComponent`, tích hợp vào Trang chủ và trang Bộ sưu tập mới | [NHÓM ĐIỀN] | [NHÓM ĐIỀN] | Đã hoàn thành |
| **M3-2** | Đặt hàng & Tồn kho | Luồng Checkout đặt hoa, trừ tồn kho tự động, xử lý hoàn kho khi hủy đơn | [NHÓM ĐIỀN] | [NHÓM ĐIỀN] | Đã hoàn thành |
| **M4-1** | Kiểm thử & Logging | Xây dựng kịch bản kiểm thử `TESTPLAN.md`, kiểm tra tự động logic nghiệp vụ, bổ sung `ILogger` cho các thao tác quản trị quan trọng | [NHÓM ĐIỀN] | [NHÓM ĐIỀN] | Đã hoàn thành |
| **M4-2** | Hiệu năng & Đo lường | Phân tích database indexes, viết tài liệu `PERFORMANCE.md` và hướng dẫn đo thời gian phản hồi bằng Chrome DevTools | [NHÓM ĐIỀN] | [NHÓM ĐIỀN] | Cần nhóm đo máy thật |
| **M4-3** | Biên bản họp & Đánh giá | Hoàn thiện biên bản họp nhóm `MEETING_NOTES.md` và phiếu đánh giá chéo `PEER_REVIEW.md` | Cả nhóm | [NHÓM ĐIỀN] | Mẫu sẵn sàng |
