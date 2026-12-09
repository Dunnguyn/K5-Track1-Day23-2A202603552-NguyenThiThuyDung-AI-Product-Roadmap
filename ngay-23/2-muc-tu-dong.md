# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Đọc tin nhắn và gợi ý 1 câu trả lời nháp trên màn hình lễ tân | Lễ tân đọc, chỉnh sửa toàn bộ hoặc viết lại, rồi tự bấm gửi | Không cần: điểm xuất phát | Có bộ đề chuẩn 100 ca, quy tắc che SĐT/bệnh án (PII), 2 lễ tân thử nghiệm | 100% | Lễ tân phòng khám |
| Mức 1 · Hỗ trợ có duyệt | Gợi ý câu trả lời hoàn chỉnh và đề xuất khung giờ trống phù hợp | Lễ tân kiểm tra nhanh và bấm "Duyệt gửi", chỉ sửa khi sai | Tỷ lệ pass bộ đề >= 85%, 0 ca lọt PII trên 200 ca thử nghiệm, Trưởng nhóm sản phẩm xác nhận | Kết nối lịch hẹn phòng khám, bảng theo dõi tỷ lệ sửa câu | 60% | Lễ tân phòng khám |
| Mức 2 · Tự động một phần | Tự động trả lời & chốt lịch các dịch vụ đơn giản (lấy cao răng, khám tổng quát); ca phức tạp đẩy cho lễ tân | Lễ tân chỉ xử lý các ca có yếu tố y tế nhạy cảm hoặc khiếu nại | Tỷ lệ duyệt dùng ngay >= 80%, 0 ca đặt trùng lịch trên 500 ca, Quản lý phòng khám & Trưởng nhóm sản phẩm xác nhận | Phân loại rủi ro y tế, cơ chế fallback sang lễ tân sau 30 giây | 25% | Quản lý phòng khám |
| Mức 3 · Tự động có giám sát | Tự động trả lời, chốt lịch, nhắc lịch tái khám cho mọi ca thường quy; tự động cảnh báo bất thường | Người giám sát chỉ kiểm tra ngẫu nhiên (sampling) và xử lý cảnh báo | Tỷ lệ lịch hẹn hoàn thành không cần sửa >= 90%, 0 lỗi nghiêm trọng trên 1.000 ca, Chủ phòng khám xác nhận | Hệ thống log kiểm toán đầy đủ, nút tắt khẩn cấp (kill switch) | 10% | Chủ phòng khám |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 350
- Chi phí hạ tầng, công cụ khác mỗi việc: 150
- Số phút mỗi lần duyệt: 1,5
- Chi phí một giờ của người duyệt: 60.000
- Doanh thu hoặc giá trị mỗi việc: 3.000
- Nguồn các số trên: ước lượng của nhóm (lương lễ tân ~60.000đ/giờ, mỗi lượt tư vấn tiết kiệm ~3 phút tương đương 3.000đ giá trị)

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 2.000 | 33% |
| Mức 1 | 60% | 1.400 | 53% |
| Mức 2 | 25% | 875 | 71% |
| Mức 3 | 10% | 650 | 78% |

- Kết luận từ bảng C: Biên lợi nhuận chỉ dương và đạt mức bền vững (>70%) từ Mức 2 (25% duyệt) trở lên; vì vậy Mức 0 và Mức 1 cần giữ ngắn để thử nghiệm an toàn, còn Mức 2 là đích thương mại hóa chính trong 6 tháng đầu.
