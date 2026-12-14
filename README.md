# Route Manager

Ứng dụng **tối ưu lộ trình & quản lý giao hàng đa điểm** dành cho tài xế và điều phối viên tại Việt Nam (Android & Windows PC), hoạt động mượt ngay cả khi ngoại tuyến (offline-first).

- **Tải bản mới nhất:** https://github.com/Clow295/route-manager-releases/releases/latest
- **Kênh cập nhật tự động (OTA):** https://github.com/Clow295/route-manager-releases/releases/latest/download/latest.json

---

## Hệ thống làm được gì?

### 1. Tối ưu tuyến đường nhiều điểm dừng (TSP)
- Tự động sắp xếp thứ tự giao hàng ngắn nhất từ điểm xuất phát (GPS, địa chỉ hoặc ghim trực tiếp trên bản đồ) bằng thuật toán **Nearest Neighbor + 2-Opt (hỗ trợ đường 1 chiều) + Or-Opt**.
- Tính khoảng cách & tuyến đường thực tế qua **OSRM**, tự động chuyển sang dự phòng ngoại tuyến (Haversine) khi mất mạng.
- Báo cáo trực quan **Trước / Sau tối ưu** (số km và phút tiết kiệm được) và hỗ trợ **Tối ưu lại từ vị trí GPS hiện tại** khi thay đổi lộ trình giữa chừng.

### 2. Bản đồ trực quan & Điều phối ngoài đường
- Bản đồ tương tác mượt với 3 lớp nền (**Bản đồ tối**, **Tiêu chuẩn**, **Vệ tinh**), giao diện thích ứng **Tối / Sáng ngoài trời / Theo hệ thống**.
- Chạm/nhấn giữ bất kỳ vị trí nào trên bản đồ để thả ghim thêm điểm giao hoặc đổi điểm xuất phát; mở dẫn đường đa điểm trực tiếp sang **Google Maps** theo phương tiện (**Xe máy / Ô tô**).
- **3 chế độ điều phối khi đang xem Google Maps:**
  - Thanh thông báo 3 nút thao tác nhanh (`Đã giao ✓`, `Điểm tiếp →`, `Gọi khách`).
  - Nút nổi bong bóng (Overlay) mở rộng 1 chạm ngay trên màn hình Google Maps.
  - **Geofencing** tự động thông báo gọn khi bạn đến gần điểm giao hàng.
- **Hướng dẫn sử dụng tương tác 12 bước** (làm tối nền + khoét sáng + đánh số + bàn tay chỉ trỏ), mở lại bất cứ lúc nào trong menu bên trái.

### 3. Quản lý đơn hàng & Excel tiếng Việt linh hoạt
- Nhập/xuất **Excel (`.xlsx`)** hỗ trợ đầy đủ tiếng Việt có dấu, 6 cột chuẩn mặc định, cột mở rộng và **cột tùy chỉnh động (Dynamic Schema)**.
- Ghi nhận trạng thái đơn theo thời gian thực ngay vào SQLite cục bộ (chống mất dữ liệu khi hệ điều hành tắt app chạy nền).

### 4. Đồng bộ 24/7, Sao lưu & Tự cập nhật OTA
- **Đồng bộ đa thiết bị (PC ↔ Android):** hỗ trợ **Cloudflare D1** (Delta Sync 24/7) và **Firebase Firestore** (sao lưu đám mây), giải quyết xung đột theo Last-Write-Wins.
- **Sao lưu & khôi phục `.zip` cục bộ** (kèm chia sẻ tệp trực tiếp từ điện thoại).
- **Cập nhật trực tuyến trong app (OTA):** tự kiểm tra bản mới khi mở ứng dụng, tải APK có thanh tiến độ `%`, xác thực **SHA-256** và cài đè giữ nguyên 100% dữ liệu.

---

## Tech Stack

| Thành phần | Công nghệ sử dụng |
| :--- | :--- |
| **Lõi nghiệp vụ dùng chung (Shared Core)** | **Rust** (`route-core`), **SQLite (WAL)**, **UniFFI** (FFI bindings), `calamine` & `rust_xlsxwriter` (Excel), `zip` (backup), TSP Solver (NN + Asymmetric 2-Opt + Or-Opt) |
| **Ứng dụng Android** | **Kotlin**, **Jetpack Compose (Material 3)**, **MapLibre Native**, **DataStore**, Foreground Service + Geofencing + System Alert Window Overlay, **FileProvider OTA Updater** |
| **Ứng dụng Windows PC** | **Tauri v2**, **TypeScript**, **Vite**, **MapLibre GL JS**, **Vitest** |
| **Bản đồ & Định tuyến** | **OpenFreeMap** (vector dark/standard), **Esri World Imagery** (satellite), **OSRM** (routing & distance matrix), **Nominatim** (geocoding) |
| **Đồng bộ & Lưu trữ Cloud** | **Cloudflare Workers + D1** (TypeScript, Delta Sync API), **Firebase Firestore REST** |
| **Phát hành & CI/CD** | **GitHub Releases**, ký số APK (`apksigner` v2/v3), manifest `latest.json` + kiểm tra toàn vẹn **SHA-256** |

---

## Cài đặt nhanh trên Android

1. Vào trang [**Releases mới nhất**](https://github.com/Clow295/route-manager-releases/releases/latest) và tải tệp `route-manager-x.y.z.apk`.
2. Mở tệp `.apk` để cài đặt trên điện thoại Android (Android 8.0+ / ABI `arm64-v8a` & `armeabi-v7a`).
3. Từ các phiên bản sau, mở app sẽ tự hiện hộp thoại **Cập nhật ngay** — chỉ cần bấm 1 lần để tự tải và cài đè mà không mất dữ liệu tuyến đường.

> *Kho này chỉ phân phối các bản build phát hành công khai chính thức của Route Manager.*
