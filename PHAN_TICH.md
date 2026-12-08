# Phân tích lỗi: trò chơi mã may mắn
## 1. Chạy tay reverse_code("ABC")
| lời gọi | gọi tiếp | giá trị trả về |
|---|---|---|
| reverse_code("ABC") | reverse_code("BC") | "CBA" |
| reverse_code("BC") | reverse_code("C") | "CB" |
| reverse_code("C") | reverse_code("") | "C" |
| reverse_code("") | không | "" |
cách sửa phần ghép: đổi code[0] + reverse_code(code[1:]) thành reverse_code(code[1:]) + code[0]
## 2. Chạy tay is_symmetric("7887")
| lời gọi | chuỗi | ghi chú |
|---|---|---|
| 1 | "7887" | so sánh 7 và 7, bằng nhau |
| 2 | "88" | so sánh 8 và 8, bằng nhau |
| 3 | "" | truy cập code[0] gây IndexError |
## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm
"121" đúng vì chuỗi rút dần về "2" có độ dài 1, gặp điều kiện cơ sở và trả về true
thử "123" ký tự đầu và cuối khác nhau nên trả về false
## 4. Cơ sở mới; kiểm tra với "", "11", "12"
sửa điều kiện thành if len(code) <= 1: return true
| mã | kết quả |
|---|---|
| "" | True |
| "11" | True |
| "12" | False |
## 5. Ba câu hỏi kiểm tra sau khi sửa
-hàm reverse_code():
1 cơ sở: chuỗi rỗng trả về ""
2 ghép: đảo phần còn lại rồi thêm ký tự đầu vào cuối
3 tiến về cơ sở: mỗi lần giảm 1 ký tự
-hàm is_symmetric():
1 cơ sở: chuỗi có độ dài 0 hoặc 1 trả về true
2 ghép: so sánh ký tự đầu và cuối; khác nhau trả về false, bằng nhau xét phần giữa
3 tiến về cơ sở: mỗi lần giảm 2 ký tự
## 6. số lời gọi với mã dài k ký tự; mã 5.000 ký tự
-reverse_code: k + 1 lần gọi. với 5.000 ký tự: 5.001 lần
-is_symmetric: tối đa floor(k/2) + 1 lần gọi nếu mã đối xứng. với 5.000 ký tự: 2.501 lần
nếu gặp hai ký tự đầu và cuối khác nhau, hàm is_symmetric trả về False ngay
