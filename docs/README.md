# Studio · Thiết kế bố cục biểu mẫu và xem trước

**Nhóm I CNPM · STD-MF-02 · Sprint 3 · 23–30/12/2026**

## Sản phẩm nhóm sẽ làm là gì?

Nhóm dự kiến xây một **tiện ích chạy bên trong giao diện web của Odoo**. Người có quyền thiết kế mở một biểu mẫu nghiệp vụ có sẵn, chỉnh cách sắp xếp các trường, xem thử theo từng vai trò rồi lưu bản nháp. Nhân viên sử dụng biểu mẫu để làm việc hằng ngày. Họ chỉ thấy thay đổi sau bước duyệt và công bố thuộc STD-MF-04.

Việc tạo khảo sát từ trang trắng, gửi đường dẫn cho người khác điền và thu câu trả lời nằm ngoài STD-MF-02. Việc tạo thêm trường dữ liệu mới thuộc STD-MF-01.

## Ví dụ trên Odoo

Người thiết kế muốn đưa Tên lên đầu biểu mẫu liên hệ và chỉ hiện Điện thoại với doanh nghiệp. Họ cần xem trước với hai vai trò để chắc chắn người bị hạn chế không nhận được Email. Khi lưu, chỉ bản nháp thay đổi. Người đang dùng Odoo vẫn thấy biểu mẫu cũ.

**Bắt đầu từ [luồng bốn màn hình](SRS/diagrams/FLOW-02.svg)**. Để xem cả 9 hình, mở [So-do.html](So-do.html) bằng trình duyệt từ thư mục `docs` trên máy. Khi đọc trên GitHub, chọn từng liên kết ảnh bên dưới. Mở tệp `.drawio` tương ứng trong diagrams.net để sửa hình, sau đó xuất lại SVG cùng tên.

> Đây là bản thiết kế ban đầu để từng người kiểm tra, chỉnh sửa và gửi duyệt. Biểu mẫu liên hệ, hai vai trò mẫu và cách lưu là đề xuất. Nhóm chưa nghiệm thu thiết kế hoặc chạy thử tính năng STD-MF-02.

**Bản in** [PDF 9 trang](reports/So-do-STD-MF-02.pdf) ghi lại bản vẽ ngày 27/12/2026. Trang 4 minh họa luồng màn hình. Khi cập nhật sơ đồ, giữ nền trắng, chữ đen, đường nét đơn giản và xuất lại ảnh cùng tên. PDF là bản chụp tại thời điểm xuất, không tự thay đổi theo tệp nguồn.

## Phân công trong Sprint 3

| Phụ trách | Jira | Sơ đồ cần rà soát | Tài liệu đi kèm | Hạn |
|---|---|---|---|---|
| Tuấn | [NIC-8](https://fitngthz.atlassian.net/jira/browse/NIC-8) | [Use Case](SRS/diagrams/UC-02.svg) | [5 ca sử dụng](SRS/STD-MF-02.md) | 29/12 |
| Thanh | [NIC-9](https://fitngthz.atlassian.net/jira/browse/NIC-9) | [Activity](SRS/diagrams/ACT-02.svg) và [luồng màn hình](SRS/diagrams/FLOW-02.svg) | [Yêu cầu giao diện](SRS/README.md) | 29/12 |
| Trung | [NIC-10](https://fitngthz.atlassian.net/jira/browse/NIC-10) | [Class](SWD/diagrams/CLASS-02.svg) và [ERD](SWD/diagrams/ERD-02.svg) | [Từ điển dữ liệu](SWD/Data-Dictionary.md) | 29/12 |
| Thịnh | [NIC-11](https://fitngthz.atlassian.net/jira/browse/NIC-11) | [Sequence xem trước](SWD/diagrams/SEQ-Preview.svg) và [lưu nháp](SWD/diagrams/SEQ-Save.svg) | [Ca kiểm tra](testing/README.md) | 29/12 |
| Thái | [NIC-12](https://fitngthz.atlassian.net/jira/browse/NIC-12) | [Ngữ cảnh](SRS/diagrams/CTX-02.svg) và [Package](SWD/diagrams/PKG-02.svg) | [Khảo sát Odoo](SRS/Fit-Gap.md), [thiết kế](SWD/README.md) và [truy vết](SRS/Traceability.md) | 30/12 |

## Từ bản vẽ đến mã nguồn

1. **Thái chia sẻ bản đầu.** Đọc [quy trình Git và GitHub](CONTRIBUTING.md) để đưa bộ tài liệu lên nhánh riêng, rà soát rồi gộp vào `main`. Thành viên đồng bộ fork sau khi tài liệu đã có trên kho gốc.
2. **Nhóm thống nhất ví dụ.** Dùng [bảng Fit–Gap](SRS/Fit-Gap.md) để chốt biểu mẫu, quyền và giới hạn. Xem [đối chiếu báo cáo mẫu](references/README.md) để biết hình nào dùng cho phần nào của báo cáo.
3. **Mỗi thành viên cập nhật phần được giao.** Kiểm tra tên màn hình, trường, mũi tên, cả nhánh thành công lẫn lỗi. Gửi một Pull Request theo mã Jira, ghi nội dung đã sửa và cách kiểm tra. Gắn liên kết PR vào Jira.
4. **Nhóm rà soát trước khi code.** So sánh [hợp đồng xử lý](SWD/API-Contract.md) với Class, ERD và Sequence. Chốt [phần cần tùy biến](SWD/CUSTOMIZATION.md), [môi trường Docker](SWD/Runbook.md) và các câu hỏi còn mở. Chỉ ghi kết quả kiểm thử có minh chứng.

## Hồ sơ của nhóm

- [Kế hoạch và rủi ro](PMP/README.md) · [Biên bản rà soát](meetings/README.md) · [Báo cáo Sprint 3](reports/README.md) · [Báo cáo cá nhân](individual/README.md)
- [Bảng Jira](https://fitngthz.atlassian.net/jira/software/projects/NIC/boards/3/backlog) · [Kho gốc](https://github.com/fitnguyenthaiz/project_cnpm_group_i) · [Giới thiệu dự án](../README.md)

**Phạm vi cần xác nhận với giảng viên.** Bộ tài liệu này đi sâu vào STD-MF-02. Đề bài toàn phân hệ Studio nêu 5 luồng nghiệp vụ và 2 luồng AI. Cần xác nhận phạm vi cuối kỳ trước khi lập kế hoạch cho các luồng còn lại.
