<div align="center">

<img src="./docs/icon.png" alt="Lướt Truyện" width="84"/>

**[Lướt Truyện](https://github.com/maxleverup/luottruyen) là ứng dụng đọc truyện tranh Android miễn phí viết bằng Jetpack Compose, tối ưu trải nghiệm cuộn webtoon mượt mà, không quảng cáo và đồng bộ tài khoản cá nhân trực tiếp với web.**

*Kho lưu trữ này chỉ phân phối bản cài đặt APK chính thức (không công khai mã nguồn).*

![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B%20(API%2024%2B)-3ddc84?logo=android&logoColor=white) [![Release v214](https://img.shields.io/badge/release-v214-1a73e8)](https://github.com/maxleverup/luottruyen/releases/tag/v214) ![APK ~2 MB](https://img.shields.io/badge/APK-~2%20MB%20(R8)-brightgreen) ![APK Only](https://img.shields.io/badge/distribution-APK%20Release%20Only-555555)

### Tính năng nổi bật

<div align="left">

-   **Đăng nhập Google cá nhân ngay trong app:** tích hợp cổng đăng nhập Google của web ngay bên trong ứng dụng, tự động nhận và giữ phiên đăng nhập — không cần lấy hay dán cookie thủ công (hỗ trợ **Đăng nhập Google** hoặc **Nhập Cookie**).
-   **Đồng bộ Yêu thích & Lịch sử đọc 2 chiều (Web ↔ App):** tự động tải danh sách truyện đang theo dõi và lịch sử đọc từ tài khoản web về máy khi đăng nhập hoặc mở app, tự đẩy những bộ đã bấm yêu thích / chương mới đọc trên máy lên web, đồng bộ tức thì khi bấm **Tim / Bỏ tim** hoặc xóa lịch sử.
-   **Đọc cuộn liên tục (Webtoon) & Thanh tiến độ:** tự động nối chap tiếp theo liền mạch, hiển thị thanh phần trăm tiến độ đọc, ghi nhớ tức thời đúng chương và vị trí trang đang đọc ngay cả khi thoát app đột ngột.
-   **Thông báo chương mới & Huy hiệu chưa đọc:** tự động kiểm tra chương mới cho các truyện trong danh sách Yêu thích và gắn badge số chương chưa đọc ngay trên bìa truyện.
-   **Tải chương đọc Offline:** tải nhiều chương chạy nền qua Foreground Service, đánh dấu trạng thái đã tải trên từng chương và đọc mượt mà không cần mạng.
-   **Bình luận & Trả lời trực tiếp:** xem danh sách bình luận theo trang và gửi trả lời trực tiếp ngay từ trang chi tiết truyện lẫn trong màn đọc chương (hỗ trợ đặt tên hiển thị tùy chỉnh).
-   **Tìm kiếm & Bộ lọc nâng cao:** lọc kết hợp đa thể loại, điểm đánh giá tối thiểu và số chương tối thiểu; tự động lưu lại cấu hình lọc cho các lần mở app sau.
-   **Giao diện Material You kính mờ & Chế độ đọc sách:** thanh điều hướng đảo nổi kính mờ, **Chế độ đọc sách** nền kem vàng dịu mắt, hiệu ứng pill Gold nổi bật cho truyện đánh giá cao.
-   **Sao lưu JSON, Tự đồng bộ nguồn & Cập nhật OTA:** xuất/nhập toàn bộ dữ liệu (phiên đăng nhập, yêu thích, lịch sử đọc), tự động nhận thông báo khi nguồn đổi tên miền và cập nhật APK mới ngay trong app.

</div>

### Hiệu năng & Tối ưu tài nguyên

<div align="left">

-   **Dung lượng cài đặt siêu nhẹ (~2 MB):** bản phát hành bật nén R8 toàn phần (`isMinifyEnabled` + `isShrinkResources` + `isCrunchPngs`), loại bỏ toàn bộ mã và tài nguyên thừa so với ~19 MB ở bản chưa nén.
-   **Giao diện gốc Jetpack Compose + Material 3:** không nhúng framework web nặng nề, cuộn danh sách bìa 3 cột và đọc ảnh dài mượt mà ngay trên thiết bị cấu hình thấp.
-   **Bộ nhớ đệm ảnh có giới hạn:** Coil `ImageLoader` giới hạn chặt **48 MB** RAM cache và **80 MB** disk cache (tự dọn theo LRU) để tránh phình bộ nhớ khi đọc nhiều chương liên tục.
-   **Lưu vị trí đọc đồng bộ tức thời:** ghi vị trí chương/trang trực tiếp bằng `SharedPreferences.commit()` để không bị mất trang đang đọc khi hệ điều hành đóng app đột ngột.

</div>

### Ảnh chụp màn hình

<div align="center">
    <img src="./docs/screenshots/01-home.jpg" alt="Trang chủ — Mới cập nhật" width="250"/>
    <img src="./docs/screenshots/02-favorites.jpg" alt="Yêu thích — Đồng bộ 2 chiều với web" width="250"/>
    <img src="./docs/screenshots/03-history.jpg" alt="Lịch sử đọc gần đây" width="250"/>
    <img src="./docs/screenshots/04-detail.jpg" alt="Chi tiết truyện & danh sách chương" width="250"/>
    <img src="./docs/screenshots/05-reader.jpg" alt="Trình đọc Webtoon & tiến độ" width="250"/>
</div>

### Tải xuống & Cài đặt

Tải bản cài đặt APK mới nhất từ **[GitHub Releases](https://github.com/maxleverup/luottruyen/releases/tag/v214)**:

<div align="left">

-   **Android APK (`v214`):** [`app-release.apk`](https://github.com/maxleverup/luottruyen/releases/download/v214/app-release.apk) — yêu cầu **Android 7.0 (API 24) trở lên**.
-   **Hướng dẫn nhanh:**
    1. Tải và cài đặt `app-release.apk` (cấp quyền cài đặt từ nguồn này nếu Android yêu cầu).
    2. Mở app → chạm biểu tượng **Cài đặt** (bánh răng) → chọn **Đăng nhập Google** để đăng nhập tài khoản cá nhân và tự động đồng bộ truyện yêu thích.
    3. Chọn bộ truyện bất kỳ và bắt đầu đọc.

</div>

### Lịch sử phiên bản

<div align="left">

-   **`v214` (2026-12-08):** sửa lỗi mất kết nối sau khi đăng nhập Google trên mạng `4G+`/Cloudflare (khớp User-Agent WebView + tự dọn cookie lỗi + nút **Thử lại**); thêm đồng bộ **Lịch sử đọc truyện 2 chiều** (Web ↔ App); bỏ đăng nhập tài khoản khách, chỉ giữ **Đăng nhập Google** và **Nhập Cookie**.
-   **`v213` (2026-12-06):** hỗ trợ đăng nhập tài khoản Google cá nhân trực tiếp trong app qua cổng web; bổ sung đồng bộ danh sách truyện yêu thích 2 chiều (Web ↔ App); cập nhật nguồn mặc định sang `https://luottruyen999.com`.
-   **`v212` (2026-09-15):** sửa lỗi không thể chuyển chương khi đọc; thêm Debug Pill hỗ trợ tạo bản báo cáo lỗi.
-   **`v174` (2026-08-31):** bật R8 minify & shrink resources giúp giảm mạnh dung lượng APK và mức chiếm dụng RAM.

</div>

### Miễn trừ trách nhiệm (DMCA)

<div align="left">

Ứng dụng chỉ đóng vai trò trình đọc hiển thị nội dung công khai từ nguồn web do người dùng cấu hình, không lưu trữ hay phân phối bất kỳ dữ liệu truyện tranh nào trên máy chủ riêng. Mọi yêu cầu liên quan đến bản quyền (DMCA) vui lòng liên hệ trực tiếp với chủ sở hữu trang web lưu trữ nội dung gốc.

</div>

</div>
