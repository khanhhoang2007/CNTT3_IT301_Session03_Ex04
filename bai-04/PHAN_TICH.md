# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

| Tầng | balance   | Gọi tiếp          | Giá trị trả về |
| ---- | --------- | ----------------- | -------------- |
| 1    | 1.000.000 | không, gọi tầng 2 |

|(chưa kịp trả) |
| 2 | 1.800.000 |không, gọi tầng 3

|(chưa kịp trả) |
| 3 | 2.600.000 |không, gọi tầng 4

|(chưa kịp trả) |
| 4 | 3.400.000 |không, gọi tầng 5

|lỗi khi tính None + 1 |
| 5 | 4.200.000 |không, gọi tầng 6

|none |
| 6 | 5.000.000 |bằng |5 |

Tầng trả về None và lý do; vì sao lỗi là TypeError:
Tầng 6 trả về 0 đúng. Tầng 5 nhận được 0, tính 0 + 1 nhưng quên chữ return, nên kết quả bị bỏ đi và hàm tự trả về None (Python mặc định trả None khi hàm không có return). Lên tầng 4, nó tính None + 1, mà Python không cộng được None với số nên báo TypeError.

Sửa: thêm return vào dòng đệ quy: return months_to_goal(balance + monthly, goal, monthly) + 1.

## 2. Điều kiện balance == goal và cơ sở đúng

Số dư sẽ đi qua 0, 300.000, 600.000, 900.000, 1.200.000, 1.500.000... Nó nhảy qua mốc 1.000.000 luôn chứ không bao giờ bằng đúng 1.000.000. Vậy điều kiện balance == goal không bao giờ đúng, hàm cứ gọi mãi cho tới khi hết giới hạn tầng thì báo RecursionError.

Sửa cơ sở thành balance >= goal (đủ hoặc dư thì dừng). Lúc đó ví dụ này ra 4 tháng.

## 3. Góp 0đ: kiểm tra cần thêm

Mỗi lần gọi lại, balance + 0 vẫn là số dư cũ, nên lời gọi không tiến gần về cơ sở chút nào, gọi mãi rồi RecursionError.

Cần kiểm tra if monthly <= 0: return None, đặt trước dòng gọi đệ quy. Mình đặt nó sau phần kiểm tra balance >= goal, vì nếu người ta đã đủ tiền rồi thì trả 0 tháng mới hợp lý, không cần nhắc tăng tiền góp.

Sau 3 lần sửa, bản đệ quy sẽ là:

python
def months_to_goal(balance, goal, monthly):
if balance >= goal:
return 0
if monthly <= 0:
return None
return months_to_goal(balance + monthly, goal, monthly) + 1

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError

100.000.000 / 50.000 = 2.000 tháng, nghĩa là cần khoảng 2.001 tầng (2.000 lần gọi đệ quy cộng 1 tầng cuối chạm cơ sở). Python chỉ cho khoảng 1.000 tầng, nên dù code đã đúng logic vẫn bị RecursionError. Lỗi lúc này không phải do sai logic mà do đệ quy quá sâu.

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

Bản vòng lặp chính là code trong file tiet_kiem.py: thay vì gọi lại hàm, mình dùng while cộng dần số dư và đếm số tháng.

Về bộ nhớ phụ với n tháng: cách đệ quy là O(n), vì mỗi tầng chưa xong là một khung nằm chờ trên call stack, n tháng thì n khung. Cách vòng lặp là O(1), vì chỉ dùng vài biến (balance, months) dù n lớn cỡ nào. Thời gian thì cả hai đều O(n) như nhau.

## 6. Vì sao không dùng sys.setrecursionlimit(100000)

Có mấy lý do. Thứ nhất, nó chỉ dời giới hạn ra xa chứ không hết lỗi, người dùng đặt mục tiêu cần 200.000 tháng là lại lỗi. Thứ hai, call stack thật của máy có giới hạn, đặt số quá cao thì chương trình có thể bị sập hẳn (crash) mà không báo lỗi gì để bắt. Thứ ba, đệ quy sâu vẫn tốn O(n) bộ nhớ, trong khi vòng lặp chỉ cần O(1). Nói chung đây là che lỗi chứ không phải sửa lỗi.
