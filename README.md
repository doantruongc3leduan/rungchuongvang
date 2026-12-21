# ĐẤU TRƯỜNG TRI THỨC – RUNG CHUÔNG VÀNG PRO MAX

Bản nâng cấp dựa trên dự án hiện có, giữ các trang thí sinh, quản trị, màn hình sân khấu và bảng xếp hạng; bổ sung mã nguồn Apps Script, bảo vệ khởi tạo dữ liệu, xác thực quản trị bằng Script Properties, giới hạn đăng nhập sai, sao lưu trước khi reset và sửa logic kết thúc câu hỏi.

## Cấu trúc

- `index.html`: cổng thí sinh.
- `admin.html`: trung tâm điều hành.
- `screen.html`: màn hình sân khấu/LED.
- `results.html`: bảng xếp hạng.
- `app.js`, `admin.js`, `screen.js`: logic giao diện.
- `config.js`: URL Web App và cấu hình công khai.
- `style.css`: giao diện.
- `apps-script/Config.gs`: cấu hình an toàn và tiện ích khởi tạo tài khoản.
- `apps-script/Code.gs`: API, dữ liệu, điều hành, chấm điểm.

## A. Chuẩn bị Google Sheets và Apps Script

1. Mở Google Sheet đang dùng làm dữ liệu Rung Chuông Vàng. ID mặc định trong `apps-script/Config.gs` là ID của bảng tính đã được cấu hình trong bản trước. Nếu dùng bảng tính khác, sửa `DEFAULT_SPREADSHEET_ID` hoặc đặt Script Property tên `SPREADSHEET_ID`.
2. Chọn **Tiện ích mở rộng → Apps Script**.
3. Tạo/đổi tên hai tệp mã nguồn thành `Config.gs` và `Code.gs`, sau đó dán nội dung tương ứng trong thư mục `apps-script/`.
4. Lưu dự án.
5. Trong danh sách hàm, chọn `initializeAdminSecurity` và nhấn **Run**. Cấp quyền Google theo yêu cầu. Mở **Execution log / Nhật ký thực thi** để lấy mật khẩu Admin tạm thời được tạo tự động. Lưu mật khẩu ở nơi an toàn; không đưa nhật ký này lên GitHub.
6. Chọn hàm `setupSheets` và nhấn **Run**. Bản PRO MAX không xóa sheet đã có; chỉ tạo sheet còn thiếu và bổ sung cấu hình mặc định còn thiếu.
7. Nếu muốn đặt mật khẩu khác, chạy `changeAdminPassword('MAT_KHAU_MOI_DAI_IT_NHAT_12_KY_TU')` trong Apps Script Editor, thay chuỗi mẫu bằng mật khẩu riêng. Không lưu dòng gọi này trong mã nguồn sau khi chạy.
8. Kiểm tra Script Properties: `ADMIN_USERNAME`, `ADMIN_PASSWORD_SALT`, `ADMIN_PASSWORD_HASH` đã được tạo. Không đưa các giá trị này vào GitHub.

### Triển khai Web App

1. Trong Apps Script, chọn **Deploy → New deployment**.
2. Chọn loại **Web app**.
3. Execute as: **Me**.
4. Who has access: **Anyone** (cần thiết để trang GitHub Pages gọi được API; quyền thao tác vẫn được kiểm tra bằng token ở các hàm quản trị).
5. Nhấn **Deploy**, cấp quyền nếu được hỏi và sao chép URL kết thúc bằng `/exec`.
6. Mỗi lần cập nhật `Code.gs` hoặc `Config.gs`, chọn **Deploy → Manage deployments → Edit → New version → Deploy**. Dùng lại URL Web App nếu Apps Script giữ nguyên deployment.

## B. Cấu hình GitHub Pages

1. Mở `config.js`.
2. Thay `API_URL` bằng URL Web App `/exec` vừa sao chép. Không thêm `?action=...` vào cuối URL.
3. Lưu file.
4. Đưa toàn bộ nội dung thư mục dự án lên repository GitHub (giữ nguyên tên chữ thường của `config.js`).
5. Vào **Settings → Pages**. Chọn **Deploy from a branch**, branch `main`, folder `/ (root)`, rồi Save.
6. Chờ GitHub Pages triển khai xong. Truy cập website, ví dụ:
   - `https://TEN-TAI-KHOAN.github.io/TEN-REPOSITORY/`
   - `.../admin.html`
   - `.../screen.html`
   - `.../results.html`

## C. Trình tự chạy cuộc thi

1. Mở `admin.html`, đăng nhập bằng `admin` và mật khẩu được tạo ở bước A.5 (hoặc mật khẩu mới đã đặt).
2. Mở ngân hàng câu hỏi, nhập tối thiểu số câu theo cấu hình. Mỗi câu phải có nội dung, đủ 4 phương án và đáp án đúng A/B/C/D.
3. Cấu hình số câu, thời gian mỗi câu và pool câu hỏi. Pool phải lớn hơn hoặc bằng số câu thi.
4. Thí sinh mở trang chủ, nhập họ tên và lớp, chờ BTC duyệt.
5. BTC duyệt từng thí sinh hoặc duyệt tất cả; sau đó bấm bắt đầu.
6. Mở `screen.html` trên màn hình trình chiếu. `results.html` dùng để xem bảng xếp hạng.
7. Trước khi reset phiên thi, hệ thống ghi bản sao dữ liệu phiên trước vào sheet `SAOLUU`.

## D. Các thay đổi chính trong PRO MAX

- Không còn mật khẩu Admin dạng văn bản trong `Config.gs`.
- Tài khoản quản trị dùng Script Properties, mật khẩu được băm SHA-256 với salt riêng.
- Giới hạn thử đăng nhập sai theo tài khoản.
- API `setup` yêu cầu token Admin; thao tác cài đặt ban đầu nên chạy trực tiếp trong Apps Script Editor.
- `setupSheets()` không còn xóa trắng các sheet khi chạy lại.
- Reset lưu snapshot các sheet `PHIEN_THI`, `THISINH`, `TRALOI`, `KETQUA`, `NHATKY` vào `SAOLUU` trước khi reset.
- Sửa thứ tự chốt câu hiện tại khi Admin kết thúc thủ công để ghi nhận thí sinh chưa trả lời.
- Giới hạn thí sinh đăng ký/tham gia nâng lên 200; đây là giới hạn cấu hình, không phải kết quả kiểm thử tải 200 thiết bị.
- Kiểm tra đầy đủ 4 phương án và đáp án đúng khi lưu câu hỏi.
- Kiểm tra cấu hình pool, số câu và thời gian.
- Escape dữ liệu hiển thị trong một số bảng Admin để giảm nguy cơ chèn HTML.

## E. Lưu ý bảo mật và giới hạn triển khai

- GitHub Pages chỉ lưu website tĩnh; tuyệt đối không đưa mật khẩu Admin, token, khóa bí mật hoặc Script Properties vào repository.
- Apps Script Web App cần cho phép truy cập `Anyone` để website tĩnh gọi được. Các hành động quản trị phải có token hợp lệ.
- Bản này vẫn dùng cơ chế gọi API tương thích JSONP/GET của nền tảng hiện tại. Do đó thông tin đăng nhập/token có thể xuất hiện trong URL và lịch sử truy cập trình duyệt. Với cuộc thi có yêu cầu bảo mật cao, cần bổ sung API proxy (Cloud Run/Cloud Functions) để chuyển toàn bộ thao tác nhạy cảm sang POST và áp dụng kiểm soát truy cập phía máy chủ.
- SHA-256 có salt giúp không lưu mật khẩu dạng rõ, nhưng để triển khai quy mô lớn nên chuyển sang thuật toán băm mật khẩu chuyên dụng qua backend có hỗ trợ (Argon2id/bcrypt).
- Cơ chế `CacheService`, `LockService` và Google Sheets không thay thế một cơ sở dữ liệu giao dịch. Chưa có kiểm thử tải 100/200 thiết bị; cần chạy thử nội bộ trước khi tổ chức thi chính thức.
- Cảnh báo rời màn hình ở trình duyệt có thể bị kích hoạt bởi chuyển tab, thông báo hệ điều hành hoặc thao tác vô tình. BTC nên công bố quy chế trước khi thi và có quy trình cứu trợ/giải quyết khiếu nại.
- Bản ZIP không chứa dữ liệu thí sinh thực tế. Không xóa hoặc ghi đè bảng tính đang dùng trước khi sao lưu thủ công.

## F. Kiểm tra sau triển khai

- Mở `.../exec?action=health`; kết quả cần có `ok: true` và phiên bản `RCV Smart Pro MAX`.
- Đăng nhập Admin; kiểm tra dashboard.
- Tạo thử một câu hỏi, sửa, ẩn/hiện và xóa câu hỏi thử.
- Đăng ký 2–3 thí sinh thử bằng thiết bị/trình duyệt khác nhau.
- Duyệt, bắt đầu, trả lời đúng/sai, tạm dừng, tiếp tục, cứu trợ, kết thúc và xem bảng xếp hạng.
- Chạy reset thử trên phiên dữ liệu thử; xác nhận sheet `SAOLUU` có snapshot trước khi dùng với dữ liệu thật.
- Chỉ tổ chức thi thật sau khi hoàn tất kiểm thử đa thiết bị và có bản sao lưu Google Sheet.
