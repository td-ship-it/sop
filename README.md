# UMPSP WORKFLOW V1.1 — Simple Authentication

Nâng cấp từ V1.0. Không cần OAuth. Giữ nguyên Google Sheets, Apps Script, GitHub và Cloudflare Workers.

## 1. Sao lưu
Sao lưu Google Sheets và mã nguồn hiện tại. Không xóa sheet cũ. Không đưa mật khẩu, secret hoặc dữ liệu nhân sự lên GitHub.

## 2. Apps Script
Thay Code.gs bằng file apps-script/Code.gs. Giữ manifest hiện tại nếu đã cấu hình quyền riêng. Trong Project Settings > Script Properties:
- SHEET_ID: ID bảng tính hiện tại.
- GAS_SECRET: chuỗi ngẫu nhiên mạnh ít nhất 32 ký tự, giống Cloudflare.
- ADMIN_EMAIL: email quản trị hiện tại; nếu cài mới và bỏ trống, mặc định admin@local.invalid. Nếu đã có dữ liệu, phải dùng email ADMIN hiện hữu.
- INITIAL_ADMIN_PASSWORD: mật khẩu tự chọn, 12–128 ký tự; dùng một lần, tự xóa khi đăng nhập đầu tiên thành công.
- DRIVE_FOLDER_ID: tùy chọn.
Chạy setup() để thêm 3 sheet credentials, sessions, login_limits; không xóa các sheet cũ. Nếu bảng users đã có dữ liệu, setup không tạo thêm admin: kiểm tra email ADMIN hiện hữu, active TRUE.
Deploy > Manage deployments > Edit > New version > Deploy. Execute as Me, access Anyone nếu Workspace cho phép. Giữ URL /exec cũ nếu cập nhật deployment hiện hữu.

## 3. GitHub và Cloudflare
Giải nén ZIP, chép nội dung thư mục umpsp-workflow vào thư mục gốc repository td-ship-it/sop. Commit lên main. wrangler.toml đặt name = sop. Cloudflare Workers Static Assets, deploy command npx wrangler deploy. Giữ GAS_URL và GAS_SECRET trong Variables and Secrets; có thể xóa GOOGLE_CLIENT_ID và ALLOWED_DOMAIN. Không cần Google Cloud Console.

## 4. Đăng nhập
Mở https://sop.truongduoc.workers.dev/ và nhập ADMIN_EMAIL (hoặc admin@local.invalid khi cài mới mặc định) cùng INITIAL_ADMIN_PASSWORD. Mật khẩu được băm tại Worker, không lưu mật khẩu thô trong Sheets. Phiên 8 giờ, lưu token trong bộ nhớ trình duyệt; tải lại trang phải đăng nhập lại. Quản trị > Tài khoản: nhập email, họ tên, vai trò, đơn vị, mật khẩu và trạng thái; nhập lại email để cập nhật, để trống mật khẩu nếu giữ nguyên. Tài khoản cũ cần được admin cấp mật khẩu trước khi đăng nhập.
Đổi mật khẩu: dùng nút trên thanh điều hướng, sau đó đăng nhập lại. Cấp lại mật khẩu làm hết hiệu lực phiên cũ. Nếu mất mật khẩu admin, đặt lại INITIAL_ADMIN_PASSWORD trong Script Properties, chạy resetAdminPassword() rồi đăng nhập lại. Không chạy reset nếu không cần thiết.

## 5. Kiểm thử trước khi dùng thật
- Đăng nhập sai 5 lần, kiểm tra khóa 15 phút; thử đăng nhập đúng sau thời hạn.
- Tạo tài khoản MEMBER và kiểm tra không thể quản trị hoặc duyệt thay BGH.
- Tạo hội nghị thử, kiểm tra nhiệm vụ, mốc ngày, hồ sơ và xuất CSV.
- Đổi mật khẩu, kiểm tra phiên cũ hết hiệu lực; đăng xuất và thử lại.
- Kiểm tra dữ liệu V1.0 còn nguyên.
- Kiểm tra quota và thời gian phản hồi Cloudflare/GAS. PBKDF2 100000 vòng có thể cần gói Workers với CPU phù hợp; không giảm số vòng tùy tiện để tránh lỗi quota.

## Giới hạn
Đã kiểm tra cú pháp JavaScript/GAS cục bộ, chưa kiểm thử với tài khoản Cloudflare/Google thật. Đây là bản nâng cấp xác thực, không bổ sung các nghiệp vụ V1.0 còn thiếu như QR, biểu quyết, xuất DOCX/PDF, email tự động, nhiều vai trò. Quyền truy cập nghiệp vụ giữ theo V1.0. Sheet sessions tích lũy theo thời gian; quản trị có thể xóa các dòng đã hết hạn (expires là epoch milliseconds). Không chia sẻ bảng tính hoặc Apps Script với người dùng thường. Không dùng dữ liệu thật trước khi kiểm thử quyền và tải.
