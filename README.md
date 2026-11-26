# Cập nhật lần 3

- Danh sách lịch hẹn trong mỗi tab và chi nhánh hiển thị lịch đặt mới nhất trước.
- Khách hàng có thể thêm hoặc xóa dịch vụ trên lịch thanh toán sau chưa tới giờ. Lịch có voucher được tính lại tiền giảm khi đáp ứng điều kiện voucher và còn đủ giờ trống cho dịch vụ mới.
- Chức năng **Đổi 2 ca** hoán đổi loại ca và giờ làm của hai ô được chọn, giữ nhân viên, ngày và chi nhánh của từng ô.
- Hộp thư và thông báo có trạng thái đã đọc. Chatbot hỗ trợ tra cứu lịch sử dịch vụ đã hoàn thành của nhân viên.

## Kiểm thử và trạng thái VNPAY

Đã kiểm thử thêm, xóa dịch vụ trên lịch thanh toán sau có voucher bằng Firebase Emulator. Đã kiểm tra thứ tự lịch theo thời điểm đặt, kể cả khi giờ hẹn trùng nhau.

Đã quan sát một giao dịch Sandbox được xác nhận trong lịch hẹn. Trang trả về vẫn có thể hiển thị sai tiêu đề khi đang chờ IPN xác nhận.

# Cập nhật lần 2

## Chức năng bổ sung

- Đặt, hủy và theo dõi lịch hẹn; kiểm tra ca làm và chống trùng giờ.
- Quản lý lịch hẹn, dịch vụ, nhân viên, mẫu tóc, voucher, thông báo và tin nhắn hỗ trợ.
- Tạo tài khoản nhân viên theo chi nhánh; phân ca, xếp nghỉ và đổi ca.
- Nhân viên xem lịch được giao, đổi mật khẩu, bắt đầu phục vụ sớm và hoàn thành dịch vụ.
- Tự ghi nhận thanh toán tại quầy khi xác nhận hoàn thành và cập nhật thống kê.
- Lọc lịch và thống kê theo hôm nay, 7 ngày, 30 ngày, ngày tùy chọn hoặc khoảng ngày.
- Tính điểm và số lượt đánh giá từ đánh giá thật của khách hàng.
- Hiển thị chi nhánh trên bản đồ và mở Google Maps để chỉ đường.
- Chatbot AI tư vấn dịch vụ, nhân viên phù hợp và giờ trống từ dữ liệu Firebase.

## Lỗi VNPAY Sandbox

Đã tích hợp VNPAY Sandbox và đối chiếu TmnCode đúng mã được cấp. Hiện cổng thanh toán
báo **lỗi 71: “Website này chưa được phê duyệt”**, đang chờ VNPAY hỗ trợ kiểm tra.
Chưa xác nhận thanh toán Sandbox thành công trở lại; luồng thanh toán tại salon vẫn hoạt động.
