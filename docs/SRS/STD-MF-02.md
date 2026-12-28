# STD-MF-02 · Thiết kế bố cục biểu mẫu và xem trước

**Bản nháp do Tuấn rà soát trong NIC-8** · Nguồn chính là `Studio/REQUIREMENTS.md` mục 3, 5, 6, 8 và 12. Truy vết đến STD-FR-02, STD-RQ-CORE-02 và STD-AC-02.

## Mục đích và ranh giới

Là người thiết kế nghiệp vụ, tôi muốn sắp xếp các trường trên một bản nháp và xem thử dưới từng vai trò để phát hiện lỗi bố cục hoặc lộ dữ liệu trước khi xin duyệt.

**Điều kiện bắt đầu.** Người thiết kế đã đăng nhập, có quyền với công ty và biểu mẫu, có ít nhất một trường được phép dùng. Máy chủ lấy thông tin quyền hiện tại. Chọn vai trò mẫu chỉ giới hạn thêm quyền xem.

**Kết quả cuối.** Hệ thống lưu được cấu hình nháp, phiên bản nền và mô tả tác động. Người dùng khác vẫn làm việc trên biểu mẫu hiện hành. Đề xuất trường mới thuộc STD-MF-01. Quy trình duyệt và công bố thuộc STD-MF-04.

![Người thiết kế và năm ca sử dụng](diagrams/UC-02.svg)

## Năm ca sử dụng

| Mã | Trước khi thực hiện | Người thiết kế và hệ thống | Kết quả quan sát được |
|---|---|---|---|
| UC-01 | Được phép thiết kế | Chọn mô hình, biểu mẫu và phiên bản nền. Hệ thống kiểm tra quyền và đọc mô tả trường. | Có mã biểu mẫu, dấu phiên bản và danh sách trường hợp lệ. |
| UC-02 | Đã chọn được biểu mẫu | Gom trường vào nhóm, đổi vị trí, thứ tự nhập và kiểu hiển thị (widget). | Bản làm việc thể hiện thứ tự mới, chưa sửa màn hình thật. |
| UC-03 | Đã có trường đích | Chọn trường nguồn, toán tử và giá trị có kiểu. Máy chủ đối chiếu kiểu và danh sách cho phép. | Điều kiện hợp lệ hoặc thông báo cách sửa. Có thể bỏ điều kiện nếu trường luôn hiện. |
| UC-04 | Cấu hình hợp lệ và có dữ liệu giả | Chọn mẫu, xem lần lượt theo R1 và R2. Máy chủ lọc quyền trước khi trả kết quả. | Mỗi vai trò chỉ nhận các trường được xem. Có thể trở lại UC-02. |
| UC-05 | Đã xem trước bản đang sửa | Nhập tác động, yêu cầu lưu. Hệ thống đối chiếu lại quyền và hai phiên bản, sau đó ghi trong một giao dịch. | Có mã nháp và phiên bản mới, giữ nguyên dữ liệu nghiệp vụ. |

## Ví dụ để cả nhóm vẽ cùng một tình huống

Mẫu M1 là **Công ty Mẫu**, Điện thoại `000 000 0000`, Email `demo@example.invalid` và `is_company = true`. Mẫu M2 là một liên hệ cá nhân giả với `is_company = false`. Quy tắc minh họa chỉ hiển thị Điện thoại nếu liên hệ là doanh nghiệp.

| Quyền giả lập | M1 · Doanh nghiệp | M2 · Cá nhân |
|---|---|---|
| R1 · Được xem Email | Tên, Điện thoại, Email | Tên, Email |
| R2 · Bị giới hạn Email | Tên, Điện thoại | Tên |

Bảng giả định người thiết kế có quyền với cả ba trường. Nếu quyền thật hẹp hơn, máy chủ tiếp tục thu hẹp kết quả. R1 và R2 là vai trò thử nghiệm đề xuất. Odoo chưa được cấu hình hai vai trò này.

## Ngoại lệ và tiêu chí chấp nhận

- **Thiếu quyền.** Từ chối thao tác kể cả khi gọi trực tiếp. Khi chuyển từ R1 sang R2, gỡ ngay dữ liệu xem trước của R1. STD-AC-02 yêu cầu không để lộ Email qua phản hồi, lỗi hay dữ liệu cũ.
- **Điều kiện không hợp lệ.** Trường đã xóa, sai mô hình, sai kiểu, widget hoặc toán tử ngoài danh sách phải gây lỗi rõ ràng. Không diễn giải chuỗi người dùng nhập thành mã thực thi. Không đưa bản lỗi sang công bố.
- **Trường bắt buộc bị ẩn và chưa có giá trị.** Cảnh báo và chặn duyệt. Thiết kế đề xuất vẫn cho lưu nháp để sửa. Dùng một trường bắt buộc giả lập riêng khi kiểm tra nhánh này.
- **Bản nền hoặc bản nháp đã thay đổi.** Báo xung đột và giữ bản mới hơn. Khi gửi lại cùng yêu cầu sau sự cố mạng, không được tạo thêm bản ghi hoặc tăng phiên bản lần thứ hai.

Xem [ma trận kiểm tra](../testing/README.md) và [các giả định đang chờ quyết định](Fit-Gap.md).
