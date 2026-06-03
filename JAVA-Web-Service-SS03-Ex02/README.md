1. Các thành phần của HTTP Request
   Một HTTP Request tiêu chuẩn bao gồm các thành phần sau:

Method (Phương thức): POST (Được dùng để gửi dữ liệu lên server để tạo mới một tài nguyên).

URL/Path (Đường dẫn): /api/sanpham (Sử dụng giao thức HTTP/1.1).

Headers (Tiêu đề): Cung cấp các thông tin siêu dữ liệu (metadata) về request.

Host: example.com: Chỉ định tên miền của máy chủ mà request đang được gửi đến.

Content-Type: application/json: Báo cho máy chủ biết định dạng dữ liệu nằm trong phần body là JSON.

Authorization: Bearer abc123: Chứa thông tin xác thực (ở đây là một Bearer token) để chứng minh client có quyền thực hiện yêu cầu này.

Content-Length: 48: Khai báo kích thước của phần nội dung (body) tính bằng byte, giúp máy chủ biết cần đọc bao nhiêu dữ liệu.

Body (Nội dung): Dữ liệu thực tế gửi lên server.

{"ten":"Laptop","gia":15000000,"tonkho":10}

2. Các thành phần của HTTP Response
   Tương tự, HTTP Response từ server trả về gồm các thành phần:

Status Line (Dòng trạng thái): HTTP/1.1 201 Created (Gồm phiên bản HTTP và mã trạng thái).

Headers (Tiêu đề):

Date: Mon, 10 Apr 2025 07:30:00 GMT: Thời gian máy chủ tạo ra phản hồi này.

Content-Type: application/json: Báo cho client biết dữ liệu trả về trong body có định dạng JSON.

Location: /api/sanpham/101: Cung cấp đường dẫn (URL) để truy cập vào tài nguyên vừa được tạo mới.

Body (Nội dung): Dữ liệu server trả về cho client (thường bao gồm cả ID vừa được hệ thống cấp phát).

{"id":101,"ten":"Laptop","gia":15000000,"tonkho":10}

Phân tích mã trạng thái 201 Created:

Thuộc nhóm: 2xx (Nhóm Success - Thành công).

Ý nghĩa: Báo hiệu rằng yêu cầu (request) đã được máy chủ tiếp nhận, xử lý thành công và kết quả là một tài nguyên mới đã được tạo ra trên hệ thống.

3. GET sản phẩm không tồn tại
   Nếu client gửi request GET /api/sanpham/999 nhưng sản phẩm mang ID 999 không có trong cơ sở dữ liệu:

Mã trạng thái trả về: 404 Not Found

Giải thích: Mã 4xx đại diện cho lỗi từ phía client (Client Error). Mã 404 Not Found cụ thể báo hiệu rằng đường dẫn và kết nối hợp lệ, máy chủ đã nhận được yêu cầu nhưng không thể tìm thấy tài nguyên được chỉ định ở đường dẫn đó.

4. Lỗi máy chủ không xác định
   Khi server gặp lỗi xử lý không xác định (ví dụ: lỗi code bị crash, lỗi kết nối database bị đứt):

Mã trạng thái trả về: 500 Internal Server Error

Giải thích: Nhóm 5xx đại diện cho lỗi từ phía máy chủ (Server Error). Mã 500 là một mã lỗi chung (catch-all) báo hiệu rằng máy chủ đã gặp phải một sự cố nội bộ hoặc tình trạng bất ngờ khiến nó không thể tiếp tục hoàn thành yêu cầu của client.