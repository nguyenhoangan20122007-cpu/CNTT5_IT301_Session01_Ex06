Phân tích lỗi chia lô đơn hàng cho kho

Câu 1. Chia đôi và giữ số đơn nguyên

Trong Python, batch / 2 cho kết quả kiểu float ngay cả khi batch chia hết cho 2. Nửa lớn là (batch + 1) // 2 và nửa nhỏ là batch // 2. Với 625 đơn, hai nửa lần lượt có 313 và 312 đơn. Tổng 313 + 312 bằng 625 nên không mất đơn nào. Hàm chỉ cần theo dõi nửa lớn để biết khi nào tất cả các lô đã đạt sức chứa.

Câu 2. Chạy tay với 1.000 đơn và sức chứa 500

Lần kiểm tra | batch trước | batch >= 500 | batch sau
1 | 1.000 | Đúng | 500.0
2 | 500.0 | Đúng | 250.0
3 | 250.0 | Sai | Dừng ở 250.0

Ở lần kiểm tra thứ hai, lô 500 đơn đã vừa sức chứa nhưng điều kiện >= vẫn đúng nên vòng lặp chia thêm một lần. Đổi thành batch > capacity để dừng ngay khi lô còn 500 đơn. Kết quả sau khi sửa là (1, 500).

Câu 3. Vì sao sức chứa 0 làm vòng lặp không dừng

Bắt đầu với 100 đơn và giữ điều kiện cũ batch >= 0.

Lượt chia | batch nếu dùng / 2 | batch nếu dùng // 2
0 | 100 | 100
1 | 50.0 | 50
2 | 25.0 | 25
3 | 12.5 | 12
4 | 6.25 | 6
5 | 3.125 | 3
6 | 1.5625 | 1
7 | 0.78125 | 0

Cả hai phép chia đều giữ batch không âm nên batch >= 0 luôn đúng. Với //, batch về 0 rồi giữ nguyên. Với /, giá trị giảm dần và cuối cùng cũng làm tròn về 0.0 do giới hạn của số thực. Cần trả về None trước vòng lặp khi capacity <= 0. Với sức chứa là số nguyên dương, thân vòng lặp chỉ chạy khi batch >= 2 và phép chia làm tròn lên vẫn làm batch giảm.

Câu 4. Số lần chia đôi với sức chứa 500

Số đơn ban đầu | Số lần chia | Lô lớn nhất | Mức tăng số lần chia
1.000 | 1 | 500 | Mốc đầu
10.000 | 5 | 313 | 4
100.000 | 8 | 391 | 3
1.000.000 | 11 | 489 | 3

Mỗi lần n tăng gấp 10, số lần chia tăng thêm 3 hoặc 4 vì 2^3 = 8 và 2^4 = 16.

Câu 5. Độ phức tạp O(log n)

Sau k lần chia đôi, lô lớn nhất có kích thước bằng n / 2^k làm tròn lên. Khi n > capacity, cần tìm k nhỏ nhất sao cho 2^k >= n / capacity. Vì mỗi lượt làm một số phép tính cố định và giảm kích thước lô còn khoảng một nửa, thời gian trong trường hợp xấu nhất là O(log n). Nếu lô đã vừa sức chứa thì vòng lặp chạy 0 lượt. Đổi cơ số log chỉ nhân kết quả với một hằng số, nên Big-O không cần ghi cơ số.

Câu 6. Ước lượng với 8.000.000 đơn

Với sức chứa 500, ta có 8.000.000 / 500 = 16.000. Vì 2^13 = 8.192 < 16.000 và 2^14 = 16.384 >= 16.000, dự đoán cần 14 lần chia. Kích thước lô lớn nhất là 8.000.000 / 16.384 làm tròn lên, bằng 489 đơn.

Chạy split_batches(8000000, 500) trả về (14, 489), đúng với dự đoán.
