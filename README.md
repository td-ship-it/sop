# UMPSP Workflow – V1.0 starter

## Cài đặt
1. Tạo Google Spreadsheet trống, lấy ID từ URL. Mở Extensions > Apps Script, dán Code.gs, bật hiển thị manifest và dùng appsscript.json.
2. Project Settings > Script Properties: SHEET_ID, ADMIN_EMAIL (email Google của quản trị), GAS_SECRET (chuỗi ngẫu nhiên dài tối thiểu 32 ký tự), DRIVE_FOLDER_ID (tùy chọn, ID thư mục riêng). Chạy setup() bằng tài khoản chủ sở hữu và cấp quyền. Không chia sẻ Sheet cho người dùng thông thường.
3. Deploy > New deployment > Web app, Execute as Me, Who has access Anyone (nếu chính sách Workspace cho phép). Lấy URL /exec. Backend từ chối yêu cầu thiếu GAS_SECRET. Nếu tổ chức cấm triển khai Anyone, cần thay cơ chế kết nối, không mở quyền trái chính sách.
4. Đưa thư mục này lên GitHub private. Cloudflare Workers & Pages > Create > Import repository > Workers. Deploy command `npx wrangler deploy`, root là thư mục chứa wrangler.toml. Hoặc chạy `npx wrangler deploy` tại máy. Đây là Workers Static Assets, không cần Pages riêng.
5. Google Cloud Console > OAuth consent screen, tạo OAuth Client ID loại Web application; thêm chính xác origin HTTPS của Worker vào Authorized JavaScript origins. Dùng Internal nếu Workspace cho phép. Thêm biến GOOGLE_CLIENT_ID và ALLOWED_DOMAIN (ví dụ ump.edu.vn, tùy chọn) vào Worker. Thêm secret GAS_URL (URL /exec) và GAS_SECRET (trùng Script Properties). Deploy lại.
6. Mở URL Worker, đăng nhập ADMIN_EMAIL. Tạo hội nghị thử, kiểm tra nhiệm vụ và hồ sơ. Tạo tài khoản khác trong Quản trị. Có thể chỉnh danh mục departments trực tiếp trên Sheet.

## Phạm vi
MVP chạy qua Google Sheets/GAS và Worker: đăng nhập Google, 4 vai trò, mẫu SOP và thêm bước, tạo hội nghị, sinh nhiệm vụ theo mốc T, trạng thái/duyệt/trả lại, dashboard, hồ sơ dạng văn bản/link, duyệt hồ sơ, CSV, audit, thư mục Drive tùy chọn. Hai SOP mẫu là cấu hình đề xuất, không phải văn bản đã phê duyệt. Mốc tính ngày lịch. Thay đổi mẫu chỉ ảnh hưởng hội nghị tạo sau.

## Chưa triển khai
Trình vẽ lưu đồ kéo thả, sửa/xóa mẫu qua UI, nhiều vai trò, phân quyền từng hội nghị, nhiệm vụ riêng cho từng bộ môn, upload file trực tiếp, xuất DOCX/PDF theo mẫu, email/trigger, QR, biểu quyết/bầu cử, AI, kế toán chi tiết. Hồ sơ nghiệp vụ hiện là bản ghi tổng quát. Không dùng cho biểu quyết chính thức. Google tokeninfo được gọi mỗi API, phù hợp thử nghiệm; production nên xác minh JWT bằng thư viện/JWKS, kiểm thử tải, kiểm tra quyền và bổ sung sao lưu. GAS/Cloudflare/Google OAuth chưa được kiểm thử trực tiếp do chưa có tài khoản cấu hình. Không đưa secret lên GitHub. Không nhập dữ liệu nhạy cảm trước khi kiểm tra bảo mật. Khi thay Code.gs, cập nhật deployment version.
