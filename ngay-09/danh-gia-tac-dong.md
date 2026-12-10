# Đánh giá tác động · T1 BonusFit · Lab 9 bước 5

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Mức khả năng là phán đoán ban đầu trước khi có biện pháp, chưa có số đo vì hệ thống chưa chạy.
> Chạy `python3 scripts/kiem_danh_gia.py`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: BonusFit dự báo độ nhạy của từng tài xế với tiền thưởng, rồi đặt mục tiêu số chuyến và mức thưởng tuần riêng cho người đó. Đây là quyết định về thu nhập của một người cụ thể (R3b).
- Ai dùng kết quả, có người duyệt trước không: Hệ thống thưởng gửi mục tiêu thẳng vào app tài xế mỗi thứ Hai, không ai duyệt từng mức. Chủ hệ thống là Giám đốc Vận hành tài xế. Phiếu chưa nêu ai phát hiện mức sai và tài xế khiếu nại ở đâu.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Khoảng 42.000 tài xế ở Việt Nam và tài xế ở Ba Lan khi mở dịch vụ. Dễ bị tổn thương nhất là người sống chủ yếu nhờ tiền chạy xe, người chỉ chạy được ít giờ (chăm con, sức khỏe) và tài xế mới có ít lịch sử chuyến. Hành khách và người đi đường cũng chịu rủi ro nếu tài xế lái khi mệt, dù họ không có dữ liệu trong hệ thống.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): DPIA Ngày 6 viết cho FaceCheck và SafeScore, không phải cho BonusFit, nên chỉ dùng lại được ba phần. (1) Khung mô tả luồng từ app và kho dữ liệu tài xế. (2) Lập luận về cơ sở pháp lý: không dựa vào sự đồng ý khi tài xế từ chối thì mất quyền lợi; việc chấm điểm gắn với thưởng phải dừng tới khi hợp đồng tài xế được sửa và báo trước 30 ngày. (3) Biện pháp: giới hạn trường dữ liệu theo mục đích, thời hạn lưu, kênh thực hiện quyền và khiếu nại trong app.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: DPIA chưa có mục đích "dự báo độ nhạy với tiền thưởng" và chưa có dữ liệu thu nhập theo tuần, giờ trực tuyến, tỷ lệ nhận cuốc, nên phải có bản DPIA riêng cho BonusFit do DPO duyệt (EV-DPIA). DPIA cũng không trả lời: hai người làm như nhau có được thưởng như nhau không, mục tiêu có đẩy tài xế lái quá sức không, mô hình sai thì ai mất tiền và ai sửa.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| H1. Mục tiêu số chuyến cao khiến tài xế chạy thêm khi đã mệt để kịp mốc thưởng cuối tuần, dẫn tới tai nạn | Tài xế, hành khách, người đi đường | 3 | 2 | KHONG |
| H2. Trả thưởng thấp hơn cho cùng số chuyến: người được dự báo "vẫn chạy dù thưởng thấp", thường là người cần tiền nhất, bị đặt mức thấp hơn đồng nghiệp | Tài xế phụ thuộc thu nhập từ CaseCo | 3 | 3 | MOT_PHAN |
| H3. Mô hình đặt mục tiêu sai, ngoài tầm với của một tài xế; người đó chạy cả tuần mà mất thưởng, không ai phát hiện vì không ai duyệt từng mức | Tài xế mới, tài xế vừa nghỉ ốm hay đổi lịch chạy | 2 | 3 | MOT_PHAN |
| H4. Bất lợi gián tiếp cho một nhóm: giờ trực tuyến và tỷ lệ nhận cuốc phản ánh việc chăm con, tuổi hay sức khỏe, nên nhóm này liên tục nhận mức thưởng kém hơn | Tài xế nữ, tài xế lớn tuổi, người chỉ chạy được ít giờ | 3 | 2 | MOT_PHAN |
| H5. Tài xế không biết mức của mình do AI đặt và vì sao khác người khác, nên không thể thương lượng hay khiếu nại | Toàn bộ tài xế nhận mục tiêu | 2 | 3 | CO |

## 4. Quyền và lợi ích bị chạm tới

- Thu nhập và được trả công bằng cho cùng một công việc (H2, H3).
- An toàn, sức khỏe và thời gian nghỉ của tài xế; an toàn của hành khách và người đi đường (H1).
- Không bị phân biệt đối xử, kể cả qua biến thay thế (H4).
- Được biết, được giải thích, được khiếu nại và được người có thẩm quyền xem lại (H3, H5).
- Riêng tư: thu nhập và thói quen làm việc bị dùng để suy ra mức phụ thuộc vào tiền thưởng (H2).

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| H1 | Đặt trần giờ lái an toàn; mục tiêu phải đạt được trong trần này. Chạm trần thì app ngừng giao cuốc và ngừng nhắc mốc thưởng, tài xế không mất phần thưởng đã tích lũy. Theo dõi giờ lái và tai nạn hằng tuần so với nhóm không dùng BonusFit | Giám đốc Vận hành tài xế |
| H2 | Không dùng độ nhạy dự báo để hạ tiền thưởng. Công bố một bảng thưởng sàn chung theo số chuyến; BonusFit chỉ được giữ hoặc tăng so với sàn. Hằng tháng so tiền thưởng trên mỗi chuyến giữa các nhóm độ nhạy | Giám đốc Vận hành tài xế |
| H3 | Trước mỗi thứ Hai, Trưởng nhóm Vận hành tài xế duyệt các mức lệch xa trung bình 4 tuần của chính tài xế và mọi mức cho người có ít lịch sử; có quyền sửa từng mức và dừng cả đợt gửi. Đặt sai thì trả bù phần thưởng | Trưởng nhóm Vận hành tài xế |
| H4 | Kiểm định công bằng theo giới tính, tuổi và nhóm giờ chạy trước khi phát hành và mỗi quý (EV-CB), Nhóm Kiểm định mô hình xem lại độc lập. Chênh lệch vượt ngưỡng Ủy ban đặt thì quay về bảng thưởng chung | Giám đốc Vận hành tài xế |
| H5 | Thông báo trong app rằng mục tiêu do AI đề xuất, các yếu tố chính và mức sàn chung; nút khiếu nại có người xem lại trong 5 ngày làm việc, cùng hạn với khiếu nại điểm ở DPIA Ngày 6; cho chọn về bảng thưởng chung mà không bị giảm cuốc | Giám đốc Vận hành tài xế |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: H1 vẫn cao nhất vì tai nạn không đảo ngược được, và trần giờ không thấy được giờ tài xế chạy cho nền tảng khác. H2 và H4 giảm nhưng chưa hết: phần tăng trên mức sàn vẫn có thể lệch giữa các nhóm, chỉ đo được sau khi chạy thử.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Chưa được chạy với thiết kế hiện tại trong phiếu. Ủy ban Quản trị AI chỉ xét cho chạy thử khi đủ (1) và (2), và chỉ xét mở rộng sau (3). (1) Trần giờ lái, mức thưởng sàn, bước duyệt mức bất thường và kênh khiếu nại đã hoạt động. (2) Có DPIA riêng cho BonusFit được DPO duyệt, báo cáo kiểm định độc lập do Nhóm Kiểm định mô hình ký, cùng đủ bằng chứng ghi ở dòng T1 của `tiep-nhan.csv`. (3) Sau khi Ủy ban duyệt, chạy thử 3 tháng ở Việt Nam với một nhóm nhỏ tài xế tự nguyện, có nhóm so sánh; giờ lái quá trần hoặc tai nạn tăng so với nhóm so sánh thì Giám đốc Vận hành tài xế dừng ngay và báo Ủy ban. (4) Chưa mở ở Ba Lan tới khi Pháp chế trả lời: tài xế Ba Lan có được coi là người lao động không, CaseCo có nghĩa vụ gì theo EU AI Act, và có phải thông báo hay tham vấn người lao động trước không. Nếu không đặt được trần giờ hoặc mức sàn, đề xuất đổi thành KHONG_CHAP_NHAN và phiếu quay lại bước sàng lọc để Phòng Rủi ro AI xét lại theo CM5. Người ký: Ủy ban Quản trị AI, DPO đồng phê duyệt.
