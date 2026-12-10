# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Đề xuất **Thử nghiệm nhỏ** ChấmNhanh với 10 trung tâm trong 6 tháng, giá 3.900.000 đồng/tháng cho 600 bài (vượt 5.500 đồng/bài), vì kịch bản cơ sở có NPV 24 tháng +3.513 triệu nhưng kịch bản xấu hết tiền ở tháng 17.

- Dùng mô hình đắt (Sonnet) mà biên gộp vẫn 75,1%: tiền gọi AI chỉ 769 đ trong khi khách trả bình quân khoảng 6.500 đ/bài.
- Sau khi chia 20% cho đối tác, biên còn 55,1% (mức "ổn"); đối tác đòi tối đa 39,3% thì NPV cơ sở về 0.


## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 1.619 đ | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,9% | Sheet 4, C7 |
| LTV ÷ CAC | 11,4 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,9 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 1,9 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 4,7 tháng | Sheet 4, D12 |
| NPV 24 tháng | 3.513,1 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −3.233,8 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 17 | Sheet 5, D47 |

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất: doanh thu bình quân giảm.** Giảm 20% làm NPV mất 2.906 triệu, vì 55,1% doanh thu đến từ 25% trung tâm lớn; nếu nhóm này bỏ đi, NPV còn −58 triệu.
- **Luật xử lý:** NẾU doanh thu bình quân mỗi trung tâm dưới 3.950.400 đồng/tháng TRONG 2 tháng liên tiếp (trên ít nhất 10 trung tâm) THÌ gọi từng trung tâm lớn hỏi lý do và rà lại giá gói lớn với đối tác, KHÔNG THÌ không hạ phí vượt dưới giá sàn 4.858 đồng/bài và không nhận tăng tỷ lệ chia.
- **Mức theo dõi hằng tuần:** biên gộp ≥ 44,7%, CAC ≤ 16,45 triệu, khách mới tháng đầu ≥ 5,3 trung tâm, chi phí cố định ≤ 330,3 triệu/tháng, tỷ lệ chia đối tác ≤ 39,3%.


## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
