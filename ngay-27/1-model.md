# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Một cá nhân, chính người cài app, tự bấm thanh toán gói tháng 99.000đ. Không có doanh nghiệp hay đối tác nào trả thay, cũng không chia doanh thu với ai.
- Ai dùng: Cũng chính người đó: họ bật Keeply trong cuộc họp của mình và đọc biên bản. Người trả tiền và người dùng là một. Ngoài ra có người dùng gói miễn phí (3 cuộc họp/tháng), họ dùng nhưng không trả tiền.
- Chạm người dùng cuối: Không có trung gian. Người dùng tự tải app, tự tạo tài khoản; tài khoản, dữ liệu cuộc họp và thương hiệu Keeply nằm ngay trước mặt họ. Họ đến với Keeply qua quảng cáo trả tiền (CAC 420.000đ ở Khối 1), không qua công ty hay nền tảng nào.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến thẳng từ từng cá nhân tự trả 99.000đ/tháng, người dùng hằng ngày chính là người trả tiền đó, và chúng tôi chạm họ trực tiếp qua app và tài khoản Keeply, mua họ bằng quảng cáo, không qua bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Bộ chỉ số B2C. Đóng vai người vận hành Keeply: "số này nằm ở hệ thống nào". Chưa mở Khối 2.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt (làm xong việc thật đầu tiên) | Đo được hôm nay | Bảng sự kiện của app: sự kiện `meeting_recorded` + `summary_created`, nối với `signup` theo user_id |
| Đường giữ chân theo đợt (W1…W8) | Đo được hôm nay | Bảng sự kiện của app, gom theo tuần đăng ký; "còn" = có biên bản thật trong tuần |
| Nhịp dùng tự nhiên (bao lâu khách tự cần ghi một cuộc họp) | Chưa biết cách đo | Đếm được số biên bản/tuần mỗi người, nhưng không biết người đó có bao nhiêu cuộc họp thật ngoài app: không có lịch của họ, nên không biết Keeply bắt được bao nhiêu phần nhịp đó |
| Dùng thử → trả tiền | Đo được hôm nay | Cổng thanh toán (giao dịch đầu tiên thành công) nối với bảng đăng ký theo user_id |
| Tỷ lệ rời bỏ người trả tiền (tháng) | Chưa đo được, làm được trong 2 tuần | Cần chờ hết chu kỳ gia hạn tháng đầu tiên rồi xuất báo cáo huỷ / thanh toán thất bại từ cổng thanh toán |
| CAC thực tế mỗi người trả tiền | Chưa đo được, làm được trong 2 tuần | Hôm nay chỉ có CAC kế hoạch (Khối 1: 420.000đ). Cần gắn UTM cho từng nhóm quảng cáo và nối chi tiêu Ads Manager với người trả tiền mới |
| Hoàn vốn CAC (tháng) | Chưa đo được, làm được trong 2 tuần | Tính được ngay khi có CAC thực tế và chi phí AI mỗi người trả tiền (hai dòng ở trên và dưới) |
| LTV và LTV/CAC | Chưa biết cách đo | Cần đời khách thật; app mới có 1 tháng, chưa ai đi hết vòng đời. Hôm nay chỉ suy được từ giả định Khối 1, chưa phải số đo |
| Doanh thu trung bình mỗi người trả tiền (ARPU) | Đo được hôm nay | Cổng thanh toán: doanh thu tháng ÷ số người trả tiền (có trừ hoàn tiền và mã giảm giá) |
| Chi phí AI mỗi người trả tiền | Chưa đo được, làm được trong 2 tuần | Hoá đơn nhà cung cấp mô hình chỉ có tổng tiền. Cần gắn user_id và gói (miễn phí / trả tiền) vào mỗi lần gọi API rồi xuất theo ngày |
| Chi phí AI của người dùng nặng (10% dùng nhiều nhất) | Chưa đo được, làm được trong 2 tuần | Như dòng trên; sau khi gắn user_id thì xếp hạng chi phí theo người |
| Chi phí AI của người dùng miễn phí | Chưa đo được, làm được trong 2 tuần | Như dòng trên, lọc theo gói miễn phí. Hôm nay chỉ có đơn giá kế hoạch 2.500đ/người/tháng (Khối 1) |
| Lãi gộp mỗi người trả tiền | Chưa đo được, làm được trong 2 tuần | Doanh thu từ cổng thanh toán trừ chi phí AI đã gắn user_id |
| Giới thiệu, lan truyền (người dự họp nhận biên bản rồi đăng ký) | Chưa biết cách đo | Biên bản gửi đi chưa có link theo dõi; không biết người đăng ký mới có đến từ một biên bản được chia sẻ hay không |
