# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Ước lượng nội bộ: ~350đ/lượt tư vấn, giá gói 1.500.000đ/tháng/phòng khám | Lập bảng ước lượng chi phí mỗi lượt và biên lợi nhuận ở Nhiệm vụ 3 (tầng Bây giờ) |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | Ghi chép phỏng vấn 5 chủ phòng khám nha khoa (ước lượng 60% tin nhắn hỏi bảng giá & giờ trống) | Dùng để xác định 5 việc chính và chỉ số Sao Bắc Đẩu ở Nhiệm vụ 1 |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Chưa | Chưa có báo cáo chạy thử chính thức | Cần chạy thử nghiệm 200 ca với lễ tân trong tầng Bây giờ |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | Chưa có bộ đề chuẩn nha khoa | Việc ưu tiên số 1 trong tầng Bây giờ: xây bộ đề 100 câu hỏi thường gặp và ca nhạy cảm y tế |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Chưa phân loại rủi ro tư vấn y tế và che thông tin SĐT/bệnh án | Đưa việc phân loại rủi ro & che PII (SĐT, tên bệnh nhân) vào tầng Bây giờ trước khi tự động hóa |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có dashboard theo dõi trực tiếp | Thiết lập bảng theo dõi tỷ lệ lễ tân sửa gợi ý và lịch rà soát 30/60/90 ở Nhiệm vụ 4 |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số lịch hẹn khám được đặt thành công qua trợ lý AI mỗi tuần trên mỗi phòng khám (đơn vị: lịch hẹn/tuần/phòng khám, đo hàng tuần).
- Chỉ số đầu vào 1: Tỷ lệ câu trả lời gợi ý được lễ tân duyệt dùng ngay không cần sửa (%) — đo hàng tuần.
- Chỉ số đầu vào 2: Thời gian phản hồi tin nhắn khách hàng trung bình (giây) — đo hàng ngày.
- Chỉ số đầu vào 3: Tỷ lệ câu hỏi có yếu tố y tế nhạy cảm được chuyển đúng cho bác sĩ/lễ tân xử lý (%) — đo hàng tuần.
