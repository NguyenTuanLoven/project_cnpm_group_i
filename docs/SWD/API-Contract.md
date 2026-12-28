# Hợp đồng xử lý dự kiến giữa giao diện và máy chủ

Ba tên dưới đây mô tả trách nhiệm dự kiến của add-on. Chưa có API để gọi. Nhóm cần chốt cách gọi qua Odoo ORM/RPC, kiểu định danh và quyền trước khi triển khai. Các mã lỗi là quy ước đề xuất.

| Thao tác | Đầu vào tối thiểu | Trả về khi thành công | Giới hạn ghi |
|---|---|---|---|
| `get_form_schema` · UI-01 | Tham chiếu đến view được dùng | Mô hình, phiên bản nền, trường và widget được phép | Chỉ đọc |
| `PreviewService.preview` · UI-03 | View, phiên bản nền, cấu hình đang sửa, mã vai trò và mã mẫu | Bố cục và dữ liệu đã lọc, cảnh báo hợp lệ | Chỉ đọc, không yêu cầu lưu nháp trước |
| `LayoutDraft.save_draft` · UI-04 | Mã nháp nếu đã có, phiên bản, phiên bản nền, cấu hình, tác động, khóa yêu cầu | Mã nháp, phiên bản sau ghi và cảnh báo | Chỉ ghi dữ liệu nháp trong một giao dịch |

Máy chủ xác định người gọi và công ty từ phiên đăng nhập. Mỗi lần gọi đều kiểm tra quyền. Không cho trình duyệt tự khai quyền, nhập mã để thực thi hoặc tự gửi bản ghi thật thay cho mã mẫu. `validate` là thao tác kiểm tra dùng chung ở máy chủ.

## Ví dụ xem trước

Ánh xạ tên kỹ thuật sang trường đã kiểm tra ở máy chủ. Mẫu M1 là doanh nghiệp. Lược đồ dưới đây đã rút gọn để minh họa, ký hiệu V1 chỉ phiên bản ví dụ.

```json
{
  "view": "base.view_partner_form",
  "base_revision": "V1",
  "role": "R2",
  "sample": "M1",
  "items": [
    {"field":"name", "group":"Liên hệ", "position":1, "tab_order":1, "widget":"char"},
    {"field":"phone", "group":"Liên hệ", "position":2, "tab_order":2, "widget":"phone",
     "visible_if":{"source":"is_company", "operator":"eq", "value":true}},
    {"field":"email", "group":"Liên hệ", "position":3, "tab_order":3, "widget":"email"}
  ]
}
```

Kết quả minh họa cho R2 khi người gọi có đủ quyền thiết kế và xem trước. Tên trường bị hạn chế, nhãn, giá trị và nội dung có thể suy ra giá trị đều bị loại từ phía máy chủ.

```json
{
  "role": "R2",
  "items": [
    {"field":"name", "value":"Công ty Mẫu"},
    {"field":"phone", "value":"000 000 0000"}
  ],
  "warnings": []
}
```

Nếu điều kiện phụ thuộc vào trường không có quyền đọc, không dùng giá trị đó để suy ra thông tin ẩn. Đề xuất bỏ phần tử phụ thuộc khỏi bản xem trước, sau đó kiểm tra tình huống này trong TC-18. Khi thay vai trò, giao diện gỡ kết quả cũ và bỏ qua phản hồi đến muộn.

## Lưu nháp và lỗi

1. Khi tạo mới, gửi cấu hình gốc trong vùng chỉnh sửa, mô tả tác động và khóa yêu cầu mới. Tránh dùng kết quả đã lọc của R2 để ghi đè cấu hình gốc. Khi cập nhật, gửi thêm mã nháp và số phiên bản đã đọc.
2. Kiểm tra quyền. Tìm yêu cầu cũ theo chủ sở hữu, công ty và khóa. Nếu nội dung giống nhau, trả kết quả đã lưu. Nếu nội dung khác, trả `KEY_CONFLICT`. Thống nhất cách lưu lịch sử khóa theo [thiết kế dữ liệu](Data-Dictionary.md).
3. Đối chiếu kiểu, trường, widget và điều kiện. Trả `INVALID_LAYOUT` nếu cấu hình sai. Trường bắt buộc bị ẩn và thiếu giá trị sinh cảnh báo `BLOCK_APPROVAL` theo đề xuất cho phép lưu nháp để sửa.
4. Trong cùng giao dịch, đối chiếu lại phiên bản và ghi mọi thay đổi hoặc hủy toàn bộ. Trả `VERSION_CONFLICT` khi dữ liệu đã đổi. Từ chối ngoài quyền bằng `ACCESS_DENIED` mà không trả chi tiết bản ghi. Không tự công bố khi lưu thành công.

Đối chiếu với [Sequence xem trước](diagrams/SEQ-Preview.svg) và [Sequence lưu nháp](diagrams/SEQ-Save.svg).
