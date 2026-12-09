# 4 · Bảng Bây giờ / Tiếp theo / Sau này

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md). Mỗi tầng 1–2 việc lấy từ [danh sách việc](1-danh-sach-viec.md) và [các mức tự động](2-muc-tu-dong.md).
>
> - **Bây giờ (0–3 tháng):** cam kết, có ngày giao. Đủ **8/8 dòng**.
> - **Tiếp theo (3–6 tháng):** định hướng. Có giả thuyết, chỉ số và **ngày ra quyết định**; chưa hứa ngày giao.
> - **Sau này (6–12 tháng):** khám phá. Ít chi tiết, **không ghi ngày**; ghi điều kiện để xem lại hoặc bỏ.

| Dòng | Bây giờ (0–3 tháng) | Tiếp theo (3–6 tháng) | Sau này (6–12 tháng) |
|---|---|---|---|
| 1. Việc chính | Xây bộ đề chuẩn 100 ca, che PII & gợi ý trả lời bảng giá/giờ trống cho lễ tân (Việc 1 & 2) | Tự động trả lời & chốt lịch hẹn đơn giản ngoài giờ (Việc 3) | Nhắc lịch tái khám ZNS & tóm tắt cuộc gọi hotline (Việc 4 & 5) |
| 2. Giả thuyết | Ta tin rằng gợi ý câu trả lời kèm bộ đề chuẩn sẽ giảm thời gian phản hồi lễ tân xuống <= 30s | Ta tin rằng AI tự chốt lịch đơn giản ngoài giờ sẽ tăng số lịch hẹn/tuần thêm 25% | Ta tin rằng nhắc lịch ZNS và tóm tắt cuộc gọi sẽ tăng tỷ lệ khách quay lại thêm 15% |
| 3. Chỉ số và ngưỡng | Tỷ lệ pass bộ đề >= 85%, 0 ca lọt PII, thời gian phản hồi <= 30s, tỷ lệ dùng ngay >= 70% | >= 85% lịch chốt đúng khung giờ, 0 ca đặt trùng, >= 15 lịch/tuần/phòng khám | Tỷ lệ mở tin ZNS >= 60%, tỷ lệ đặt lại lịch >= 15% |
| 4. Mức tự động | Từ Mức 0 lên Mức 1 (Hỗ trợ có duyệt, 60% duyệt) | Từ Mức 1 lên Mức 2 (Tự động một phần, 25% duyệt) | Từ Mức 2 lên Mức 3 (Tự động có giám sát, 10% duyệt) |
| 5. Cổng đánh giá | Pass bộ đề >= 85%, 0 ca lọt PII trên 200 ca thử nghiệm, Trưởng nhóm SP xác nhận | Tỷ lệ dùng ngay >= 80%, 0 ca đặt trùng trên 500 ca, Quản lý phòng khám & Trưởng nhóm SP xác nhận | Tỷ lệ hài lòng >= 90%, 0 lỗi nghiêm trọng trên 1.000 ca, Chủ phòng khám xác nhận |
| 6. Điều kiện cần | Bộ đề 100 ca nha khoa, quy tắc che SĐT/bệnh án, 2 lễ tân thử nghiệm, bảng theo dõi tỷ lệ sửa | Kết nối API lịch hẹn phòng khám, phân loại rủi ro y tế, fallback sang lễ tân sau 30s | Dữ liệu lịch sử khám sạch, API Zalo ZNS, hệ thống log kiểm toán & kill switch |
| 7. Căn cứ kinh tế | Chi phí Mức 1: 1.400đ/ca, biên 53% (ước lượng giá trị 3.000đ/ca ở bảng C) | Chi phí Mức 2: 875đ/ca, biên 71% — đạt ngưỡng thương mại hóa bền vững | Chi phí Mức 3: 650đ/ca, biên 78%; ZNS dùng giải pháp Mua API sẵn |
| 8. Điều kiện dừng | NẾU tỷ lệ lễ tân dùng ngay < 50% hoặc có >= 1 ca lọt PII VÀO ngày 45 THÌ dừng mở rộng và sửa lại bộ đề/prompt | NẾU tỷ lệ đặt trùng lịch > 0 hoặc sai tư vấn y tế >= 1 ca VÀO ngày 90 THÌ lùi về Mức 1 | Chỉ xem lại khi Mức 2 ổn định >= 60 ngày và có dữ liệu lịch sử sạch của >= 5 phòng khám |

- Ngày giao của tầng Bây giờ: Ngày 45 (05/01/2027)
- Ngày ra quyết định của tầng Tiếp theo: Ngày 90 (20/02/2027)
