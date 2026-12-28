# Bảng truy vết từ yêu cầu đến kiểm thử

Mọi dòng thuộc **STD-FR-02 / STD-MF-02**. Mã UC, UI, TC và tên phương thức do nhóm đề xuất để các sơ đồ thống nhất. Dùng [đặc tả](STD-MF-02.md), [hợp đồng xử lý](../SWD/API-Contract.md) và [bảng kiểm thử](../testing/README.md) khi rà soát. Cột TC chỉ ca đã thiết kế, chưa thể hiện kết quả chạy.

| Nguồn | Ca sử dụng, màn hình | Dữ liệu và thao tác dự kiến | Sơ đồ liên quan | Ca kiểm tra |
|---|---|---|---|---|
| MF-02 bước 1, mục 3 | UC-01 · UI-01 | Đọc `ir.ui.view`, `ir.model.fields`, quyền và `base_revision` qua `get_form_schema` | CTX-02, UC-02, PKG-02 | TC-01, TC-02 |
| MF-02 bước 2 | UC-02 · UI-02 | `LayoutItem` giữ nhóm, vị trí, thứ tự nhập và widget | FLOW-02, CLASS-02, ERD-02 | TC-03, TC-04 |
| MF-02 bước 3, STD-RQ-CORE-02 | UC-03 · UI-02 | `VisibilityRule` và `validate` kiểm tra trường nguồn, toán tử, kiểu giá trị | ACT-02, CLASS-02, SEQ-Preview | TC-04, TC-05, TC-06, TC-07 |
| MF-02 bước 4, STD-AC-02 | UC-04 · UI-03 | `preview` áp quyền thật và vai trò mẫu, loại trường ngoài quyền trước khi phản hồi | ACT-02, FLOW-02, SEQ-Preview | TC-08, TC-09, TC-10, TC-11, TC-18 |
| MF-02 ngoại lệ bắt buộc | UC-04 và UC-05 · UI-03, UI-04 | Cảnh báo, chặn duyệt và cho phép lưu để sửa theo phương án đề xuất | ACT-02, SEQ-Preview, SEQ-Save | TC-12 |
| MF-02 bước 5 và hậu điều kiện | UC-05 · UI-04 | `save_draft` ghi `LayoutDraft` cùng phần tử, quy tắc và tác động. Giữ nguyên form đang dùng | CLASS-02, ERD-02, SEQ-Save | TC-11, TC-13, TC-14 |
| Mục 4 và 8, toàn vẹn | UC-05 · UI-04 | Kiểm tra `version`, `base_revision`, `request_key` và giao dịch | ERD-02, SEQ-Save | TC-15, TC-16, TC-17 |

**Ví dụ rà soát chéo.** Chọn STD-AC-02. Trên FLOW-02, R2 chỉ thấy hai trường với mẫu doanh nghiệp. Trên SEQ-Preview, máy chủ phải lọc trước khi trả dữ liệu. Trong TC-09, người kiểm tra xem cả nội dung phản hồi và màn hình. Nếu một trong ba nơi còn để lộ Email, trả lại bản thiết kế cho người phụ trách trước khi duyệt.
