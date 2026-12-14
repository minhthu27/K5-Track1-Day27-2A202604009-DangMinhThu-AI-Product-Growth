# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

**Cách đặt ba mức, giữ một kiểu cho mọi ngưỡng TỰ TÍNH.** Mức đỏ đặt ở hai chỗ khác nhau, có chủ đích:

- Chỉ số **chi phí** (L3, O2, O3): đỏ ngay khi **phá mục tiêu hoàn vốn ≤ 6 tháng** của Khối 1. Lý do: đội kéo được các số này trong một tuần (giới hạn dùng, cắt quảng cáo), nên báo đỏ sớm là rẻ.
- Chỉ số **giữ chân và kết quả** (L2, G1, G2): xanh khi đạt mục tiêu LTV/CAC ≥ 3 hoặc hoàn vốn ≤ 6 tháng; **đỏ khi LTV/CAC < 1**, tức mỗi người mua bằng quảng cáo là lỗ. Lý do: L2 đo trên cả người miễn phí nên là proxy khắt khe hơn thực tế; G1, G2 là số kết quả, khi chúng đỏ thì các luật ở tầng trên đáng lẽ đã chạy rồi.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt ngày đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ tháng từ 14/12/2026, dự kiến có mốc ngày 13/02/2027 | Khối 1 không có số nào nối được kích hoạt với tiền, và tôi không có benchmark ngành có nguồn cho đúng định nghĩa "biên bản thật trong 24 giờ", nên đo hai chu kỳ rồi lấy mốc thay vì đoán |
| L2 | Độ dốc giữ chân sau W4 (đèn bật trước) | ≤ 1,3%/tuần | 1,3–4,2%/tuần | > 4,2%/tuần | TỰ TÍNH: xem phép tính L2 | 1,3%/tuần là mức rơi khớp với rời bỏ 5,6%/tháng (mục tiêu LTV/CAC ≥ 3); 4,2%/tuần khớp với rời bỏ 16,9%/tháng, mức mà LTV chỉ bằng CAC |
| L3 | Chi phí AI mỗi người trả tiền | ≤ 28.000đ | 28.001–29.000đ | > 29.000đ | TỰ TÍNH: xem phép tính L3 | Trên 29.000đ thì lãi gộp dưới 70.000đ và hoàn vốn CAC vượt 6 tháng; Khối 1 đang ở 28.000đ nên chỉ còn đệm 1.000đ |
| O1 | Đăng ký → trả tiền trong 30 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ tháng từ 14/12/2026, dự kiến có mốc ngày 13/02/2027 | Khối 1 cho CAC tính trên người trả tiền nhưng không cho chi phí mỗi lượt đăng ký, nên không suy ngược được tỷ lệ chuyển đổi tối thiểu; tác động của O1 lên tiền đã được bắt ở O3 |
| O2 | Chi phí AI gói miễn phí gánh trên mỗi người trả tiền | ≤ 500đ | 501–1.000đ | > 1.000đ | TỰ TÍNH: xem phép tính O2 | Phần đệm của hoàn vốn 6 tháng chỉ còn 1.000đ/người trả tiền/tháng; xanh dùng một nửa để chừa nửa kia cho L3 trôi lên |
| O3 | CAC quảng cáo thực tế mỗi người trả tiền | ≤ 420.000đ | 420.001–426.000đ | > 426.000đ | TỰ TÍNH: xem phép tính O3 | Với lãi gộp 71.000đ/tháng, CAC tối đa để hoàn vốn ≤ 6 tháng là 426.000đ; xanh giữ đúng mức kế hoạch của Khối 1 |
| G1 | Tỷ lệ rời bỏ người trả tiền (tháng) | ≤ 5,6%/tháng | 5,6–16,9%/tháng | > 16,9%/tháng | TỰ TÍNH: xem phép tính G1 | 5,6% là mức rời bỏ tối đa để LTV/CAC ≥ 3; trên 16,9% thì đời khách ngắn hơn thời gian hoàn vốn, mỗi khách lỗ |
| G2 | Hoàn vốn CAC (tháng) | ≤ 6 tháng | 6–17,7 tháng | > 17,7 tháng | TỰ TÍNH: xem phép tính G2 | 6 tháng là mục tiêu Khối 1; 17,7 tháng là đời khách ở mức rời bỏ mục tiêu, hoàn vốn lâu hơn thế thì khách rời trước khi trả xong CAC |

Không dùng nhãn NGÀNH: lúc đặt ngưỡng (commit 43ae6c9) tôi chưa có số benchmark trong deck khớp đúng định nghĩa của L1 và O1, nên theo đề, chuyển sang TỰ ĐO thay vì bịa. Phần đối chiếu với deck nằm ở mục cuối; phần đó viết sau khi đã tô màu và **không** dùng để tô màu.

## Phép tính TỰ TÍNH

Số gốc, tất cả từ Khối 1 bài A: giá 99.000đ/tháng · chi phí AI trung bình mỗi người trả tiền 28.000đ/tháng · 10% người trả tiền dùng nặng nhất 85.000đ/tháng · mỗi người miễn phí 2.500đ/tháng · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

Bước chung cho mọi phép tính:

- Lãi gộp mỗi người trả tiền = 99.000 − 28.000 = 71.000đ/tháng
- Hoàn vốn theo kế hoạch = 420.000 ÷ 71.000 ≈ 5,92 tháng: đạt mục tiêu ≤ 6 nhưng chỉ dư 0,08 tháng
- Lãi gộp tối thiểu để hoàn vốn ≤ 6 tháng = 420.000 ÷ 6 = 70.000đ → **phần đệm chỉ còn 71.000 − 70.000 = 1.000đ/người/tháng**

### G1

- LTV/CAC ≥ 3 → LTV ≥ 3 × 420.000 = 1.260.000đ
- Đời khách tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng
- Rời bỏ tối đa mỗi tháng = 1 ÷ 17,75 ≈ 5,63% → **Xanh ≤ 5,6%/tháng**
- LTV = CAC (hoà vốn) → đời khách = 420.000 ÷ 71.000 ≈ 5,92 tháng → rời bỏ = 1 ÷ 5,92 ≈ 16,9% → **Đỏ > 16,9%/tháng**

### L2

Quy mức rời bỏ tháng của G1 ra mức rơi mỗi tuần của đường giữ chân (1 tháng ≈ 52 ÷ 12 ≈ 4,33 tuần):

- Giữ lại mỗi tuần ở mục tiêu = (1 − 0,0563)^(12 ÷ 52) = 0,9437^0,2308 ≈ 0,9867 → rơi ≈ 1 − 0,9867 = 1,33%/tuần → **Xanh ≤ 1,3%/tuần**
- Giữ lại mỗi tuần ở hoà vốn = (1 − 0,169)^(12 ÷ 52) = 0,831^0,2308 ≈ 0,9582 → rơi ≈ 1 − 0,9582 = 4,18%/tuần → **Đỏ > 4,2%/tuần**
- Vì sao đo từ W4: trước W4 đường nào cũng rơi mạnh do người thử rồi bỏ; sau W4 độ dốc mới cho biết đường có phẳng ra không.
- Giới hạn của proxy: đợt gồm cả người miễn phí, thường rời nhanh hơn người trả tiền. Nên mức này khắt khe hơn thực tế; vì vậy đỏ đặt ở hoà vốn chứ không ở mục tiêu.

### L3

- Lãi gộp phải ≥ 70.000đ → chi phí AI tối đa = 99.000 − 70.000 = 29.000đ → **Đỏ > 29.000đ**
- Xanh = mức kế hoạch Khối 1: ≤ 28.000đ (hoàn vốn 420.000 ÷ 71.000 ≈ 5,92 tháng)
- Vì sao dải vàng hẹp: kiểm độ nhạy với người dùng nặng. Chi phí 90% người còn lại = (28.000 − 0,1 × 85.000) ÷ 0,9 = 19.500 ÷ 0,9 ≈ 21.667đ. Nếu nhóm nặng tăng từ 10% lên 12%: 0,12 × 85.000 + 0,88 × 21.667 = 10.200 + 19.067 ≈ 29.267đ > 29.000đ → đỏ. **Chỉ cần thêm 2 điểm % người dùng nặng là phá hoàn vốn 6 tháng**, nên phải xem hằng ngày.

### O2

- Chi phí AI gói miễn phí làm giảm lãi gộp mỗi người trả tiền đúng bằng O2; L3 đang ở 28.000đ nên O2 chỉ được dùng phần đệm 1.000đ → **Đỏ > 1.000đ**
- Quy ra số người miễn phí còn dùng trên mỗi người trả tiền: 1.000 ÷ 2.500 = 0,4 người
- Xanh dùng một nửa đệm: 1.000 ÷ 2 = 500đ (≈ 0,2 người miễn phí mỗi người trả tiền), nửa kia chừa cho L3 trôi
- Kiểm tổng khi cả ba chỉ số chi phí cùng xanh ở mép: lãi gộp = 99.000 − 28.000 − 500 = 70.500đ → hoàn vốn = 420.000 ÷ 70.500 ≈ 5,96 tháng ≤ 6 ✓
- Đọc ra một điều trước cả khi có số tháng đầu: **Khối 1 gần như không có chỗ cho gói miễn phí.** Muốn giữ gói miễn phí lớn thì phải coi chi phí đó là một phần CAC, và khi đó CAC thật đã vượt 420.000đ.

### O3

- CAC tối đa để hoàn vốn ≤ 6 tháng = 6 × 71.000 = 426.000đ → **Đỏ > 426.000đ**
- Xanh = mức kế hoạch: ≤ 420.000đ (hoàn vốn ≈ 5,92 tháng)
- O3 và L3, O2 dùng chung phần đệm: CAC 426.000đ chỉ ổn khi lãi gộp giữ đủ 71.000đ, tức L3 = 28.000đ và O2 = 0đ.

### G2

- Hoàn vốn = O3 ÷ (99.000 − L3 − O2); theo kế hoạch = 420.000 ÷ 71.000 ≈ 5,92 tháng → **Xanh ≤ 6 tháng** (mục tiêu Khối 1)
- Đời khách ở mức rời bỏ mục tiêu = 1 ÷ 0,0563 ≈ 17,75 tháng; hoàn vốn lâu hơn đời khách thì LTV < CAC → **Đỏ > 17,7 tháng** (làm tròn xuống cho chặt hơn)

## Đối chiếu benchmark NGÀNH trong deck (thêm 14/12/2026, sau khi đã tô màu)

Bảng ngưỡng ở trên giữ nguyên như bản đã commit trước khi mở Khối 2. Đổi ngưỡng sau khi đã thấy số tháng đầu là đặt lại đích sau khi bắn. Mục này chỉ dùng để kiểm xem ngưỡng của tôi có lệch xa ngành không, và để đổi ngưỡng ở chu kỳ sau.

| Chỉ số | Benchmark trong deck Day 27 | Đối chiếu | Dùng thế nào |
|---|---|---|---|
| O1 · Đăng ký → trả tiền | NGÀNH: RevenueCat, State of Subscription Apps 2026 (03/2026), trung vị app AI: dùng thử → trả tiền 8,5% (app không AI 5,6%); deck p31 đặt xanh > 8,5% · vàng 5–8,5% · đỏ < 5% · kiểm tra 14/12/2026 | Nếu dùng mức này, tháng đầu 5,1% sẽ là VÀNG, sát mép đỏ. Nhưng định nghĩa khác: RevenueCat đo từ lúc bắt đầu dùng thử, O1 đo từ lúc đăng ký | Dashboard giữ XÁM theo ngưỡng đã commit. Ngày 13/02/2027 khi có mốc TỰ ĐO, đặt ngưỡng O1 ghép hai nguồn: đỏ < 5% (NGÀNH), xanh theo mốc TỰ ĐO |
| L1 · Kích hoạt ngày đầu | Deck p31: "% người mới làm được một việc có ích ngay ngày đầu", xanh "cao hơn mốc 30%" / đỏ "thấp hơn mốc", deck ghi rõ dòng này là TỰ ĐO, không có chuẩn ngành · kiểm tra 14/12/2026 | Chính deck nói không có chuẩn ngành, nên giữ TỰ ĐO là đúng | Giữ TỰ ĐO, mốc 13/02/2027 |
| L2 · Độ dốc giữ chân sau W4 | Deck p27, p31: đèn bật trước của B2C là đường giữ chân "ngừng rơi từ D30" (xanh) / "tới D60 vẫn rơi" (đỏ); không phải số ngành, là tiêu chí hình dạng | Cùng hướng với ngưỡng TỰ TÍNH: đợt 3 rơi 19,4%/tuần từ W4 tới W6 là "vẫn rơi" theo cả hai cách | Giữ ngưỡng TỰ TÍNH vì nó cho mức rơi cụ thể |
| G1 · Rời bỏ tháng | NGÀNH: RevenueCat 03/2026, trung vị app AI còn 21,1% người trả gói năm sau 12 tháng (app không AI 30,7%) · kiểm tra 14/12/2026 | Quy ngưỡng của tôi ra 12 tháng: xanh 5,63%/tháng → 0,9437^12 ≈ 49,9% còn lại; đỏ 16,9%/tháng → 0,831^12 ≈ 10,8%. Trung vị ngành 21,1% nằm trong dải vàng. **Mục tiêu LTV/CAC ≥ 3 của Khối 1 đòi giữ chân gấp khoảng 2,4 lần trung vị app AI** (49,9 ÷ 21,1 ≈ 2,4) | Không so thẳng được (ngành đo gói năm, Keeply là gói tháng), nhưng đây là cảnh báo: G1 xanh rất khó đạt; mang ra cổng ngày 90 |
| G2 · Hoàn vốn CAC | Deck p31: kết quả B2C "LTV/CAC ≥ 3 lần · hoàn vốn < 12 tháng" | Khối 1 đặt ≤ 6 tháng, chặt hơn deck. Ước tính tháng đầu 12,3 tháng trượt cả mốc của deck | Giữ 6 tháng vì đó là mục tiêu công ty trong đề |
| Tiền AI nhóm dùng nặng ÷ doanh thu mỗi người (không có trên bảng) | Deck p31: xanh < 0,3 · vàng 0,3–0,6 · đỏ > 0,6 (TỰ TÍNH, không phải ngành) | Ngay Khối 1 đã là 85.000 ÷ 99.000 ≈ 0,86 → đỏ theo mức của deck. L3 là trung bình nên che mất nhóm này | Ghi nhận thiếu sót: bản dashboard sau thay O1 bằng chỉ số này (giữ tối đa 8). Hiện Luật 3 đã nhắm vào tài khoản vượt 71.000đ/tháng |
