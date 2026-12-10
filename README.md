# Game Research — Cổng báo cáo game

Một trang chung để tìm game, chọn chủ đề và đọc các báo cáo GitHub Pages hiện có trong cùng giao diện. Các báo cáo gốc tự cập nhật khi repo của từng game được cập nhật; cổng không sao chép lại dữ liệu game.

## Cập nhật danh mục

Sửa danh sách game trong `scripts/refresh-catalog.cjs`, rồi chạy `node scripts/refresh-catalog.cjs`. Script lấy các mục từ báo cáo đang online và kiểm tra HTTP của từng đường dẫn trước khi ghi `catalog.js`. Chạy lại khi thêm game hoặc thay đổi cấu trúc mục của báo cáo, sau đó commit/push để cập nhật cổng.

Trạng thái Online nói về khả năng truy cập báo cáo, không khẳng định dữ liệu game đã đầy đủ. Danh mục hiện chỉ gồm Food Hunt, Cube Land, Loop Sort và Car Loop Sort.

Link mục đang đọc được lưu trên URL (`#report/<game>/<path>`), có thể sao chép và chia sẻ. Có nút mở báo cáo gốc nếu không muốn đọc trong khung. Cổng không dùng analytics hay dịch vụ lưu dữ liệu người dùng.

GitHub Pages: nhánh `main`, đường dẫn `/`.
