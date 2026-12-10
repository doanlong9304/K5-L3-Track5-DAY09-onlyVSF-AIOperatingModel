# TEAM · Track 5 · Day 09

- **Tên nhóm**: onlyVSF
- **Lớp**:L3 - Track5
- **Nhóm đọc chéo sổ đăng ký AI của chúng tôi**: Nhóm BaChiEm

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 9 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | doanlong9304 | Đoàn Gia Long | 2A202603443 | Mạch 1 (chu trình 1–3): `ngay-09/ba-tuyen.csv`, `cam-su-dung.md`, `hoi-dong.md`; mạch 4 (Lab 9 phần B kiểm toán): `ket-qua/kt1–kt4`, `ngay-09/lab-9-kiem-toan/tra-loi.md` |
| 2 | CapybaraSlayer96 | Đoàn Xuân Duy Bảo | 2A202603858 | Mạch 2 (Lab 9 phần A): `ngay-09/tiep-nhan.csv`, `danh-gia-tac-dong.md`, `lab-9.md`, `ket-qua/so-dang-ky-lab.md` |
| 3 | iat-123 | Trần Văn Tài | 2A202603506 | Capstone: `so-dang-ky-ai.csv` (7 hệ thống), `chinh-sach-ai.md`, mục "Bộ máy quản trị AI" trong `charter-v0.md`, `danh-gia-tac-dong.md` (A05) |

## Vai trong ba chu trình và Lab 9

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to phiếu, hồ sơ, đối chiếu quy tắc phân cấp, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-09/lab-9.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba tuyến | Long | Bảo | Tài |
| Chu trình 2 · Chính sách và tiếp nhận | Tài | Long | Bảo |
| Chu trình 3 · Ủy ban quyết định | Bảo | Tài | Long |
| Lab 9 | Bảo | Tài | Long |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @iat-123

- Việc đã làm: Làm phần capstone. Điền sổ đăng ký AI cho 7 hệ thống (`so-dang-ky-ai.csv`: cấp nội bộ, quy tắc khớp, người phê duyệt, trạng thái, lịch thẩm định), viết chính sách AI 9 mục (`chinh-sach-ai.md`), điền mục "Bộ máy quản trị AI" trong `charter-v0.md` và làm đánh giá tác động cho A05 (`danh-gia-tac-dong.md`, đề xuất KHONG_CHAP_NHAN, chờ KD kiểm định).
- Điều học được: DPIA cho biết dữ liệu có được xử lý đúng luật không, nhưng không cho biết nếu hệ thống quyết sai thì ai mất gì; phần đó phải làm mới ở đánh giá tác động (DPIA Ngày 6 chỉ viết cho FaceCheck và SafeScore, không viết cho A05). Một hệ thống mức VN "thấp" vẫn có thể lên CAP_3 qua bậc EU hoặc R3b, vì CaseCo chọn phân cấp chặt hơn luật.

### @doanlong9304

- Việc đã làm: Làm mạch 1 và mạch 4. Đặt 7 vai của CaseCo vào ba tuyến (`ngay-09/ba-tuyen.csv`), viết ba sử dụng bị cấm cho GiongNoi, SafeScore và DriverFast (`cam-su-dung.md`), và đóng vai Ủy ban ra quyết định TRA_LAI cho DriverFast v2 (`hoi-dong.md`), với hạn nộp lại 15/02/2027 và người chịu trách nhiệm cho từng bằng chứng. Ở phần B, chạy bốn script kiểm toán kt1–kt4, chép kết quả vào `tra-loi.md` và chỉ ra 9 đoạn governance theatre trong báo cáo thường niên.
- Điều học được: học cách phân cấp AI theo tác động thực tế lên từng người. Chẳng hạn, gợi ý ca có thể ảnh hưởng đến thu nhập nếu tài xế nhận ca được ưu tiên phân cuốc. Tôi cũng học cách kiểm tra quản trị qua bằng chứng: ai kiểm định, ai có quyền chấp nhận rủi ro, ứng viên khiếu nại ở đâu và hệ thống đang chạy có khớp với sổ đăng ký không. Khi tỷ lệ duyệt lên 100% mà số câu hỏi mỗi hồ sơ giảm mạnh, tôi sẽ xem phản biện đã dẫn đến sửa mô hình hay chặn rủi ro nào.

### @CapybaraSlayer96

- Việc đã làm: Phụ trách mạch 2, dùng Claude Code để nháp và chạy script kiểm. Tiếp nhận T1–T4 (`ngay-09/tiep-nhan.csv`): BonusFit `CAP_3`, TomTat `CAP_2`, SacDien `CAP_1`, GiongNoi bị từ chối theo CM1. Đánh giá tác động BonusFit với 5 tác hại và biện pháp đi kèm (`danh-gia-tac-dong.md`), đề xuất chấp nhận có điều kiện; ghi chép Lab 9 (`lab-9.md`).
- Điều học được: DPIA cho biết dữ liệu được xử lý thế nào, nhưng không cho biết ai bị trả ít hơn cho cùng số chuyến. Với BonusFit, câu hỏi đó và nguy cơ lái quá giờ chỉ hiện ra khi đánh giá tác động tới con người.
