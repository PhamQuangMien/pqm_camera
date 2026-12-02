# PQM Camera

Ứng dụng Android chụp ảnh hiện trường, đóng dấu thời gian, tọa độ GPS, địa chỉ và
bản đồ mini theo phong cách kính mờ. Offline-first, không tài khoản, không quảng cáo.

## Tải ứng dụng

- **APK mới nhất:** <https://github.com/PhamQuangMien/pqm_camera/releases/latest>
- Yêu cầu: Android 8.0+ (API 26), package `com.pqm.camera`.
- Phiên bản, SHA-256 và ghi chú phát hành: xem GitHub Release hoặc
  [`update.json`](update.json).

## Tính năng

- CameraX: camera trước/sau, flash, hẹn giờ, tỷ lệ 4:3/16:9/1:1, lưới, zoom,
  lấy nét, EV, nút âm lượng.
- Dấu kính mờ: ngày giờ, địa chỉ, GPS, sai số, bản đồ mini; chỉnh kích thước,
  cỡ chữ, độ mờ, màu, vị trí, bố cục; preset và khôi phục mặc định.
- Lưu ảnh gốc JPEG + EXIF và ảnh đóng dấu vào MediaStore; thư viện nhóm ngày,
  tìm kiếm, lọc, chia sẻ, xóa, tạo lại dấu.
- **Bản đồ ảnh**: tab Bản đồ ghim mọi ảnh có tọa độ, cụm ghim, lọc ngày và mở
  thẳng ảnh từ ghim; bản đồ mini trên ảnh dùng nhiều nguồn tile dự phòng.
- GPS trung thực (không giả tọa độ), la bàn dùng cảm biến, bản đồ OpenStreetMap.

## Cập nhật

Ứng dụng đọc `update.json` từ GitHub Releases, kiểm tra `versionCode`, package,
SHA-256 và chứng chỉ ký trước khi mở trình cài xác nhận của Android. Không cài
ngầm. Bản debug không nhận cập nhật.

## Quyền riêng tư

Ảnh và metadata chỉ nằm trên thiết bị; chia sẻ ảnh có GPS có thể lộ vị trí.
Không telemetry, không quảng cáo, không tải ảnh lên máy chủ.

## Phạm vi repository

Repository công khai này chỉ chứa README, `update.json` và APK trong GitHub
Releases. **Mã nguồn và khóa ký không được công bố.**
