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

Bộ chỉ số B2C theo slide "Bộ chỉ số B2C" (deck Day 27, p31): 6 dòng đầu là đúng các chỉ số trên slide. Phần sau là các chỉ số deck nhắc ở p30 ("ba thứ Day 24 chưa bắt bạn tính") và các số Day 24 cần để tính ngưỡng. Đóng vai người vận hành Keeply: "số này nằm ở hệ thống nào". Chưa mở Khối 2.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| ★ Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa (đường giữ chân theo đợt) | Đo được hôm nay | Bảng sự kiện của app, gom theo tuần đăng ký; "còn" = có biên bản thật trong tuần |
| % người mới làm được một việc có ích ngay ngày đầu | Đo được hôm nay | Bảng sự kiện của app: `meeting_recorded` + `summary_created` trong 24 giờ sau `signup`, nối theo user_id |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Chưa đo được, làm được trong 2 tuần | Hoá đơn nhà cung cấp mô hình chỉ có tổng tiền. Cần gắn user_id vào mỗi lần gọi API rồi xếp hạng chi phí theo người. Hôm nay chỉ có số kế hoạch Khối 1: 85.000 ÷ 99.000 ≈ 0,86 |
| % người dùng thử chuyển sang trả tiền | Đo được hôm nay | Cổng thanh toán (giao dịch đầu tiên thành công) nối với bảng đăng ký theo user_id |
| Sau 12 tháng còn bao nhiêu người trả tiền | Chưa biết cách đo | App mới chạy 1 tháng, chưa đợt nào đi hết 12 tháng. Trước đó chỉ suy được từ tỷ lệ rời bỏ tháng, mà số đó cũng chưa có |
| LTV / CAC | Chưa biết cách đo | Cần đời khách thật và CAC thật. Hôm nay chỉ suy được từ giả định Khối 1, chưa phải số đo |
| Thời gian hoàn vốn CAC | Chưa đo được, làm được trong 2 tuần | Tính được ngay khi có CAC thực tế (UTM) và chi phí AI theo user_id (hai dòng dưới) |
| Tiền AI tiêu cho người không trả tiền (p30) | Chưa đo được, làm được trong 2 tuần | Như dòng nhóm dùng nặng, lọc theo gói miễn phí. Hôm nay chỉ có đơn giá kế hoạch 2.500đ/người/tháng (Khối 1) |
| Chi phí AI trung bình mỗi người trả tiền | Chưa đo được, làm được trong 2 tuần | Như trên; hôm nay chỉ có số kế hoạch 28.000đ (Khối 1) |
| CAC thực tế mỗi người trả tiền | Chưa đo được, làm được trong 2 tuần | Hôm nay chỉ có CAC kế hoạch (Khối 1: 420.000đ). Cần gắn UTM cho từng nhóm quảng cáo và nối chi tiêu Ads Manager với người trả tiền mới |
| Tỷ lệ rời bỏ người trả tiền (tháng) | Chưa đo được, làm được trong 2 tuần | Chờ hết chu kỳ gia hạn tháng đầu tiên rồi xuất báo cáo huỷ / thanh toán thất bại từ cổng thanh toán |
| Nhịp dùng tự nhiên (bao lâu khách tự cần ghi một cuộc họp) | Chưa biết cách đo | Đếm được số biên bản/tuần mỗi người, nhưng không biết người đó có bao nhiêu cuộc họp thật ngoài app: không có lịch của họ, nên không biết Keeply bắt được bao nhiêu phần nhịp đó |
