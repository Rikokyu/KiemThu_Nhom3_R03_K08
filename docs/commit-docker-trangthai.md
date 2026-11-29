1. Thông tin Tag / Commit & Phiên bản hệ thống
Hệ thống mục tiêu (SUT): Snipe-IT
Tag Git (git describe --tags): v8.8.0-671-g1be57d0cbb
Commit SHA (git rev-parse HEAD): 1be57d0cbb80c0d0d305bdabcfec91aa100cd9a0
Phiên bản hiển thị trên Web UI: Version v8.8.0 - build 25378 (master)
Địa chỉ truy cập cục bộ: http://localhost:8000
2. Trạng thái Docker Container (docker compose ps -a)
Tên Container
Image
Service
Trạng thái (Status)
Cổng kết nối (Ports)
snipe-it-app-1
snipe/snipe-it:v8.8.0
app
Up (Running)
0.0.0.0:8000->80/tcp
snipe-it-db-1
mariadb:11.4.7
db
Up (healthy)
3306/tcp
3. Bộ ảnh bằng chứng hệ thống đính kèm
Ảnh xác minh Tag/Commit: Ảnh chụp Command Prompt tại D:\snipe-it hiển thị kết quả lệnh git describe --tags và git rev-parse HEAD.

Ảnh trạng thái Container: Ảnh chụp Command Prompt hiển thị kết quả docker compose up -d và docker compose ps -a xác nhận 2 container đều hoạt động bình thường.

