# Changelog

## v0.3.0 — 2026-12-25

### Tính năng mới
- **Tải và cài đặt APK trực tiếp trong app (Android):** bổ sung `installer.rs` cùng quyền `REQUEST_INSTALL_PACKAGES` để tải bản cập nhật và mở trình cài đặt ngay trong ứng dụng.
- **Cải thiện trạng thái nút cập nhật:** đổi nhãn nút từ **"Tải và cài đặt"** sang **"Cài đặt"** sau khi tải xong, khóa nút **"Kiểm tra cập nhật"** và giữ nguyên trạng thái khi đang tải hoặc chờ cài.

## v0.2.0 — 2026-12-25

### Cải thiện
- **Tối ưu layout mobile & tablet:** tinh chỉnh bố cục, khoảng cách và thành phần hiển thị (`app_content.slint`, `result_sign.slint`, `controls.slint`) cho cả điện thoại và máy tính bảng.
- **Kiểm tra cập nhật trong app:** tích hợp tự động kiểm tra phiên bản mới từ GitHub Releases ngay trong mục Giới thiệu.
- **Loại bỏ logo Slint** khỏi mục Giới thiệu cho giao diện gọn gàng hơn.

## v0.1.0 — Bản phát hành đầu tiên

### Tính năng chính
- **118 món ăn Việt Nam** lưu sẵn cục bộ, hoạt động hoàn toàn **offline**.
- **Lọc linh hoạt:** theo bữa (Sáng, Trưa, Tối) và theo loại (Món nước, Món khô, Cơm nhà).
- **Gợi ý Cơm nhà thông minh:** tự ghép mâm gồm món mặn, canh và món xào.
- **Chống trùng lặp & lịch sử:** nhớ 5 lượt quay gần nhất và tránh lặp lại món vừa chọn.
- **Hộp bí ẩn:** hiệu ứng quay món, mở hộp và xóa kết quả để quay lại từ đầu.
- **Giao diện tối ưu đa thiết bị:** hỗ trợ Sáng / Tối / theo hệ thống; bố cục riêng cho điện thoại và máy tính bảng (màn hình ngang 2 cột ≥ 840px).
