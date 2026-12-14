# Kiểm thử API FitShoes bằng Postman

| File | Nội dung |
|---|---|
| `FitShoes.testcase.postman_collection.json` | 70 test case trong `Testcase.xlsx` chạy được qua API, giữ nguyên mã TC |
| `FitShoes.regression.postman_collection.json` | Kiểm thử hồi quy, kỳ vọng tất cả PASS |
| `FitShoes.defects.postman_collection.json` | 14 lỗi hiện có, kỳ vọng FAIL cho tới khi lỗi được sửa |
| `FitShoes.local.postman_environment.json` | Địa chỉ server và tài khoản admin |

## Chuẩn bị

1. Chạy MongoDB. Nên dùng database riêng cho kiểm thử, ví dụ `MONGO_URI=mongodb://127.0.0.1:27017/fitshoes_test`.
2. Trong `server/.env`, đặt `ADMIN_EMAIL=admin@example.com` và `ADMIN_PASSWORD=Admin@123456`. Server tự tạo tài khoản admin khi khởi động nếu email này chưa tồn tại.
3. Chạy server: `cd server`, `npm install`, `npm start`.

Nếu dùng tài khoản admin khác, sửa `adminEmail` và `adminPassword` trong environment. Không commit mật khẩu thật.

## Chạy trong Postman

1. Chọn **Import** và kéo 3 file JSON vào.
2. Chọn environment **FitShoes - Local** ở góc trên bên phải.
3. Mở collection, chọn **Run**, giữ nguyên thứ tự request rồi bấm chạy.

Hãy chạy cả collection, vì các request sau dùng token và dữ liệu của request trước.

## Chạy bằng dòng lệnh

```bash
cd postman
npm install
npm run test:testcase
npm test
npm run test:defects
```

Báo cáo HTML nằm trong `postman/reports/`. Báo cáo có chứa token và mật khẩu kiểm thử, nên xem lại trước khi gửi cho người khác.

## Lưu ý

- **ORD-03** cần Internet để gọi ZaloPay sandbox. Nếu không tạo được đơn, các bước phụ thuộc được bỏ qua.
- **CHAT-03** được đánh dấu bỏ qua nếu server chưa có `GEMINI_API_KEY` hoặc `OPENAI_API_KEY`.
- **RATE-01** tự lặp 21 lần để kiểm tra giới hạn đăng nhập.
- Người dùng và sản phẩm kiểm thử được xóa ở cuối. Mỗi lần chạy Regression vẫn để lại một đơn hàng `FAILED`, mỗi lần chạy Test Case để lại 4 đơn (API không có chức năng xóa đơn), cùng 2 tệp nhỏ trong `server/uploads/` và các dòng nhật ký.
- Đăng nhập Google thành công và chuyển quyền sở hữu thành công không được tự động hóa.

## Test case không chạy được bằng Postman

| Test case | Lý do |
|---|---|
| TC_022 đến TC_032, TC_037 đến TC_039 | Lọc, tìm kiếm, sắp xếp và hiển thị do giao diện web xử lý |
| TC_043 đến TC_052, TC_054, TC_055, TC_062 | Giỏ hàng nằm trong `localStorage` của trình duyệt |
| TC_060 | Cần kiểm tra hộp thư |
| TC_061 | Cần thanh toán thật trên ZaloPay sandbox |
| TC_100 | Cần giả lập model AI bị lỗi |

TC_068 chỉ kiểm tra được một phần: trạng thái trả về, không kiểm tra việc cập nhật đơn trong CSDL.

TC_076 chuyển quyền owner sang user B rồi tự chuyển lại. Nếu bị dừng giữa chừng, khởi động lại server để tài khoản `ADMIN_EMAIL` được cấp lại quyền.

## Đối chiếu tiêu chí nghiệm thu

| Mã | Request |
|---|---|
| AT-01 | AUTH-01 |
| AT-02 | AUTH-05 |
| AT-03 | ADM-02 |
| AT-04 | BUG-01, BUG-02, BUG-03 |
| AT-05 | ORD-03 đến ORD-11 |
| AT-06 | CHAT-03 |
| AT-07 | USER-06, BUG-13 |
