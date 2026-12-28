# Thiết kế phần mềm · SWD

**Mục tiêu của thiết kế** là tách thao tác xem thử khỏi thao tác ghi. UI-03 dựng kết quả tạm thời theo vai trò. UI-04 chỉ ghi bản nháp riêng. Cả hai đều phải kiểm tra quyền ở máy chủ.

## Kiến trúc đề xuất

![Gói giao diện, dịch vụ, dữ liệu, phân quyền và Odoo](diagrams/PKG-02.svg)

| Thành phần | Trách nhiệm | Điều cần kiểm tra khi bắt đầu code |
|---|---|---|
| Giao diện Odoo Web | Hiển thị bốn bước và gửi lựa chọn. Xóa kết quả cũ khi đổi vai trò. | Không giữ dữ liệu bị cấm trong trình duyệt hoặc dùng phản hồi cũ sau khi đổi vai trò. |
| Dịch vụ phía máy chủ | Nhận cấu hình có cấu trúc, kiểm tra kiểu, widget và quyền. Dựng kết quả đã lọc. | Hạn chế quyền theo cả người gọi và vai trò. Chỉ dùng dữ liệu thử được cấp phép. |
| Mô hình và ORM | Đọc cấu trúc Odoo, lưu nháp, kiểm tra thay đổi đồng thời và xử lý gửi lại. ORM là lớp Odoo dùng để thao tác với dữ liệu. | Chỉ ghi các đối tượng nháp trong cùng giao dịch, tuyệt đối không sửa view đang dùng. |
| Phân quyền | Kiểm tra quyền chức năng, quyền bản ghi, công ty và trường khi đọc hoặc ghi. | Thử bằng người dùng thường, kể cả gọi phương thức trực tiếp. |
| PostgreSQL | Lưu dữ liệu do ORM quản lý và áp ràng buộc toàn vẹn. | Giữ dữ liệu cũ khi có lỗi và không tạo hai bản nháp cho một yêu cầu. |

Trên máy hiện tại, trình duyệt kết nối cổng 8069 của dịch vụ `web`. Odoo kết nối `db` trong mạng Compose. [Runbook](Runbook.md) mô tả cách khởi động lại. Tên các gói bên trong add-on mô tả trách nhiệm dự kiến và có thể thay đổi khi nhóm chốt cấu trúc mã nguồn.

## Đọc các sơ đồ kỹ thuật

| Câu hỏi | Ảnh xem nhanh | Tệp chỉnh sửa |
|---|---|---|
| Gói nào phụ thuộc gói nào? | [Package](diagrams/PKG-02.svg) | [PKG-02.drawio](diagrams/PKG-02.drawio) |
| Những lớp nào lưu cấu hình, lớp nào xử lý xem trước? | [Class](diagrams/CLASS-02.svg) | [CLASS-02.drawio](diagrams/CLASS-02.drawio) |
| Mỗi đối tượng liên kết với bao nhiêu bản ghi khác? | [ERD](diagrams/ERD-02.svg) | [ERD-02.drawio](diagrams/ERD-02.drawio) |
| Ở đâu máy chủ loại Email của vai trò R2? | [Sequence xem trước](diagrams/SEQ-Preview.svg) | [SEQ-Preview.drawio](diagrams/SEQ-Preview.drawio) |
| Khi nào từ chối ghi hoặc trả lại kết quả cũ? | [Sequence lưu nháp](diagrams/SEQ-Save.svg) | [SEQ-Save.drawio](diagrams/SEQ-Save.drawio) |

## Thứ tự triển khai sau khi nhóm chốt thiết kế

1. Xác nhận [phạm vi tùy biến](CUSTOMIZATION.md) và tạo add-on tối thiểu trên môi trường thử. Kiểm tra nhóm quyền và khả năng đọc đúng một biểu mẫu đã chọn.
2. Làm chức năng xem trước chỉ đọc với hai mẫu, hai vai trò và một điều kiện. Dùng [hợp đồng](API-Contract.md) để kiểm tra phản hồi trước khi xây đủ giao diện.
3. Hoàn thiện [mô hình dữ liệu](Data-Dictionary.md) và lưu nháp sau khi thống nhất cách giữ lịch sử khóa yêu cầu. Thử đồng thời hai phiên và gây lỗi giữa giao dịch.
4. Nối giao diện, kiểm tra lại [từng yêu cầu](../SRS/Traceability.md) và đính kèm bằng chứng thật vào báo cáo.
