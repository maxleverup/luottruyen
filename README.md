# Lướt Truyện (`com.maxleverup.luottruyen`)

[![Latest Release](https://img.shields.io/github/v/release/maxleverup/luottruyen?label=Phiên%20bản%20mới%20nhất&color=1A73E8)](https://github.com/maxleverup/luottruyen/releases/latest)
[![Android](https://img.shields.io/badge/Android-7.0%2B%20(API%2024%2B)-3DDC84?logo=android&logoColor=white)](https://github.com/maxleverup/luottruyen/releases/latest)
[![Download APK](https://img.shields.io/badge/Tải%20xuống-APK%20v213-2E7D32?logo=github&logoColor=white)](https://github.com/maxleverup/luottruyen/releases/download/v213/app-release.apk)

Ứng dụng đọc truyện tranh Android gốc viết bằng **Kotlin + Jetpack Compose (Material 3)**, tối ưu tốc độ tải ảnh và dung lượng cài đặt siêu nhẹ (~2 MB sau khi nén R8), mang lại trải nghiệm đọc cuộn webtoon liên tục mượt mà không quảng cáo.

---

## Tính năng nổi bật

- **Đăng nhập Google cá nhân trực tiếp trong app**
  - Mở cổng đăng nhập Google ngay bên trong ứng dụng, tự động nhận phiên đăng nhập mà không cần copy/dán cookie thủ công.
  - Vẫn giữ tùy chọn **Nhập Cookie** và **Sử dụng tài khoản khách** khi cần.
- **Đồng bộ Yêu thích 2 chiều (Web ↔ App)**
  - Tự động tải danh sách truyện đang theo dõi từ tài khoản web về máy khi mở app hoặc vừa đăng nhập.
  - Tự đẩy những bộ đã bấm yêu thích trên máy (nhưng chưa có trên web) lên tài khoản cá nhân, đồng thời đồng bộ tức thì mỗi khi bấm **Yêu thích / Bỏ yêu thích**.
- **Đọc cuộn liên tục (Webtoon)**
  - Tự động nối tiếp chương mới khi cuộn hết chương hiện tại.
  - Ghi nhớ chính xác vị trí chương và trang đang đọc ngay cả khi thoát app đột ngột.
- **Tải chương đọc Offline**
  - Tải nhiều chương chạy nền qua Foreground Service, đọc lại bất cứ lúc nào không cần mạng.
- **Thông báo chương mới**
  - Tự động kiểm tra chương mới cho các truyện trong danh sách Yêu thích và gắn huy hiệu (badge) số chương chưa đọc ngay trên bìa truyện.
- **Bình luận & Trả lời trực tiếp**
  - Đọc và gửi bình luận trả lời ở cả trang chi tiết truyện lẫn trong trình đọc chương (hỗ trợ đặt tên hiển thị tùy chỉnh).
- **Tìm kiếm & Bộ lọc nâng cao**
  - Lọc theo nhiều thể loại cùng lúc, điểm đánh giá tối thiểu và số chương tối thiểu; lưu tự động cho các lần mở app sau.
- **Giao diện tối ưu đọc lâu**
  - Thanh điều hướng đảo nổi kính mờ, **Chế độ đọc sách** nền kem vàng dịu mắt, hiệu ứng pill Gold nổi bật cho truyện đánh giá cao.
- **Sao lưu, Đồng bộ nguồn & Cập nhật tự động**
  - Xuất/nhập toàn bộ dữ liệu (phiên đăng nhập, yêu thích, lịch sử đọc) ra file JSON.
  - Tự phát hiện khi nguồn truyện đổi tên miền và thông báo cập nhật phiên bản mới ngay trong app.

---

## Tải xuống & Cài đặt

1. Tải bản mới nhất tại trang **[Releases](https://github.com/maxleverup/luottruyen/releases/latest)** (hoặc tải trực tiếp **[app-release.apk (v213)](https://github.com/maxleverup/luottruyen/releases/download/v213/app-release.apk)**).
2. Mở file `.apk` trên thiết bị Android **7.0 (API 24) trở lên** và cấp quyền cài đặt từ nguồn này nếu hệ thống yêu cầu.
3. Mở app → nhấn biểu tượng **Cài đặt** (bánh răng) → chọn **Đăng nhập Google** để đăng nhập tài khoản cá nhân và đồng bộ truyện yêu thích.

---

## Lịch sử phiên bản

### `v213` (2026-12-06)
- Hỗ trợ **đăng nhập tài khoản Google cá nhân** trực tiếp trong app qua cổng web.
- Bổ sung **đồng bộ Yêu thích 2 chiều** giữa tài khoản web và máy (tải từ web xuống, đẩy truyện trên máy lên web, đồng bộ ngay khi bấm tim/bỏ tim).
- Cập nhật nguồn mặc định sang `https://luottruyen999.com` và tối ưu R8 code/resource shrinking.

### `v212` (2026-09-15)
- Sửa lỗi không thể chuyển chương khi đọc.
- Thêm **Debug Pill** hỗ trợ ghi log và tạo bản báo cáo lỗi.

### `v174` (2026-08-31)
- Bật **R8 minify & shrink resources** cho bản release, giảm mạnh dung lượng APK và mức chiếm dụng RAM.

---

## Lưu ý

Ứng dụng chỉ đóng vai trò trình đọc và đồng bộ cá nhân hóa từ nguồn web người dùng cấu hình, không lưu trữ hay phát tán nội dung truyện trên máy chủ riêng.
