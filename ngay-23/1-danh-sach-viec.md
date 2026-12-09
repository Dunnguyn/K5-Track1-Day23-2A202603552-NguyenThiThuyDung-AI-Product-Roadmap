# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Xây bộ đề chuẩn 100 câu hỏi nha khoa & phân loại rủi ro y tế/che PII cho đội phát triển | Có thước đo đánh giá AI trước khi chạy thử và đảm bảo không lộ SĐT/bệnh án | Ta tin rằng xây bộ đề chuẩn 100 ca và quy tắc che PII cho đội phát triển sẽ giúp kiểm soát chất lượng gợi ý trước khi đưa lễ tân dùng. | Tỷ lệ pass bộ đề >= 85% và 0 ca lọt PII trước 20/12/2026 |
| 2 | Gợi ý câu trả lời bảng giá & giờ trống cho lễ tân phòng khám (Mức 1) | Giảm thời gian gõ lại câu trả lời lặp lại và tăng tốc độ phản hồi khách | Ta tin rằng hiển thị 1 câu trả lời gợi ý cho lễ tân sẽ giúp giảm thời gian phản hồi trung bình xuống dưới 30 giây. | Thời gian phản hồi <= 30s, tỷ lệ lễ tân dùng không cần sửa >= 70% trước 05/01/2027 |
| 3 | Tự động trả lời & chốt lịch hẹn đơn giản (lấy cao răng, khám tổng quát) cho khách hàng | Tăng số lịch hẹn đặt thành công ngoài giờ hành chính mà không cần lễ tân trực | Ta tin rằng cho AI tự chốt lịch các dịch vụ đơn giản cho khách ngoài giờ sẽ tăng số lịch hẹn/tuần thêm 25%. | >= 85% lịch chốt đúng khung giờ, 0 ca đặt trùng lịch, >= 15 lịch/tuần/phòng khám trước 20/02/2027 |
| 4 | Nhắc lịch tái khám định kỳ 6 tháng qua Zalo ZNS cho khách cũ | Tăng tỷ lệ khách quay lại khám định kỳ và doanh thu phòng khám | Ta tin rằng gửi tin nhắn nhắc lịch cá nhân hóa cho khách cũ sẽ tăng tỷ lệ đặt lại lịch hẹn. | Tỷ lệ mở tin >= 60%, tỷ lệ đặt lại lịch >= 15% trước 30/03/2027 |
| 5 | Tự động nghe và tóm tắt cuộc gọi hotline đặt lịch cho quản lý phòng khám | Giúp quản lý nắm bắt lý do khách không đặt lịch qua điện thoại | Ta tin rằng chuyển giọng nói thành văn bản và tóm tắt cuộc gọi sẽ giúp phát hiện 3 lý do rớt khách hàng đầu. | Độ chính xác nhận diện >= 85% trên 50 cuộc gọi thử trước 15/05/2027 |
| 6 | | | | |
| 7 | | | | |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 5 | 1 | 2 | 0.9 | 0.3 | 0.1 | 9,50 | 1 | Tự làm | Nền tảng bắt buộc để có thước đo và tuân thủ PII; rủi ro bị nền tảng lớn nuốt rất thấp (0.1) vì đặc thù nha khoa. |
| 2 | 5 | 4 | 0.8 | 2 | 0.8 | 0.3 | 0.2 | 5,58 | 2 | Tự làm | Giải quyết trực tiếp 60% tin nhắn lặp lại của lễ tân, sẵn sàng dữ liệu cao, công sức nhỏ. |
| 3 | 4 | 5 | 0.8 | 3 | 0.7 | 0.3 | 0.2 | 3,60 | 3 | Tự làm | Tác động lớn nhất tới Chỉ số Sao Bắc Đẩu (số lịch hẹn), nhưng cần xong việc 1 và 2 trước để đảm bảo an toàn. |
| 4 | 3 | 3 | 0.5 | 2 | 0.6 | 0.2 | 0.3 | 1,34 | 4 | Mua | Có thể dùng API ZNS kết hợp mẫu có sẵn, nhưng chưa có dữ liệu lịch sử sạch nên để sau. |
| 5 | 2 | 2 | 0.5 | 4 | 0.4 | 0.2 | 0.5 | 0,24 | 5 | Chờ | Công sức cao, sẵn sàng dữ liệu thấp và dễ bị tính năng có sẵn của tổng đài thay thế; xem lại ngày 30/03/2027. |
| 6 | | | | | | | | | | | |
| 7 | | | | | | | | | | | |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc 1 có độ phủ và tác động tối đa (5), tự tin cao (1), công sức thấp (2), đồng thời hệ số sẵn sàng dữ liệu/đánh giá đều cao (0,9) và rủi ro bị nền tảng lớn nuốt rất thấp (0,1) vì là bộ đề đặc thù nha khoa.
