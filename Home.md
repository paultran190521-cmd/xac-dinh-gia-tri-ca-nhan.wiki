Bước 1: Truy cập vào Cài đặt Biến môi trường trên Vercel
Đăng nhập vào tài khoản [Vercel](https://www.google.com/url?sa=E&q=https%3A%2F%2Fvercel.com%2Fdashboard).
Chọn dự án (Project) mà bạn vừa triển khai.
Chuyển sang tab Settings (Cài đặt) ở thanh menu trên cùng.
Nhìn sang menu bên trái, chọn Environment Variables (Biến môi trường).

Bước 2: Thêm từng biến (Key - Value)
Tại mục này, bạn sẽ thấy 2 ô nhập liệu chính: Key (Tên biến) và Value (Giá trị). Copy từng cặp Key - Value giống như lúc bạn cấu hình trên máy để dán vào đây:
Google Service Account Email:
Key: GOOGLE_SERVICE_ACCOUNT_EMAIL
Value: email-service-account-của-bạn@...iam.gserviceaccount.com
Click Save.
Google Private Key (Lưu ý quan trọng):
Key: GOOGLE_PRIVATE_KEY
Value: Copy toàn bộ mã khóa của bạn. Phải bao gồm cả dòng -----BEGIN PRIVATE KEY----- và -----END PRIVATE KEY-----. Vercel hỗ trợ nội dung nhiều dòng (multiline) nên bạn cứ copy nguyên mảng dán vào là được.
Click Save.
Google Sheet ID:
Key: GOOGLE_SHEET_ID
Value: Mã-ID-bảng-tính-của-bạn (Phần nằm giữa /d/ và /edit trong URL Google Sheet).
Click Save.
Tài khoản gửi Email (SMTP):
Key: SMTP_EMAIL
Value: email-gui-thu-cua-ban@gmail.com
Click Save.
Mật khẩu hòm thư (App Password):
Key: SMTP_PASSWORD
Value: mat-khau-ung-dung-cua-ban (Đây là Mật khẩu ứng dụng 16 ký tự của Google, không phải mật khẩu đăng nhập email mặc định).
Click Save.
(Nếu ứng dụng của bạn có tích hợp Gemini AI thì nhớ thêm cả NEXT_PUBLIC_GEMINI_API_KEY nhé)

Bước 3: Triển khai lại (Redeploy) để áp dụng
Các biến môi trường chỉ có tác dụng trong quá trình Build. Do đó, sau khi nhập xong toàn bộ các biến, bạn phải yêu cầu Vercel Build lại ứng dụng:
Trở lại tab Deployments (làm từ thanh menu ngang trên cùng của Vercel).
Tìm bản deploy mới nhất (trên cùng), bấm vào nút ba chấm ... ở góc phải.
Chọn Redeploy.
Chờ Vercel chạy xong (khoảng 1-2 phút) là ứng dụng của bạn đã có đủ cấu hình để kết nối với Google Sheet và Email một cách trơn tru!