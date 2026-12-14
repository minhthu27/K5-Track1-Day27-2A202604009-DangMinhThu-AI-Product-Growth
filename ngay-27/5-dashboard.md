# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L2 · Độ dốc giữ chân sau W4 · hiện 19,4%/tuần (đợt 3: W4 20% → W6 13%) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt ngày đầu | 34% (4.080 ÷ 12.000); chưa có mốc để so | chưa có mốc | TỰ ĐO, mốc 13/02/2027 | O1, L2 | XÁM |
| BÁO SỚM | L2 | Độ dốc giữ chân sau W4 | Đợt 3: 1 − (13 ÷ 20)^(1/2) ≈ 19,4%/tuần. (Đợt 1: 1,8%, đợt 2: 2,0%, cả hai VÀNG) | ≤ 1,3 / 1,3–4,2 / > 4,2 %/tuần | TỰ TÍNH | G1 · 4–8 tuần | ĐỎ |
| BÁO SỚM | L3 | Chi phí AI mỗi người trả tiền | Khối 2 không có; kế hoạch Khối 1 là 28.000đ | ≤ 28.000 / –29.000 / > 29.000đ | TỰ TÍNH | G2 · 4 tuần | XÁM |
| VẬN HÀNH | O1 | Đăng ký → trả tiền trong 30 ngày | 5,1%; chưa có mốc để so | chưa có mốc | TỰ ĐO, mốc 13/02/2027 | O3, G2 | XÁM |
| VẬN HÀNH | O2 | Chi phí AI gói miễn phí gánh trên mỗi người trả tiền | 9.000 × 2.500 ÷ 610 ≈ 36.885đ (14,75 người miễn phí / 1 người trả tiền) | ≤ 500 / –1.000 / > 1.000đ | TỰ TÍNH | G2 · 4 tuần | ĐỎ |
| VẬN HÀNH | O3 | CAC quảng cáo thực tế | Khối 2 không có chi tiêu quảng cáo | ≤ 420.000 / –426.000 / > 426.000đ | TỰ TÍNH | G2 · 4 tuần | XÁM |
| KẾT QUẢ | G1 | Rời bỏ người trả tiền (tháng) | Chưa hết kỳ gia hạn đầu tiên | ≤ 5,6 / –16,9 / > 16,9 %/tháng | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn CAC | Ước tính: 420.000 ÷ (99.000 − 28.000 − 36.885) = 420.000 ÷ 34.115 ≈ 12,3 tháng | ≤ 6 / 6–17,7 / > 17,7 tháng | TỰ TÍNH | — | VÀNG |

G2 là ước tính: CAC và L3 còn là số kế hoạch Khối 1, chỉ O2 là số tháng đầu. O2 giả định cả 9.000 người miễn phí đều có dùng trong 30 ngày (tháng đầu nên hợp lý, sẽ thay bằng số đo khi có log gắn user_id).

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L2 > 4,2%/tuần ở đợt mới nhất TRONG 2 tuần liên tiếp của cùng đợt THÌ dừng nhóm quảng cáo đã mang về đợt đó từ thứ Hai, gọi 10 người đã bỏ KHÔNG THÌ không tăng ngân sách hay mở kênh quảng cáo mới để bù số đăng ký.
2. ⏹ NẾU O2 > 1.000đ TRONG 2 lần chốt tuần liên tiếp VÀ ≥ 300 người trả tiền THÌ giới hạn gói miễn phí còn 1 cuộc họp/tháng, dừng xử lý cho tài khoản miễn phí bỏ 30 ngày KHÔNG THÌ không đổ thêm quảng cáo cho tỷ lệ "loãng" ra, không tăng giá gói trả tiền.
3. NẾU L3 > 29.000đ TRONG 7 ngày liên tiếp VÀ ≥ 300 người trả tiền THÌ giới hạn "tóm tắt lại" còn 2 lần, chuyển tài khoản vượt 71.000đ sang mô hình rẻ hơn KHÔNG THÌ không tăng giá đại trà, không cắt tính năng của 90% người dùng thường.
4. ⏹ NẾU O3 > 426.000đ TRONG 2 tuần liên tiếp VÀ ≥ 50 người trả tiền mới từ quảng cáo THÌ cắt nhóm quảng cáo có CAC > 426.000đ, giữ tổng ngân sách KHÔNG THÌ không giảm giá hay tặng tháng đầu, không dồn tiền sang kênh mới chưa có số.
5. NẾU G1 > 5,6%/tháng TRONG 2 tháng liên tiếp VÀ ≥ 300 người trả tiền THÌ gọi 20 người vừa huỷ, khoá roadmap 2 tuần cho lý do huỷ số 1 KHÔNG THÌ không tung mã giảm giá giữ chân hàng loạt, không chạy quảng cáo bù người rời.

- GUARDRAIL: Đẩy L1 hoặc O1 lên mà L2 của đợt đó vượt 4,2%/tuần thì không tính là thắng; siết gói miễn phí (Luật 2) mà O3 vượt 426.000đ thì không tính là thắng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, vì L2 của đợt 3 (sau chiến dịch quảng cáo lớn) rơi 20% từ W4 sang W5 (20 → 16) rồi 18,75% từ W5 sang W6 (16 → 13), hai tuần liên tiếp vượt 4,2%/tuần. Luật 2 chưa chạy: O2 = 36.885đ vượt xa 1.000đ và có 610 ≥ 300 người trả tiền, nhưng Khối 2 mới cho một lần chốt; sớm nhất là lần chốt ngày 21/12/2026 nếu O2 vẫn > 1.000đ.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L3 · Chi phí AI mỗi người trả tiền, đo thật lần đầu (cổng học: thay giả định 28.000đ bằng số đo) | ≤ 29.000đ, tính từ hoá đơn đã gắn user_id cho ≥ 95% chi phí | File `chi-phi-ai-theo-user-2026-12.csv` xuất từ hoá đơn nhà cung cấp mô hình tháng 12, có cột user_id và gói | FIX: bật Luật 3 (giới hạn tóm tắt lại, mô hình rẻ cho tài khoản > 71.000đ), đo lại ở lần chốt tháng sau; không FIX lần hai cho L3 |
| Ngày 60 | O2 · Chi phí AI gói miễn phí gánh trên mỗi người trả tiền | ≤ 1.000đ ở 2 lần chốt tuần cuối, sau khi Luật 2 đã chạy | Bảng chốt tuần O2 xuất từ log gọi API đã gắn gói (`o2-chot-tuan-2027-02.csv`) | PIVOT: bỏ gói miễn phí, thay bằng dùng thử 7 ngày cần thẻ thanh toán |
| Ngày 90 | L2 · Độ dốc giữ chân sau W4 | ≤ 4,2%/tuần ở cả 2 đợt đăng ký gần nhất đã có W6 | Bảng đường giữ chân theo tuần xuất từ bảng sự kiện (`cohort-2027-03.csv`) | KILL kênh quảng cáo trả tiền: dừng 100% ngân sách quảng cáo, chỉ tăng trưởng qua giới thiệu và tự nhiên |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 hoàn vốn G2 tính bằng số đo thật (CAC từ UTM, L3 từ hoá đơn, O2 từ log) vẫn > 17,7 tháng, tức mỗi người trả tiền mua bằng quảng cáo đều lỗ, thì dừng Keeply bản B2C: ngừng nhận đăng ký mới và giữ người đang trả tiền tới hết kỳ.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Kích hoạt ngày đầu | TỰ ĐO chưa có mốc: đo chu kỳ 2 theo đúng định nghĩa (ghi âm ≥ 10 phút, bỏ biên bản mẫu). Khối 2 đếm "ghi xong một biên bản ngay ngày đầu", chưa rõ đã bỏ biên bản mẫu và ghi âm dưới 10 phút chưa, nên phải lọc lại rồi mới dùng 34% làm chu kỳ 1 | 13/02/2027 |
| O1 · Đăng ký → trả tiền trong 30 ngày | TỰ ĐO chưa có mốc: cần đợt thứ hai đủ 30 ngày, trừ giao dịch hoàn tiền trong 7 ngày | 13/02/2027 |
| L3 · Chi phí AI mỗi người trả tiền | Gắn user_id và gói vào mỗi lần gọi API chép lời, tóm tắt; xuất chi phí theo ngày | 28/12/2026 (số tuần đầu); 13/01/2027 (cả tháng, cổng ngày 30) |
| O3 · CAC quảng cáo thực tế | Gắn UTM cho từng nhóm quảng cáo, nối chi tiêu Ads Manager với giao dịch trả tiền đầu tiên | 28/12/2026 gắn xong; 25/01/2027 đủ cửa sổ 4 tuần |
| G1 · Rời bỏ người trả tiền | Chờ hết kỳ gia hạn đầu tiên, xuất báo cáo huỷ và thanh toán thất bại quá 7 ngày từ cổng thanh toán | 14/01/2027 |
| Phí cổng thanh toán, kho ứng dụng (không có trong Khối 1) | Xuất phí thực tháng 12 từ cổng thanh toán; nếu đáng kể thì trừ vào lãi gộp ở G2 và tính lại các ngưỡng TỰ TÍNH ở lần họp cổng | 21/12/2026 |
