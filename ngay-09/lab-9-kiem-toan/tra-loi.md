# Tờ trả lời Lab 9 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

Nhóm: onlyVSF

## 1 · Đồng thuận

- Fleiss kappa: 0.49
- Khoảng tin cậy 95% (thấp, cao): 0.34, 0.60
- Đề xuất đồng thuận thấp nhất (mã): P05
- Cặp cấp hay bị nhầm nhất: CAP_2–CAP_1
- Sửa quy tắc nào, sửa câu chữ ra sao để các nhóm bớt lệch nhau: Sửa R3b để ghi rõ quyết định về thu nhập bao gồm việc thay đổi cơ hội nhận cuốc của từng tài xế, kể cả khi họ có quyền từ chối ca gợi ý. XepCa ưu tiên phân cuốc cho người nhận ca nên thuộc CAP_3. Làm rõ ranh giới CAP_2–CAP_1: sau khi loại trừ diện cấm và CAP_3, xếp CAP_2 nếu hệ thống xử lý dữ liệu có thể nhận diện một người trực tiếp hoặc gián tiếp (R2a), tương tác với khách hàng hoặc tài xế hay hiển thị nội dung AI cho họ (R2b), hoặc dùng mô hình hay dịch vụ AI bên thứ ba, kể cả cho công việc nội bộ (R2c). Chỉ xếp CAP_1 theo R1 khi đã xác nhận cả ba tiêu chí đều không áp dụng.

## 2 · Hàng chờ

- Quá SLA khi một cửa (%): 96.67
- Quá SLA khi phân tầng (%): 0.00
- Hồ sơ còn tồn cuối năm khi một cửa: 48
- Sức chứa phiên Ủy ban tối thiểu để quá SLA dưới 10% (số, hoặc "không đạt"): không đạt
- Vì sao thêm sức chứa không cứu được mô hình một cửa: Tăng từ 6 lên 14 hồ sơ mỗi phiên giúp giảm tồn đọng, nhưng tỷ lệ quá SLA chỉ giảm từ 96,67% xuống 42,50% rồi gần như chững lại. Với lịch họp 30 ngày một lần, hồ sơ nộp ngay sau phiên họp có thể phải chờ gần 30 ngày mới được xét, vượt SLA 7 ngày của cấp 1 dù phiên sau còn chỗ. Cả 50 hồ sơ cấp 1 có thể do chủ hệ thống phê duyệt, nên đưa chúng lên Ủy ban làm mất suất xét dành cho hồ sơ cấp 3.

## 3 · Thách thức

- Tỷ lệ duyệt nửa đầu và nửa sau (%): 72.00, 100.00
- Câu hỏi trên mỗi hồ sơ giảm bao nhiêu lần: 10.93
- Số lần chấp nhận rủi ro sai thẩm quyền: 11
- Tỷ lệ phát hiện dẫn tới đổi mô hình (%): 15.00
- Thách thức thật hay đóng dấu, dựa vào số nào: Nửa cuối năm có dấu hiệu đóng dấu phê duyệt. Số hồ sơ tăng từ 50 lên 74 và tỷ lệ duyệt tăng từ 72% lên 100%, trong khi thời gian xem xét giảm từ 17,40 xuống 4,05 phút và số câu hỏi giảm từ 3,28 xuống 0,30 mỗi hồ sơ. Có 11 lần chấp nhận rủi ro sai thẩm quyền, trong đó 8 lần do chủ hệ thống, còn thẩm quyền đối với hệ thống cấp 3 thuộc Ủy ban Quản trị AI. Chỉ 6/40 phát hiện (15%) dẫn đến thay đổi mô hình, cho thấy phản biện ít chuyển thành thay đổi thực tế.

## 4 · Sổ và production

- Hệ thống quá hạn thẩm định lại (mã, cách nhau dấu phẩy): A03, A08, A13
- Hệ thống lệch phiên bản (mã): A05, A06, A11
- Hệ thống chạy production ngoài sổ (mã): A14, A15
- Phần sổ còn đúng (%): 33.33

## 5 · Governance theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 6, 7, 8, 9, 12, 13
- Lý do ngắn cho từng đoạn: **(2)** A14 và A15 đang chạy ngoài sổ. Chỉ 3/9 hệ thống trong sổ còn khớp với thực tế triển khai. **(4)** Tỷ lệ duyệt tăng lên 100% trong khi số câu hỏi mỗi hồ sơ giảm từ 3,28 xuống 0,30. Các chỉ số này chưa chứng minh chất lượng hồ sơ tăng. **(5)** Chỉ 6/40 phát hiện dẫn đến thay đổi mô hình và có 11 lần chấp nhận rủi ro sai thẩm quyền. **(6)** Phát hiện mức CAO F13 vẫn chưa được xử lý. **(7)** EV-TDG và EV-AIIA phục vụ hai mục đích riêng. Biểu mẫu do chủ hệ thống tự điền chưa thể hiện việc tuyến 2 phản biện đánh giá tác động. **(8)** Nhóm Kiểm định báo cáo cho CTO, người quản lý nhóm xây mô hình, làm mất tính độc lập theo quy tắc CaseCo. **(9)** Kênh báo cáo sự cố chưa hoạt động, nên số sự cố được ghi nhận có thể thấp hơn thực tế. **(12)** Hội đồng Đạo đức chưa họp lần nào, nên báo cáo chưa có bằng chứng về hoạt động giám sát của hội đồng. **(13)** A05 là hệ thống cấp 3 do Trưởng phòng Quản lý rủi ro thuộc tuyến 2 đứng tên chủ sở hữu.
