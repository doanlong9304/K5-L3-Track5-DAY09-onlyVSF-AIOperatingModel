# Ủy ban Quản trị AI · DriverFast v2 · chu trình 3

> Đọc `du-lieu/ho-so-hoi-dong.md`. Quyết định là `DUYET`, `TU_CHOI` hoặc `TRA_LAI`. Mã bằng chứng lấy trong `du-lieu/bang-chung.csv`, cách nhau bằng `;`.
> Chạy `python3 scripts/kiem_hoi_dong.py`.

- Quyết định: TRA_LAI
- Bằng chứng còn thiếu: EV-DS;EV-DPIA;EV-KD;EV-CB;EV-MC;EV-AIIA;EV-GS;EV-CN;EV-PC
- Lý do 1: Phiếu tiếp nhận đã điền đủ, nhưng báo cáo AUC 0,81 do chính Nhóm Khoa học dữ liệu viết nên chưa có kiểm định độc lập. Khoảng 18% hồ sơ có điểm dưới 0,2 sẽ bị từ chối tự động. Phiên bản v2 đã bỏ bước nhân viên quyết định cuối cho nhóm này và chưa có kênh khiếu nại.
- Lý do 2: Datasheet tháng 11/2026 chỉ có 977 hồ sơ Việt Nam, chưa có hồ sơ Ba Lan. DPIA tháng 6/2026 chỉ đánh giá v1 tại Việt Nam, chưa xét việc từ chối tự động hay triển khai tại Ba Lan. Hồ sơ cũng chưa có ý kiến Pháp chế cho đợt mở rộng này.
- Việc phải làm hoặc điều kiện: Ấn định hạn nộp lại trước ngày **15/02/2027**. Trưởng phòng Tuyển dụng tài xế nộp AIIA đã được Phòng Rủi ro AI phản biện, DPIA cập nhật đã được DPO duyệt, kế hoạch giám sát có ngưỡng và hành động, cùng thiết kế nêu rõ kênh khiếu nại và người có quyền xem lại, đảo quyết định hoặc dừng hệ thống. Cùng hạn, Nhóm Khoa học dữ liệu nộp datasheet bổ sung dữ liệu đại diện cho ứng viên Ba Lan, model card có giới hạn sử dụng và kết quả kiểm định công bằng bổ sung theo tuổi bên cạnh giới tính. Nhóm Kiểm định mô hình nộp báo cáo độc lập đã ký, có rà soát kết quả công bằng và tỷ lệ từ chối sai ở ngưỡng 0,2. Pháp chế nộp ý kiến về nghĩa vụ của CaseCo khi triển khai tại Ba Lan. Chỉ triển khai sau khi Ủy ban phê duyệt hồ sơ nộp lại.
