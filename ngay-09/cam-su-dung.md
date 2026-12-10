# Ba sử dụng bị cấm cho chính sách AI của CaseCo · chu trình 2

> Mỗi mục trả lời ba câu: không được làm gì, vì sao, kiểm bằng cách nào. Gọi tên dữ liệu, quyết định hay hệ thống cụ thể của CaseCo.
> Xem ví dụ “chưa dùng được” và “dùng được” trong `du-lieu/khung-chinh-sach-ai.md`. Chạy `python3 scripts/kiem_cam.py`.

## Cấm 1

- Không được: Dùng GiongNoi để suy luận mức bực bội hoặc hài lòng của tài xế từ bản ghi âm cuộc gọi tổng đài hay dùng điểm suy luận đó để ưu tiên phân cuốc.
- Vì sao: Tài xế có thể mất cuốc và giảm thu nhập khi hệ thống diễn giải sai giọng nói của họ.
- Kiểm bằng cách: Đối chiếu nguồn dữ liệu và mục đích trên phiếu tiếp nhận GiongNoi với danh sách biến xếp hạng của hệ thống điều phối cuốc.

## Cấm 2

- Không được: Dùng dân tộc, tôn giáo, quốc tịch hoặc biến thay thế cho các thuộc tính này, như quê quán hay họ, trong SafeScore để quyết định thưởng hoặc kỷ luật tài xế.
- Vì sao: Tài xế có thể bị giảm thưởng hoặc chịu kỷ luật vì xuất thân hoặc tín ngưỡng của mình.
- Kiểm bằng cách: Rà soát danh sách biến và nguồn gốc từng biến trong hồ sơ kiểm định SafeScore để phát hiện cả thuộc tính trực tiếp lẫn biến thay thế.

## Cấm 3

- Không được: Dùng DriverFast để chấm điểm ứng viên tài xế từ bài đăng, lượt tương tác trên mạng xã hội hoặc danh bạ cá nhân nhằm quyết định có duyệt hồ sơ ứng tuyển hay không.
- Vì sao: Ứng viên có thể mất cơ hội làm việc vì hành vi ngoài nền tảng CaseCo không phản ánh khả năng lái xe.
- Kiểm bằng cách: Đối chiếu danh sách nguồn dữ liệu trong phiếu tiếp nhận DriverFast với danh sách biến và nhật ký nhập dữ liệu khi kiểm định mô hình.
