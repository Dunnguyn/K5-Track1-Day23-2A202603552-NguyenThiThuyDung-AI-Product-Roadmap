# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Triển khai trợ lý AI gợi ý trả lời cho lễ tân phòng khám nha khoa trong 45 ngày, mục tiêu giảm phản hồi <= 30s, quyết định lên tự động đặt lịch vào ngày 90. |
| 2. Ba việc chính | Bây giờ: bộ đề 100 ca, che PII & gợi ý Mức 1 · Tiếp theo: tự động chốt lịch đơn giản ngoài giờ (Mức 2) · Sau này: nhắc tái khám ZNS. |
| 3. Cần gì | 2 lễ tân thử nghiệm (15 phút/ngày), 1 quản lý phòng khám duyệt cổng, 1 kỹ sư tích hợp API lịch hẹn, chi phí ước lượng 1.400đ/ca ở Mức 1. |
| 4. Rủi ro lớn nhất | AI tư vấn sai y tế hoặc lộ SĐT/bệnh án; kiểm chứng sớm bằng bộ đề 100 ca và quy tắc che PII trước khi lễ tân dùng (ngày 30). |
| 5. Khi nào xem lại | Rà soát định kỳ ngày 30, 60, 90; rà soát ngay khi có mô hình mới, giá mô hình đổi làm biên Mức 2 < 55%, hoặc quy định PII mới. |

## B · Slide

- Link hoặc file slide: ngay-23/slide-lanh-dao.pdf

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Tầng Bây giờ (gợi ý cho lễ tân & bộ đề) giao vào ngày 45 (05/01/2027). Tầng Tiếp theo (tự động chốt lịch) ra quyết định vào ngày 90 (20/02/2027). Tầng Sau này chỉ mở khi Mức 2 ổn định >= 60 ngày. |
| Nếu sai thì sao? | Có 2 lớp chặn: nếu tỷ lệ lễ tân dùng ngay < 50% hoặc lọt PII vào ngày 45 thì dừng mở rộng; nếu đặt trùng lịch ở Mức 2 thì lùi ngay về Mức 1. Mức lỗ tối đa giới hạn trong 200 ca thử nghiệm (~280.000đ). |
