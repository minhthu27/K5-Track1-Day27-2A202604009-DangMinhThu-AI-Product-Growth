# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude (Claude Code trong VS Code). AI soạn bản nháp cho cả 5 trạm theo yêu cầu của tôi; tôi đọc lại, quyết giữ hay sửa, rồi nộp.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài (A · Keeply thay vì C hay B) | AI đề xuất, tôi quyết | AI cân nhắc bài C trước. Từ chối C: Khối 1 bài C chỉ suy được ngưỡng cho chi phí AI/phút và lãi gộp sau chia, các chỉ số đối tác phải để TỰ ĐO. Bài A suy được 6 ngưỡng từ Khối 1 (giá, chi phí AI, CAC, LTV/CAC, hoàn vốn) |
| Bảng bộ chỉ số B2C (Trạm 1) | AI soạn | Repo không chép slide "Bộ chỉ số B2C / B2B / B2B2C", nên AI lập danh sách theo thuật ngữ ở docs/01. Còn phải đối chiếu với slide trên LMS và thêm chỉ số còn thiếu |
| Chọn 8 chỉ số, phân tầng, cột `predicts` (Trạm 2) | AI soạn, tự soi theo prompt Trạm 2 | Từ chối gộp chi phí AI của người miễn phí vào L3: hai nguyên nhân cần hai hành động khác nhau (Luật 2 siết gói miễn phí, Luật 3 giới hạn người dùng nặng), nên tách thành L3 và O2. Từ chối đưa LTV/CAC lên bảng: chưa đo được (chưa có đời khách thật) và G1, G2 đã đủ 2 chỉ số kết quả |
| Phép tính TỰ TÍNH (Trạm 3) | AI tính | Tính lại từng bước bằng Python: lãi gộp 71.000đ, hoàn vốn 5,92 tháng, rời bỏ tối đa 5,63%/tháng, 1,33%/tuần, hoà vốn 16,9%/tháng = 4,18%/tuần, chi phí AI 29.267đ khi người dùng nặng lên 12%, CAC tối đa 426.000đ. Đều khớp |
| Nhãn NGÀNH | AI đề xuất bỏ, tôi đồng ý | Không có số benchmark trong deck khớp đúng định nghĩa L1, O1, nên không bịa. Hai chỉ số này chuyển sang TỰ ĐO, có ngày bắt đầu đo và ngày có mốc |
| Đặt mức đỏ | AI đề xuất, tôi quyết | Bỏ phương án "mọi ngưỡng đỏ ngay ở mục tiêu". Giữ hai kiểu, có ghi lý do ở đầu 3-thresholds.md: chỉ số chi phí đỏ ở mục tiêu hoàn vốn, chỉ số giữ chân và kết quả đỏ ở điểm hoà vốn LTV/CAC = 1, vì L2 là proxy tính cả người miễn phí |
| Red-team 5 luật (Trạm 4) | AI tự phản biện theo prompt Trạm 4 | Báo động nhầm ở Luật 1 (đợt nhỏ thì số nhiễu): giữ luật, bắt điều kiện 2 tuần liên tiếp trong cùng đợt. Lách Luật 2 bằng cách nới định nghĩa "người miễn phí có dùng": khoá định nghĩa là tạo ≥ 1 biên bản trong 30 ngày. Luật 3: chọn trần 71.000đ (bằng lãi gộp kế hoạch), không chọn một số tròn |
| Thấy Khối 2 sớm | Khai thật | Lúc đọc tài liệu, AI đọc cả docs/08 (Khối 2) trước khi commit ngưỡng. Ngưỡng TỰ TÍNH là công thức từ Khối 1 (mục tiêu và điểm hoà vốn), không chỉnh theo Khối 2. Commit ngưỡng 43ae6c9 nằm trước commit tô màu dashboard |
| Tô màu dashboard, chọn luật chạy đầu tiên (Trạm 5) | AI tính, tôi đọc lại | Tô theo đúng ngưỡng ở commit 43ae6c9. Kiểm L2 đợt 3: 1 − (13 ÷ 20)^0,5 ≈ 19,4%/tuần. Kiểm O2: 9.000 × 2.500 ÷ 610 ≈ 36.885đ. Kiểm G2 ước tính: 420.000 ÷ 34.115 ≈ 12,3 tháng. Luật 2 không được ghi là chạy trước vì mới có 1 lần chốt, chưa đủ khung 2 tuần |
| Tự kiểm hình thức | Script | `scripts/kiem_nop_bai.py` sau mỗi trạm, sửa hết dòng ✗ |
