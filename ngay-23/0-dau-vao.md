# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

Sản phẩm: **Gom việc từ ghi chú** (Case 5), nhóm Sunshine, nối tiếp lab ngày 17 (phỏng vấn) và ngày 19 (3 prototype A/B/C, 2 phiên test). Số thật lấy từ hai repo công khai của nhóm, mở được ở cửa sổ ẩn danh. Mọi số khác trong bài là ước lượng và được ghi rõ chữ "ước lượng".

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Nhóm chưa làm CS9 cho case này; sản phẩm là một tính năng trong app ghi chú, chưa có giá bán | Ước lượng ở NV3 mục B theo giá trị thời gian người dùng tiết kiệm được, ghi rõ là ước lượng, tự tin 0,5. Chi phí thật mỗi việc đo bằng nhật ký ở việc 6 |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | 2 cuộc phỏng vấn ngày 17: [P1 notes](https://github.com/ThuThaoVuong/K5-Track1-Day17-Sunshine/blob/main/interview/2A202604087-notes.md), [P2 notes](https://github.com/ThuThaoVuong/K5-Track1-Day17-Sunshine/blob/main/interview/2A202603966-notes.md), [Insight Summary](https://github.com/ThuThaoVuong/K5-Track1-Day17-Sunshine#4-insight-summary-chặng-4). P2 tìm lại một việc đã ghi mất khoảng 1–2 phút; P1: app chỉ hiện việc vào đúng ngày hạn chót nên việc nhiều ngày bị phát hiện quá muộn | Nguồn danh sách việc và giả thuyết ở NV1 (việc 1, 2); số "1–2 phút" dùng làm giá trị mỗi việc ở NV3 mục B |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [README ngày 19 mục 5](https://github.com/ThuThaoVuong/K5-Track1-Day19-Sunshine#5-dữ-liệu-kiểm-thử--bài-học): 2/2 tester chọn Option C (AI tự đặt nhắc, người giám sát), tester 2 vẫn đòi thấy nguồn ghi chú. [Design sheet §4.2](https://github.com/ThuThaoVuong/K5-Track1-Day19-Sunshine/blob/main/three-option-design-sheet.md#42-canned-ai-output-dùng-cho-b-và-c): bộ 7 ghi chú mẫu, AI nhận 6 việc và bỏ qua 1; trong 6 việc chỉ 2 có độ chắc Cao; Option C tự đặt nhắc 4 việc, 1 việc vào "Cần bạn xem". Danh sách rủi ro: bảng Cost of Failure ở design sheet §3.2. Lưu ý: kết quả AI trong prototype là dựng sẵn, chưa phải AI chạy thật | % duyệt của Mức 1 (4/6 việc) và Mức 2 (1/6 việc) ở NV3, cổng Mức 2; rủi ro "đoán sai hạn" và "bỏ sót việc" đưa vào cổng và khám nghiệm trước |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | Mới có 7 ghi chú mẫu với đáp án dựng sẵn; chưa có bộ đề ghi chú thật có nhãn, chưa có cổng phát hành | Việc 4, tầng Bây giờ: xây bộ đề 300 ghi chú có nhãn (là việc hay không, hạn đúng, độ chắc), 2 người chấm độc lập, xong trước ngày 30 |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Design sheet §3.6 mới nêu yêu cầu (chọn thư mục AI được đọc, tắt tự gom, xoá dữ liệu đã đọc), chưa có kế hoạch | Việc 5, tầng Bây giờ: phân loại rủi ro theo Luật Trí tuệ nhân tạo, mẫu đồng ý xử lý dữ liệu cá nhân, báo người dùng đang dùng AI; phải xong trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có bảng theo dõi chỉ số | Dùng lịch rà soát mẫu ở `4-ra-soat.md`; số cho rà soát lấy từ nhật ký và bảng giám sát ở việc 6 |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: số việc người dùng đã ghi trong ghi chú được đánh dấu xong trước hạn, đếm mỗi tuần, tính trung bình trên một người dùng hoạt động
- Chỉ số đầu vào 1: tỷ lệ việc AI đặt nhắc mà người dùng giữ nguyên (không Hoàn tác, không Đổi ngày), đo mỗi tuần
- Chỉ số đầu vào 2: tỷ lệ việc nhiều ngày được nhắc bắt đầu sớm hơn ngày hạn ít nhất 1 ngày, đo mỗi tuần
- Chỉ số đầu vào 3: tỷ lệ người dùng mở thông báo tóm tắt lúc 21:30 ít nhất 4 tối mỗi tuần (đo việc nhờn thông báo mà P2 nhắc ở ngày 17)
