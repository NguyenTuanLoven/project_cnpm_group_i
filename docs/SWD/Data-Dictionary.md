# Từ điển dữ liệu cho bố cục nháp

**Trung · NIC-10**. Sơ đồ mô tả dữ liệu logic đề xuất. Tên bảng vật lý sẽ do Odoo ORM quản lý. PK là khóa chính, FK là khóa tham chiếu, UQ là ràng buộc duy nhất.

![Dữ liệu nháp và các tham chiếu tới Odoo](diagrams/ERD-02.svg)

## Dữ liệu dùng lại

- `ir.ui.view` xác định biểu mẫu. Chỉ chấp nhận view loại form đã được cho phép. `ir.model` định danh mô hình. `ir.model.fields` mô tả trường gồm mô hình, tên kỹ thuật và kiểu.
- Cả trường hiển thị và trường nguồn trong điều kiện phải có `model_id.model` trùng với `view_id.model`. Kiểm tra thêm trường còn khả dụng trên biểu mẫu và quyền đọc thực tế.
- `res.users` và `res.company` xác định chủ sở hữu và phạm vi công ty. Lấy từ phiên làm việc hợp lệ ở máy chủ. Không tin giá trị do trình duyệt tự cung cấp.

## Mô hình đề xuất

| Lớp | Trường | Kiểu và quy tắc |
|---|---|---|
| LayoutDraft | `id`, `owner_id`, `company_id`, `view_id` | PK số nguyên, ba FK bắt buộc tới người dùng, công ty và biểu mẫu. |
| LayoutDraft | `base_revision` | Chuỗi nhận diện cấu trúc nền đã đọc. Thay đổi cấu trúc làm mất hiệu lực bản đang sửa. |
| LayoutDraft | `version` | Số nguyên dương tăng sau mỗi lần ghi thành công. Dùng để phát hiện hai phiên cùng sửa. |
| LayoutDraft | `impact` | Văn bản mô tả tác động, loại khoảng trắng thừa và yêu cầu có nội dung trước khi lưu. |
| LayoutDraft | `request_key` | Chuỗi nhận diện yêu cầu lưu. Bộ `owner_id + company_id + request_key` duy nhất cho các bản ghi hiện có. |
| LayoutItem | `id`, `draft_id`, `field_id` | PK và hai FK bắt buộc. Một bản nháp có 0 hoặc nhiều mục. Một mục thuộc đúng một bản nháp và tham chiếu một trường. |
| LayoutItem | `group_name`, `position`, `tab_order` | Tên nhóm phẳng, vị trí trong nhóm và thứ tự nhập toàn biểu mẫu. Hai số nguyên dương, không lặp trong phạm vi tương ứng. |
| LayoutItem | `widget` | Chọn cách hiển thị phù hợp với trường từ danh sách máy chủ cho phép. |
| VisibilityRule | `id`, `item_id`, `source_field_id` | PK, FK duy nhất tới phần tử đích và FK tới trường nguồn. Mỗi phần tử có tối đa một quy tắc trong bản đầu. |
| VisibilityRule | `operator`, `typed_value` | Mã toán tử và giá trị JSON được kiểm tra theo kiểu trường. Ví dụ `eq` với `true` kiểu Boolean, không nhận chuỗi mã lệnh. |

## Những dữ liệu không ghi vào bản nháp

Mẫu M1/M2 và vai trò R1/R2 chỉ phục vụ từng lần xem thử. Không lưu bản sao liên hệ, dữ liệu Email, mật khẩu hoặc toàn bộ phản hồi xem trước. `PreviewService` là lớp xử lý, không phải bảng lưu trữ.

## Hai vấn đề phải giải quyết trước khi viết chức năng lưu

1. **Phiên bản.** `base_revision` theo dõi biểu mẫu nền. `version` theo dõi bản nháp. Hai phiên cùng đọc v3 chỉ được phép có một lần ghi v4. Phải kiểm tra và ghi nguyên tử, tránh kiểm tra ở giao diện rồi ghi đè.
2. **Gửi lại yêu cầu cũ.** Một khóa trên bản nháp chỉ nhớ lần lưu gần nhất nếu bản nháp được cập nhật tại chỗ. Để xử lý cả lần gửi lại sau những lần lưu khác, cần chốt cơ chế giữ lịch sử, ví dụ sổ yêu cầu có khóa duy nhất theo người dùng và công ty, nội dung đã chuẩn hóa cùng kết quả phiên bản. Cập nhật ERD trước khi hiện thực. Không dùng khóa cũ cho nội dung mới.

Xem [hợp đồng lưu nháp](API-Contract.md) và TC-15 đến TC-17 trong [bảng kiểm thử](../testing/README.md).
