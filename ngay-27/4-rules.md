# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

Phản xạ sai của B2C mà các vế KHÔNG THÌ phải chặn: **đổ thêm quảng cáo** khi số xấu, và anh em của nó: giảm giá, tăng giá đại trà. Ngưỡng lấy từ [3-thresholds.md](3-thresholds.md) đã commit.

## Luật 1 · L2 · đèn bật trước ⏹
- NẾU: L2 (độ dốc giữ chân sau W4) > 4,2%/tuần ở đợt đăng ký mới nhất
- TRONG: 2 tuần liên tiếp của cùng một đợt (W4→W5 và W5→W6 đều rơi quá 4,2%)
- THÌ: Dừng các nhóm quảng cáo đã mang về đợt đó (lọc theo UTM) ngay sáng thứ Hai, đưa ngân sách tuần của chúng về 0; trong tuần đó gọi cho 10 người của đợt đã thôi ghi họp ở W2–W4 để hỏi họ bỏ vì sao.
- KHÔNG THÌ: Không tăng ngân sách quảng cáo hay mở kênh quảng cáo mới để bù số đăng ký bị hụt; không gộp đợt này với đợt cũ để báo cáo một đường giữ chân "đẹp" hơn.

## Luật 2 · O2 ⏹
- NẾU: O2 (chi phí AI gói miễn phí gánh trên mỗi người trả tiền) > 1.000đ/tháng
- TRONG: 2 lần chốt tuần liên tiếp
- VÀ: có ít nhất 300 người trả tiền (mẫu số nhỏ hơn thì O2 nhảy theo vài người)
- THÌ: Giới hạn gói miễn phí cho tài khoản mới từ 3 xuống 1 cuộc họp/tháng từ thứ Hai; dừng xử lý biên bản cho tài khoản miễn phí không đăng nhập 30 ngày (dữ liệu vẫn giữ, đăng nhập lại thì bật lại).
- KHÔNG THÌ: Không đổ thêm quảng cáo để có thêm người trả tiền cho tỷ lệ "loãng" ra; không tăng giá gói 99.000đ của người đang trả tiền để bù chi phí người miễn phí.

## Luật 3 · L3
- NẾU: L3 (chi phí AI mỗi người trả tiền) > 29.000đ/tháng
- TRONG: 7 ngày liên tiếp
- VÀ: có ít nhất 300 người trả tiền
- THÌ: Giới hạn nút "tóm tắt lại" còn 2 lần mỗi biên bản; chuyển tài khoản có chi phí AI trong tháng vượt 71.000đ (bằng lãi gộp kế hoạch của một người) sang mô hình tóm tắt rẻ hơn tới hết kỳ, báo trước trong app.
- KHÔNG THÌ: Không tăng giá cho toàn bộ người trả tiền; không cắt tính năng của 90% người dùng thường vì chi phí của 10% dùng nặng.

## Luật 4 · O3 ⏹
- NẾU: O3 (CAC quảng cáo thực tế) > 426.000đ
- TRONG: 2 tuần liên tiếp (mỗi tuần là một cửa sổ trượt 4 tuần)
- VÀ: có ít nhất 50 người trả tiền mới từ quảng cáo trong cửa sổ
- THÌ: Cắt các nhóm quảng cáo có CAC riêng > 426.000đ ngay thứ Hai; giữ tổng ngân sách quảng cáo không tăng trong 4 tuần sau đó.
- KHÔNG THÌ: Không giảm giá gói tháng hay tặng tháng đầu để kéo tỷ lệ trả tiền (lãi gộp giảm làm hoàn vốn xấu thêm); không dồn tiền vừa cắt sang một kênh quảng cáo mới chưa có số CAC.

## Luật 5 · G1
- NẾU: G1 (rời bỏ người trả tiền) > 5,6%/tháng
- TRONG: 2 tháng liên tiếp
- VÀ: có ít nhất 300 người trả tiền ngày đầu tháng
- THÌ: Gọi cho 20 người vừa huỷ trong tuần đầu tháng; khoá roadmap 2 tuần để sửa đúng lý do huỷ được nêu nhiều nhất.
- KHÔNG THÌ: Không tung mã giảm giá giữ chân hàng loạt cho người bấm huỷ; không chạy thêm quảng cáo để lấp số người rời.

## Guardrail

- Khi đẩy L1 (kích hoạt ngày đầu) hoặc O1 (đăng ký → trả tiền) bằng màn hướng dẫn mới, khuyến mãi hay chiến dịch, L2 của đợt đó không được vượt 4,2%/tuần; vượt thì thay đổi đó không tính là thắng, dù L1 hay O1 tăng.
- Khi siết gói miễn phí theo Luật 2 để kéo O2 xuống, O3 không được vượt 426.000đ; vượt thì chỉ là đổi chi phí AI lấy chi phí quảng cáo, không tính là thắng.
