# Odoo 19 Community đáp ứng được gì cho STD-MF-02?

**Khảo sát ngày 27/12/2026 · Thái, NIC-12**. Phần đã kiểm tra dựa trên màn hình Apps, cấu hình Compose và truy vấn chỉ đọc thông tin kỹ thuật của cơ sở dữ liệu nhóm. Chưa có kết quả thực thi của add-on Studio sinh viên.

## Kết quả khảo sát

| Hạng mục | Quan sát trên máy nhóm | Hướng xử lý |
|---|---|---|
| Nền tảng | Docker Compose chạy `odoo:19.0` và `postgres:15`. Odoo trả phiên bản `19.0-20261215`, PostgreSQL báo healthy. | Dùng làm môi trường phát triển. Ghi lại phiên bản khi chạy ca kiểm tra. |
| Module | `base`, `web` đã cài. Studio hiển thị Upgrade, `web_studio` ở trạng thái `uninstallable`. Không thấy `erp_studio_student` trong danh sách module của cơ sở dữ liệu. | Xây add-on riêng dựa trên `base` và `web`. Không phụ thuộc khả năng của Studio thương mại. |
| Biểu mẫu | `base.view_partner_form` tồn tại, là form của `res.partner`. Mô tả gốc có `name`, `phone`, `email` và `is_company`. | Dùng làm ứng viên minh họa. Kiểm tra lại view sau khi kết hợp các phần kế thừa dưới tài khoản thường. |
| Kiểu dữ liệu | Ba trường đầu là `char`, `is_company` là `boolean`. Cờ bắt buộc ở cấp model của cả bốn là false. | Không tự cho rằng Tên luôn bắt buộc. Kiểm tra điều kiện ở view và dùng mẫu riêng cho trường bắt buộc ẩn. |
| Lưu nháp | Kho nhóm có hai add-on thực hành. Chưa có mã xử lý bố cục Studio. | Đề xuất lưu cấu hình riêng, đọc mô tả biểu mẫu qua ORM. Chưa có cơ sở kết luận bản xem trước an toàn. |
| Thư mục mã nguồn | [compose.yaml](../../compose.yaml) gắn `./addons`. Hướng dẫn môn học dùng `custom_addons/`. | Trước khi code, chốt cách gắn `custom_addons/` và kiểm tra `addons_path`. Giữ nguyên đường dẫn của hai bài thực hành. |

## Các quyết định trước khi viết mã (G0)

| Mã | Quyết định hoặc đề xuất | Người xác nhận hoặc chuẩn bị | Căn cứ hoặc bằng chứng cần có |
|---|---|---|---|
| G0-1 | Đã chốt phạm vi Studio gồm 5 luồng nghiệp vụ chính và 2 luồng AI. Sprint 3 tập trung vào STD-MF-02. | Thái đã xác nhận với giảng viên | [Ghi nhận ngày 28/12/2026](../meetings/README.md) và mục 6, 13 của đề bài Studio. |
| G0-2 | Dùng Liên hệ, chỉ cho phép một biểu mẫu và bốn trường minh họa. | Tuấn và Trung | Xác minh XML ID, các trường thực tế, view sau kế thừa và quyền theo công ty. |
| G0-3 | R1 thấy Email, R2 bị loại Email. Dùng dữ liệu giả cho cả hai. | Thịnh và Thái | Ma trận quyền, cách xác định vai trò hợp lệ và trường hợp người gọi có ít quyền hơn R1. |
| G0-4 | Chỉ cho chọn widget mặc định, phone hoặc email đúng loại. Điều kiện đầu tiên là phép so sánh bằng trên giá trị Boolean. | Thanh và Tuấn | Hình UI-02, mẫu hợp lệ và mẫu bị từ chối. |
| G0-5 | Một điều kiện cho mỗi trường, nhóm phẳng, chỉ lưu nháp, kiểm tra thay đổi đồng thời và yêu cầu gửi lại. | Trung và Thịnh | Đối chiếu ERD với hai Sequence. Chốt thời gian lưu lịch sử khóa yêu cầu. |
| G0-6 | Thêm đường dẫn add-on đúng quy định môn học, giữ dữ liệu cũ. | Thái | Kiểm tra cấu hình trên môi trường thử và cách quay lại cấu hình trước. |

Các mục **G0-2 đến G0-6 đang chờ xác nhận**. Khi quyết định thay đổi, cập nhật [biên bản](../meetings/README.md) rồi sửa các dòng bị ảnh hưởng trong [bảng truy vết](Traceability.md).

## Cách đối chiếu lại

Kiểm tra phiên bản theo [runbook](../SWD/Runbook.md). Trong Apps, quan sát hành động trên thẻ Studio mà không bấm nâng cấp. Với quyền quản trị trên cơ sở dữ liệu thử, mở danh sách kỹ thuật Views và Fields ở chế độ nhà phát triển, kiểm tra External ID, mô hình, loại trường và điều kiện thực tế. Kiểm tra lại bằng tài khoản thường. Lưu bằng chứng đã loại dữ liệu riêng theo [quy ước ảnh](images/README.md).
