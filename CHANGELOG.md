# Changelog

## v0.4.4 — 2026-12-25

### Cải thiện & Sửa lỗi
- **Loại bỏ icon loại món đi kèm:** xóa `dry.svg`, `family_meal.svg`, `soup.svg` cùng toàn bộ property/binding liên quan trong `ResultSign`, `AppContent`, `MainWindow` và `src/lib.rs` để bảng hiệu tập trung gọn gàng vào tên món.
- **Thêm animation đóng hộp khi nhấn Xóa:** text kết quả trồi xuống & mờ dần, đồng thời chuyển sang `box-close` (fade-in) và bắt đầu đung đưa ngay lập tức để tránh khoảng khựng.
- **Chỉnh màu nền panel skin Tết:** đổi `Theme.sign` của skin Tết (`skin-id == 3`) sang `#6B1212` để hộp quà đỏ nổi bật rõ hơn trên nền.

## v0.4.3 — 2026-12-25

### Cải thiện
- **Dọn gọn bảng hiệu (`ResultSign`):** bỏ dòng hướng dẫn *"Chạm hộp hoặc bấm Quay món"* ở đáy panel và bỏ hàng nhãn phân loại • bữa ăn bên dưới tên món; căn lại hộp bí ẩn về chính giữa panel.
- **Thêm chuyển động chờ cho hộp bí ẩn:** bổ sung hiệu ứng lắc lư nhẹ và nhấp nhô liên tục theo hàm `sin()` (~60 fps) cho ảnh hộp tĩnh của từng skin khi chưa quay, tách riêng animation vào `Image` để khung bảng hiệu luôn đứng yên.

## v0.4.2 — 2026-12-25

### Sửa lỗi & Cải thiện
- **Khôi phục layout thích ứng ngang/dọc (mobile & tablet):** đưa lại cấu trúc từ bản `e5636f6` sử dụng `landscape` (`width > height`), dùng một `ResultSign` duy nhất cho cả hai hướng để xoay máy không mất trạng thái.
- **Tối ưu hiển thị theo kích thước màn hình:**
  - **Ngang:** bố cục 2 cột (bảng hiệu bên trái, điều khiển và lịch sử bên phải).
  - **Dọc:** bố cục 1 cột; trên tablet dọc phần lịch sử đặt dưới cùng để bảng hiệu tự co giãn gọn gàng.
- **Đồng bộ điều khiển với hệ thống Skin:** giữ nguyên màn hình Cài đặt (`Chế độ màu` + `Skin bảng hiệu`), đồng thời sử dụng lại `ChoiceRow` (tự khóa **Cơm nhà** khi chọn bữa **Sáng**) và `SpinButton`.

## v0.4.1 — 2026-12-25

### Sửa lỗi & Cải thiện
- **Cập nhật layout dọc (mobile portrait):** bỏ `ScrollView` ở chế độ màn hình dọc, chuyển sang `VerticalLayout` toàn màn hình (`vertical-stretch: 1` cho `ResultSign`, `min-height: 220px`).

## v0.4.0 — 2026-12-25

### Tính năng mới
- **Hệ thống giao diện (Skin):** bổ sung 4 skin mới (**Mặc định**, **Bình dân**, **Neon**, **Tết**) với bộ mái hiên sọc (`awning.svg`) và hộp bí ẩn (`box-close.png` / `box-open.png`) riêng biệt cho từng phong cách.
- **Gom màn hình Cài đặt:** hợp nhất các tùy chọn cài đặt, chọn giao diện (Skin) và chế độ Sáng/Tối vào một màn hình thống nhất kèm nút quay lại (`back.svg`) và icon cài đặt (`settings.svg`).

### Cải thiện
- **Dọn dẹp & tổ chức lại asset:** chuyển toàn bộ ảnh hộp bí ẩn cũ vào `assets/skins/<skin>/`, loại bỏ các file SVG hộp cũ không còn dùng (`mystery_box_body.svg`, `mystery_box_lid.svg`).
- **Tối ưu theme & bảng màu:** mở rộng `schemes.slint` và `theme.slint` để hỗ trợ chuyển đổi linh hoạt giữa các skin.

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
