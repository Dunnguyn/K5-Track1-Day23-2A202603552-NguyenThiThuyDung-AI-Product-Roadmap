# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Tỷ lệ pass bộ đề >= 85%, 0 ca lọt PII, tỷ lệ lễ tân dùng ngay >= 60% trên 200 ca | Đi tiếp lên Mức 1 hoặc giữ Mức 0 để chỉnh prompt/bộ đề | Trưởng nhóm sản phẩm |
| Ngày 60 | Thời gian phản hồi <= 30s, tỷ lệ dùng ngay >= 70%, số lịch hẹn/tuần tăng >= 15% | Chuẩn bị mở cổng Mức 2 hoặc sửa luồng gợi ý | Trưởng nhóm sản phẩm & Quản lý phòng khám |
| Ngày 90 | Tỷ lệ dùng ngay >= 80%, 0 ca đặt trùng trên 500 ca, biên lợi nhuận >= 70% | Đi tiếp lên Mức 2 / sửa / lùi về Mức 1 / dừng | Chủ phòng khám & Trưởng nhóm sản phẩm |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Điểm pass bộ đề chuẩn 100 ca (>= 85%) và chi phí mỗi việc (<= 350đ) | Chạy thử A/B trên bộ đề chuẩn; nếu đạt và rẻ hơn thì chuyển mô hình | Trưởng nhóm kỹ thuật & Trưởng nhóm sản phẩm |
| Giá mô hình thay đổi | Biên lợi nhuận ở Mức 1 (53%) và Mức 2 (71%) | Nếu biên Mức 2 giảm dưới 55% thì đổi mô hình nhỏ hơn hoặc điều chỉnh giá gói | Trưởng nhóm sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Tỷ lệ giữ chân phòng khám và số lịch hẹn/tuần qua AI | Tập trung sâu vào quy trình đặc thù nha khoa (bộ đề y tế, nhắc tái khám) hoặc tích hợp | Trưởng nhóm sản phẩm |
| Quy định mới hoặc hạn tuân thủ | 0 ca lọt PII/bệnh án, tuân thủ Nghị định bảo vệ dữ liệu cá nhân | Tạm dừng tự động hóa (lùi về Mức 0) cho đến khi cập nhật xong bộ lọc tuân thủ | Trưởng nhóm sản phẩm & Pháp chế |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | AI tư vấn sai chuyên môn nha khoa hoặc để lộ SĐT/bệnh án khách hàng khiến phòng khám mất uy tín | Việc tầng Bây giờ | Việc 1 (bộ đề chuẩn & che PII) và dòng 8 tầng Bây giờ |
| 2 | Lễ tân thấy gợi ý chậm hoặc phải sửa nhiều nên tắt trợ lý AI, quay lại gõ tay | Điều kiện dừng | Dòng 8 tầng Bây giờ (tỷ lệ dùng ngay < 50% vào ngày 45 thì dừng) |
| 3 | AI tự chốt lịch bị trùng giờ bác sĩ hoặc khách hủy nhiều, làm rối lịch phòng khám | Rủi ro theo dõi | Cổng Mức 2 (0 ca đặt trùng trên 500 ca) và dòng 8 tầng Tiếp theo |
