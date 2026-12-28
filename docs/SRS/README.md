# Đặc tả yêu cầu phần mềm · SRS

Đọc [ca sử dụng](STD-MF-02.md) để biết người thiết kế cần đạt kết quả gì. Đọc [Fit–Gap](Fit-Gap.md) để nhận biết phần đã đối chiếu với Odoo. Dùng [bảng truy vết](Traceability.md) khi kiểm tra các hình với thiết kế và ca kiểm thử.

| Hình | Câu hỏi cần trả lời | Bản chỉnh sửa |
|---|---|---|
| [CTX-02 · Ngữ cảnh](diagrams/CTX-02.svg) | Ai tương tác với chức năng và Odoo cung cấp dữ liệu nào? | [draw.io](diagrams/CTX-02.drawio) |
| [UC-02 · Ca sử dụng](diagrams/UC-02.svg) | Người thiết kế được làm gì trong phạm vi STD-MF-02? | [draw.io](diagrams/UC-02.drawio) |
| [ACT-02 · Hoạt động](diagrams/ACT-02.svg) | Khi nào hệ thống từ chối, cảnh báo hoặc cho quay lại sửa? | [draw.io](diagrams/ACT-02.drawio) |
| [FLOW-02 · Luồng màn hình](diagrams/FLOW-02.svg) | Người dùng bấm gì để đi từ màn hình này đến màn hình tiếp theo? | [draw.io](diagrams/FLOW-02.drawio) |

Mã tệp `UC-02.drawio` chỉ sơ đồ ca sử dụng của **luồng số 02**. Bên trong sơ đồ, UC-01 đến UC-05 là năm thao tác do nhóm đặt mã nội bộ. Các mã chính thức của đề bài có tiền tố STD-.

## Đọc giao diện theo một ví dụ

![Bốn màn hình chọn biểu mẫu, chỉnh sửa, xem trước và lưu nháp](diagrams/FLOW-02.svg)

| Màn hình | Thao tác và phản hồi dự kiến | Nếu cần sửa |
|---|---|---|
| UI-01 | Chọn Liên hệ và phiên bản nền được phép. Máy chủ cung cấp danh sách trường hợp lệ. | Không có quyền thì dừng và thông báo, không trả cấu trúc ngoài phạm vi. |
| UI-02 | Đưa Tên lên đầu, chọn nhóm và widget, đặt thứ tự nhập, chỉ hiện Điện thoại khi là doanh nghiệp. | Chỉ rõ vị trí điều kiện sai và giữ phần hợp lệ đã nhập. |
| UI-03 | Xem cùng mẫu với R1 rồi R2. Xóa kết quả trước khi đổi vai trò. Chỉ hiển thị phản hồi mới nhất đúng với lựa chọn hiện hành. | Nút Sửa bố cục quay về UI-02. Mất quyền thì bỏ kết quả cũ. |
| UI-04 | Nhập mô tả tác động và lưu bản nháp. Hiện mã nháp, phiên bản và cảnh báo còn tồn tại. | Nếu bản nền đổi, giữ phần đang sửa riêng để đối chiếu và tải lại. |

## Cách lưu minh chứng

Lưu ảnh thật đã che thông tin riêng vào [images](images/README.md). Bản phác thảo chỉ minh họa hành vi mong muốn. Ghi rõ nguồn và việc cần xác nhận nếu ảnh khác với thiết kế.
