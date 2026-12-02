# UMPSP WORKFLOW 1.2 — Professional UI & Authentication Fix

## Nâng cấp dự án sop hiện tại
1. Sao lưu Google Sheets và mã nguồn V1.1. Không xóa sheet hoặc dữ liệu nghiệp vụ.
2. Thay Code.gs trong Apps Script bằng apps-script/Code.gs. Giữ manifest hiện tại nếu đã có cấu hình riêng.
3. Script Properties: SHEET_ID, GAS_SECRET, ADMIN_EMAIL (email chính xác), INITIAL_ADMIN_PASSWORD (mật khẩu mới 8–128 ký tự, khuyến nghị 12+), DRIVE_FOLDER_ID (tùy chọn).
4. Chạy setup(), sau đó chạy resetAdminPassword() một lần. Hàm này tạo/cập nhật quyền ADMIN cho email cấu hình, xóa xác thực và phiên cũ của riêng email đó. Không xóa dữ liệu hội nghị. Không chạy reset mỗi lần đăng nhập.
5. Chạy diagnose() và xem Execution log: adminExists, adminActive, secretConfigured, initialPasswordReady phải true, adminRole ADMIN, missingSheets rỗng. credentialExists false ngay sau reset là bình thường. Không gửi mật khẩu hoặc secret qua chat.
6. Deploy > Manage deployments > Edit > New version > Deploy. Execute as Me; Anyone nếu chính sách Workspace cho phép. Giữ URL /exec.
7. Ghi đè public/index.html, public/app.js, public/style.css, worker.js, wrangler.toml tại gốc repository td-ship-it/sop. Commit main. Cloudflare Worker tên sop; chỉ cần GAS_URL và GAS_SECRET trùng cấu hình. Không OAuth.
8. Chờ deploy thành công, mở https://sop.truongduoc.workers.dev/ bằng cửa sổ riêng tư. Đăng nhập bằng ADMIN_EMAIL và mật khẩu mới. Sau đăng nhập đầu tiên INITIAL_ADMIN_PASSWORD tự xóa, credential PBKDF2 được lưu.

## Kiểm tra
- Đăng nhập sai 5 lần: giới hạn 15 phút; resetAdminPassword xóa giới hạn riêng admin.
- Kiểm tra đăng nhập, tạo hội nghị thử, cập nhật nhiệm vụ, chuyển tab, đổi mật khẩu, đăng xuất.
- Nếu lỗi kết nối, kiểm tra GAS_URL /exec, GAS_SECRET và bản deployment mới. Nếu lỗi mật khẩu, chạy diagnose và kiểm tra email chính xác; reset lại theo bước 3–6.
- Không đưa Script Properties hoặc mật khẩu vào GitHub. Giới hạn quyền chỉnh sửa Sheets. Đổi mật khẩu khởi tạo nếu đã chia sẻ.

## Phạm vi
Giữ nghiệp vụ V1.1; giao diện đăng nhập hai cột, sidebar, dashboard, lưu đồ tuyến tính, biểu mẫu, responsive. Không có logo chính thức (chỉ chữ nhận diện). Chưa có kéo thả SOP, QR, biểu quyết, xuất Word/PDF, email tự động. Chưa kiểm thử trực tiếp trên tài khoản Google/Cloudflare thật. PBKDF2 100000 vòng giữ tương thích dữ liệu cũ; cần đánh giá giới hạn CPU và nâng mức bảo mật trước vận hành rộng. Phiên lưu trong bộ nhớ trình duyệt, tải lại trang cần đăng nhập lại.
