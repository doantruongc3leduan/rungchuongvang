# Checklist triển khai PRO MAX

## Trước khi triển khai
- [ ] Sao lưu Google Sheet hiện tại bằng File → Make a copy.
- [ ] Xác nhận đúng Spreadsheet ID trong `Config.gs`.
- [ ] Cập nhật hai tệp Apps Script từ thư mục `apps-script/`.
- [ ] Chạy `initializeAdminSecurity()` một lần và lưu mật khẩu tạm thời an toàn.
- [ ] Chạy `setupSheets()` thủ công trong Apps Script Editor.
- [ ] Thêm tối thiểu số câu hỏi theo cấu hình, đủ A/B/C/D và đáp án đúng.
- [ ] Cập nhật deployment Web App phiên bản mới.
- [ ] Cập nhật `API_URL` trong `config.js`.

## Kiểm thử
- [ ] Health endpoint trả về `ok: true`.
- [ ] Đăng nhập Admin thành công và sai mật khẩu bị từ chối.
- [ ] Tạo/sửa/ẩn/xóa câu hỏi hoạt động.
- [ ] Metadata môn học, khối lớp, mức độ được lưu vào sheet `CAUHOI`.
- [ ] Đăng ký, duyệt và bắt đầu thi hoạt động.
- [ ] Trả lời đúng, sai và hết giờ được ghi nhận đúng.
- [ ] Tạm dừng/tiếp tục không làm mất thời gian còn lại.
- [ ] Kết thúc thủ công ghi nhận người chưa trả lời.
- [ ] Reset tạo dữ liệu sao lưu trong `SAOLUU`.
- [ ] Kiểm tra trên máy tính và điện thoại.
- [ ] Chạy thử nội bộ với số lượng thiết bị tăng dần trước khi dùng thật.
