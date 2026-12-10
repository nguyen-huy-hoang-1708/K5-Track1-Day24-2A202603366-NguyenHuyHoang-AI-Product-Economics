# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất **Thử nghiệm nhỏ 6 tháng với 10 trung tâm** qua đối tác, giá **3,9 triệu đồng/tháng gồm 600 bài, vượt hạn mức 5.500 đồng/bài**, vì kịch bản cơ sở có NPV 24 tháng +3.513 triệu nhưng kịch bản xấu NPV −3.234 triệu và hết tiền ở tháng 17.

- Sản phẩm: ChấmNhanh (Đề bài 2), chấm 1 bài viết tiếng Anh 250–300 từ theo 4 tiêu chí kèm nhận xét.
- Khách chấp nhận giá: trung tâm lớn trả 57,4% chi phí giáo viên chấm bài (trong vùng 50–70%), trung tâm nhỏ chỉ 15,6%.
- Mở rộng sau 6 tháng chỉ khi doanh thu bình quân giữ trên 5,2 triệu/trung tâm và churn dưới 4,5%/tháng; có ít nhất 3 trung tâm lớn trong nhóm thử.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.619 đồng/bài | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,9% | Sheet 4, C7 |
| LTV ÷ CAC | 11,4 | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,9 | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 1,9 | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 4,7 | Sheet 4, D12 |
| NPV 24 tháng | 3.513,1 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -3.233,8 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 17 | Sheet 5, D47 |

Đọc thêm: chi phí 1.619 đồng/bài gồm 769 đồng gọi AI, 600 đồng giáo viên kiểm tra 10% số bài, 250 đồng hạ tầng và đánh giá; giá bình quân khoảng 6.500 đồng/bài nên mô hình đắt vẫn cho biên cao. LTV tính trên lợi nhuận gộp 3,59 triệu/khách/tháng (cơ sở) và 2,22 triệu (xấu), không tính trên doanh thu. Biên sau chia 20% cho đối tác là 55,1%.

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất: doanh thu bình quân giảm** (sheet 5, B66). Giảm 20% làm NPV mất 2.906 triệu, còn 607 triệu. Dễ xảy ra vì 55,1% doanh thu đến từ 25% trung tâm lớn; nếu họ rời đi và thay bằng trung tâm nhỏ, NPV còn −58 triệu.
- **Luật xử lý:** NẾU doanh thu bình quân dưới 3,95 triệu/trung tâm/tháng TRONG 2 tháng liên tiếp trên ít nhất 8 trung tâm thử nghiệm, THÌ dừng ký trung tâm mới và phỏng vấn lại trung tâm lớn để thiết kế lại hạn mức. KHÔNG THÌ không hạ phí vượt dưới giá sàn 4.858 đồng và không bán gói không giới hạn.
- **Mức cảnh báo theo dõi:** CAC tối đa 16,45 triệu; chi phí cố định tối đa 330 triệu/tháng; tỷ lệ chia đối tác tối đa 39,3%; khách mới tháng đầu tối thiểu 6 trung tâm.
- **Kịch bản xấu:** nếu tháng 6 số đo đi theo kịch bản xấu, cắt chi phí cố định từ 160 xuống 130 triệu (hoãn tuyển 1 người) và tạm dừng tiếp thị chung với đối tác trước tháng 17.

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
