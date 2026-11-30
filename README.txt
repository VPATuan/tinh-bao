1. console.firebase.google.com: tạo project, thêm Web app, sao chép firebaseConfig vào config.js.
2. Authentication > Sign-in method > Anonymous > Enable.
3. Realtime Database > Create Database > Rules: dán database.rules.json và Publish. Kiểm tra databaseURL đúng vùng.
4. Tạo repository GitHub public mới, tải index.html và config.js lên root. Settings > Pages > Deploy from a branch > main / root > Save.
5. Nếu cần, thêm domain github.io của bạn vào Authentication > Settings > Authorized domains.
6. Mở URL GitHub Pages, thử tích trên hai thiết bị. Không chia sẻ nếu chưa kiểm tra đồng bộ.
Lưu ý: Anonymous không yêu cầu người dùng đăng nhập thủ công. Bất kỳ người nào truy cập được ứng dụng đều có thể sửa/reset. Không lưu thông tin cá nhân. Firebase config web không phải mật khẩu; không đưa service account/private key lên GitHub. Hạn mức miễn phí tùy dịch vụ. Chưa triển khai hoặc kiểm thử kết nối thật.
