# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

Tôi thiết kế mức tự động cho **việc 1 · AI gom việc từ ghi chú, đoán hạn và đặt nhắc** (hạng 4, `Tự làm`). Ba việc xếp trên nó là việc trình bày nguồn và việc chìm, AI không trực tiếp làm, nên theo hướng dẫn tôi chọn việc AI làm có hạng cao nhất. Mức 0 tương ứng Option B, Mức 2 tương ứng Option C của lab ngày 19. "Một ca" là một việc AI đề xuất từ một ghi chú.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Lúc 21:30 đọc các ghi chú chữ trong ngày, soạn sẵn một bản nháp danh sách việc, mỗi việc có hạn đoán, độ chắc và câu ghi chú gốc; chưa tự đặt nhắc nào | Lướt từng thẻ, bấm Giữ, Sửa hoặc Bỏ, thêm lại ghi chú AI bỏ sót; phải bấm Lưu thì nhắc mới được đặt | Không cần: điểm xuất phát | Dữ liệu: ghi chú thật của 30 người thử đã đồng ý. Hạ tầng: chạy theo lô lúc 21:30, nhật ký cho từng thẻ (việc 6). Tuân thủ: báo người dùng đang dùng AI, nói rõ ngày giờ là do AI đoán, mẫu đồng ý xử lý dữ liệu cá nhân, cho chọn thư mục AI được đọc. Con người: trưởng nhóm sản phẩm đọc nhật ký mỗi tuần | 100% | Chính người dùng, duyệt mọi thẻ trước khi bấm Lưu |
| Mức 1 · Hỗ trợ có duyệt | Tự đặt nhắc cho việc có độ chắc Cao (ngày giờ ghi rõ trong ghi chú) và báo lại trong thông báo tóm tắt; việc độ chắc Trung bình, Thấp hoặc không có hạn vẫn nằm trong bản nháp chờ duyệt; việc dính tới tiền thì chỉ nhắc | Duyệt những việc AI chưa chắc trong bản nháp; xem lại và Hoàn tác nhắc AI đã tự đặt nếu thấy sai | Phải đạt cả hai: (1) chạy bộ đề, không có lỗi nào đặt sai ngày trên ≥ 300 việc độ chắc Cao (bổ sung ghi chú vào bộ đề nếu 300 ghi chú chưa đủ 300 việc độ chắc Cao), tức chứng minh được lỗi thật dưới 1%; (2) trong đợt thử Mức 0, người dùng giữ nguyên ≥ 85% đề xuất, tính trên ≥ 500 ca. Người xác nhận: trưởng nhóm sản phẩm, ký kèm ngày và phiên bản bộ đề | Dữ liệu: bộ đề 300 ghi chú có nhãn, 2 người chấm khớp ≥ 85% (việc 4). Hạ tầng: nút Hoàn tác và Hoàn tác tất cả, nhãn "Chỉ nhắc, bạn tự chuyển tiền", nguồn hiện ngay trên thẻ (việc 3). Tuân thủ: AI không tự làm hành động tiền và không gửi tin cho ai. Con người: trưởng nhóm sản phẩm ký cổng, 2 người chấm bộ đề | 67% | Người dùng duyệt việc độ chắc Trung bình, Thấp và việc không có hạn (4/6 việc ở bản thử 7 ghi chú ngày 19); trưởng nhóm sản phẩm xem mẫu nhật ký mỗi tuần |
| Mức 2 · Tự động một phần | Tự đặt nhắc cho cả việc độ chắc Cao lẫn Trung bình (việc Trung bình gắn badge vàng kèm ngày thay thế), nhắc bắt đầu sớm cho việc nhiều ngày; chỉ việc độ chắc Thấp mới vào mục "Cần bạn xem"; mỗi tối gửi đúng một thông báo tóm tắt | Xử lý mục "Cần bạn xem"; Đổi ngày hoặc Hoàn tác khi AI đoán sai; bấm báo lỗi | Phải đạt cả bốn: (1) đoán đúng hạn ≥ 97% trên ≥ 500 ca của bộ đề mở rộng, đủ để chắc trên 95%; (2) khi chạy Mức 1, tỷ lệ Hoàn tác hoặc Đổi ngày < 10% trên ≥ 1.000 ca nhắc thật; (3) số việc phải đẩy sang "Cần bạn xem" ≤ 17% trên ≥ 500 ca, không tệ hơn bản thử ngày 19 (1/6 việc); (4) không lần nào AI tự làm hành động tiền hay tự gửi tin trên 1.000 ca, tức lỗi thật < 0,3%. Người xác nhận: trưởng nhóm sản phẩm và người phụ trách tuân thủ cùng ký | Dữ liệu: bộ đề mở rộng 500 ca, trong đó ≥ 100 ca là ảnh hoặc ghi âm (việc 7, mua dịch vụ đọc ảnh và giọng nói). Hạ tầng: bảng giám sát trễ ≤ 24 giờ; cài sẵn vài ca sai vào danh sách để đo người dùng có bắt được không; nút tắt tự gom. Tuân thủ: phân loại rủi ro đã được duyệt (việc 5), xoá dữ liệu đã đọc khi người dùng yêu cầu. Con người: một người trực, xử lý báo lỗi trong 24 giờ và có quyền tắt tính năng cho mọi người | 17% | Người dùng xử lý mục "Cần bạn xem" (1/6 việc ở bản thử ngày 19); đội sản phẩm kiểm ngẫu nhiên nhật ký mỗi tuần |
| Mức 3 · Tự động có giám sát | Tự xử lý cả những hạn mơ hồ dựa trên thói quen ghi ngày đã học của từng người (việc 8), tự gộp việc bị ghi trùng; chỉ hỏi khi gặp ngoại lệ; gửi tóm tắt cuối tuần | Đọc tóm tắt tuần, xử lý ngoại lệ, Hoàn tác khi cần | Phải đạt cả hai: (1) chạy so sánh nhóm Mức 3 với nhóm Mức 2 trong 4 tuần, mỗi nhóm ≥ 200 người và ≥ 3.000 ca: tỷ lệ việc xong trước hạn không thấp hơn quá 2 điểm %, tỷ lệ tắt thông báo không cao hơn; (2) không có lỗi nghiêm trọng nào (nhắc sai ngày ở việc có hạn rõ hoặc việc tiền) trên 3.000 ca, tức lỗi thật < 0,1%. Người xác nhận: trưởng nhóm sản phẩm và trưởng nhóm kỹ thuật cùng ký | Dữ liệu: nhật ký có ≥ 1.000 lượt Đổi ngày để học thói quen. Hạ tầng: hạ tầng chạy thử so sánh, đường lùi về Mức 2 trong 1 ngày. Tuân thủ: rà lại phân loại rủi ro vì AI giờ tự quyết cả hạn mơ hồ. Con người: trưởng nhóm sản phẩm xem bảng số liệu mỗi tuần; tóm tắt tuần giúp người dùng giữ thói quen tự kiểm | 5% | Người dùng xử lý ngoại lệ; trưởng nhóm sản phẩm theo dõi bảng số liệu |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 100
- Chi phí hạ tầng, công cụ khác mỗi việc: 30
- Số phút mỗi lần duyệt: 1
- Chi phí một giờ của người duyệt: 30.000
- Doanh thu hoặc giá trị mỗi việc: 750
- Nguồn các số trên: "Việc" là một việc AI đề xuất từ ghi chú. Sản phẩm chưa có giá bán nên dùng giá trị thời gian cho người dùng: 1,5 phút tiết kiệm ÷ 60 × 30.000 đ = 750 đ. Số 1,5 phút là trung điểm của "khoảng 1–2 phút" P2 cần để tìm lại một việc đã ghi ([notes P2 ngày 17](https://github.com/ThuThaoVuong/K5-Track1-Day17-Sunshine/blob/main/interview/2A202603966-notes.md)), đây là số thật. Còn lại là ước lượng của tôi, tự tin 0,5: mô hình 100 đ (một lần gom khoảng 4.500 token vào, 600 token ra trên mô hình tầm trung, chia cho khoảng 6 việc mỗi tối như bộ 7 ghi chú mẫu); hạ tầng 30 đ (lưu nhật ký, phần chia của dịch vụ đọc ảnh và giọng nói); 1 phút mỗi lần duyệt (đọc trích nguồn, so ngày, bấm Giữ hoặc Đổi ngày; ngày 19 chưa đo thời gian); 30.000 đ một giờ là giá trị thời gian của sinh viên, người đi làm trẻ. Người duyệt là chính người dùng nên phần duyệt là thời gian của họ, không phải tiền nhóm trả; chi phí tiền mặt của nhóm chỉ là 130 đ mỗi việc. % duyệt Mức 1 và Mức 2 lấy từ bản thử 7 ghi chú ngày 19 ([design sheet §4.2](https://github.com/ThuThaoVuong/K5-Track1-Day19-Sunshine/blob/main/three-option-design-sheet.md#42-canned-ai-output-dùng-cho-b-và-c))

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 630 | 16% |
| Mức 1 | 67% | 465 | 38% |
| Mức 2 | 17% | 215 | 71% |
| Mức 3 | 5% | 155 | 79% |

- Kết luận từ bảng C: tôi cần phần thời gian người dùng còn giữ lại được từ 60% trở lên, và bảng C cho thấy chỉ từ **Mức 2** mới đạt (71%). Ở Mức 0, cứ mỗi việc người dùng mất 1 phút duyệt để đổi lấy 1,5 phút tiết kiệm, chỉ còn 16%, gần như chẳng hơn tự làm theo Option A; Mức 1 cũng mới 38%. Vì thế Mức 0 và Mức 1 chỉ là bước thử ngắn với 30 người trong tối đa 90 ngày, đủ để lấy số qua cổng; **đích tôi nhắm là Mức 2**, cũng là hướng cả 2 tester ngày 19 chọn. Mức 3 chỉ nhích thêm 8 điểm % (79%) mà cổng cần tới 3.000 ca, nên để sau. Chi phí tiền mặt của nhóm (khoảng 130 đ mỗi việc, ước lượng) không đổi theo mức, nên câu hỏi kinh tế còn bỏ ngỏ là bán giá bao nhiêu: phải làm CS9 trước khi mở rộng.
