# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Phần A · ba báo cáo | Claude Code (Opus 5.5) đề xuất cách ghi theo kỳ cho 11 giao dịch và điền số vào sheet A | Đọc lại từng giao dịch, đối chiếu khoản trả trước 240 triệu, phải thu 90 triệu, phải trả 35 triệu | Mọi ô tự kiểm cột G báo Đạt; tự tính tay tiền tháng 2 (80 vào, 168 ra) cho câu 1 |
| NV1–NV3 · nhập số Đề bài 2 | Claude Code chép số của Đề bài 2 vào sheet 1, 2, 3 và ghi nguồn "Đề bài 2" | Chọn Đề bài 2 cùng nhóm; soát đơn vị (đồng, %, USD / 1 triệu token) | Chạy `tom_tat.py`: chi phí 1.619 đồng/bài, giá vượt 5.500 ≥ giá sàn 4.858; giữ cảnh báo 55,1% doanh thu từ trung tâm lớn thay vì sửa giá |
| NV4 · 5 câu quyết định | Claude Code soạn bản nháp 5 câu và luật xử lý từ số trong file | Chọn quyết định Thử nghiệm nhỏ vì kịch bản xấu hết tiền tháng 17 | Đối chiếu từng số với sheet 4, 5 (NPV, LTV ÷ CAC, mức cảnh báo dòng 72–77); rút gọn câu 2 và thêm trần chia đối tác 39,3% |
| NV5 · 3 slide | Claude Code soạn 3 slide theo khuôn kết luận → bằng chứng → rủi ro | Kiểm câu đầu có quyết định, giá, lý do | Chạy `kiem_nop_bai.py` để đối chiếu số Slide 2 với file |
