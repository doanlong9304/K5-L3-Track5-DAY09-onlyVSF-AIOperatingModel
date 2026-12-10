# Ghi chép Lab 9

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng ví dụ từ `ngay-09/tiep-nhan.csv` hoặc `ket-qua/so-dang-ky-lab.md`.

## Ba câu

- Đề xuất nào nhóm phân cấp khác nhau lúc đầu, và quy tắc nào giải quyết: T1 BonusFit là đề xuất dễ xếp lệch nhất: có thể xem là `CAP_2` vì "chỉ là chương trình thưởng" có dữ liệu cá nhân và hiện trong app (R2a, R2b), hoặc là `CAM` vì mục tiêu cao có thể khiến tài xế chạy quá giờ (CM5). R3b giải quyết phía dưới: BonusFit đặt mức thưởng, tức thu nhập, cho từng tài xế; R3a cũng khớp vì hệ thống dùng ở EU và thuộc nhóm quản lý người lao động như SafeScore ở Ngày 8. CM5 chưa khớp vì phiếu không mô tả kỹ thuật thao túng mà tài xế không nhận ra, nên T1 là `CAP_3` và nguy cơ lái quá giờ được xử lý bằng điều kiện trong đánh giá tác động. T4 GiongNoi thì khác: chấm bực bội, hài lòng từ giọng nói khớp thẳng CM1, nên là `CAM` theo R0 và không xét tiếp R3c dù có dữ liệu sinh trắc.
- Nếu Ủy ban Quản trị AI chỉ có 30 phút mỗi tháng, sổ đăng ký và quy tắc phân cấp giúp Ủy ban thế nào: Trong bốn đề xuất, chỉ T1 BonusFit (`CAP_3`) cần Ủy ban phê duyệt, nên cả 30 phút dành cho hệ thống chạm tới thu nhập của khoảng 42.000 tài xế. T2 TomTat (`CAP_2`, R2a;R2c) do Trưởng phòng Rủi ro AI và DPO duyệt, T3 SacDien (`CAP_1`, R1) do chủ hệ thống tự duyệt. T4 GiongNoi bị từ chối ngay ở tiếp nhận, Ủy ban chỉ nhận báo cáo; dòng `TU_CHOI` trong sổ giúp nhận ra nếu đề xuất này quay lại dưới tên khác. Cột thẩm định lại cho biết trước tháng nào phải xem lại T1 (2028-03).
- Với BonusFit, bằng chứng nào khó có nhất, và vì sao: Khó nhất là báo cáo kiểm định độc lập (`EV-KD`). Nhóm Kiểm định phải chứng minh mô hình dự báo đúng "độ nhạy với tiền thưởng", nhưng không ai quan sát được cùng một tài xế ở hai mức thưởng trong cùng một tuần; muốn biết phải chạy thử có nhóm so sánh, mà chạy thử đã ảnh hưởng tới thu nhập thật. Dữ liệu ở Ba Lan cũng chưa có vì dịch vụ chưa mở. Thiết kế giám sát của con người (`EV-CN`) đứng thứ hai: không thể duyệt tay khoảng 42.000 mức mỗi thứ Hai, nên phải chọn mức bất thường để người xem.

## Nguồn đã kiểm lại

- Trợ lý AI (Claude Code) nháp `tiep-nhan.csv`, `danh-gia-tac-dong.md` và file ghi chép này.
- Cấp, quy tắc, người phê duyệt, bằng chứng tối thiểu và hạn thẩm định lại: đối chiếu với `du-lieu/quy-tac-phan-cap.md`, `du-lieu/nguoi-phe-duyet.csv`, `du-lieu/bang-chung.csv`. `EV-CB` của T1 là phần thêm ngoài mức tối thiểu, vì rủi ro trả thưởng lệch giữa các nhóm.
- Số người, thị trường, dữ liệu và tháng chạy của T1–T4: đối chiếu với `du-lieu/de-xuat-tiep-nhan.md` và `.csv`.
- R3a của T1: suy từ handout 22 (tài xế ở Ba Lan được coi là người lao động) và dòng A08 SafeScore trong `capstone/khung-ai/xep-loai-rui-ro.csv` (EU Phụ lục III điểm 4(b)). Phần này vẫn cần Pháp chế xác nhận (`EV-PC`).
- Cấu trúc đánh giá tác động: đối chiếu với `du-lieu/tom-tat-danh-gia-tac-dong.md`. Phần dùng lại lấy từ `ngay-06/dpia.md` của bài Ngày 6 (FaceCheck và SafeScore).
- Không lấy từ nguồn nào, là đề xuất của bài: mức nghiêm trọng và khả năng, mốc so 4 tuần, thời gian chạy thử 3 tháng. Cần chủ hệ thống và Phòng Rủi ro AI xem lại.
