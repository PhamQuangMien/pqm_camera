# PQM Camera 2.0

Ứng dụng Android chụp ảnh hiện trường chuyên nghiệp: đóng dấu thời gian, GPS,
địa chỉ, bản đồ mini và công việc theo phong cách kính mờ. Offline-first, không
tài khoản, không quảng cáo, không telemetry.

## Tải ứng dụng

- **APK mới nhất:** <https://github.com/PhamQuangMien/pqm_camera/releases/latest>
- Yêu cầu: Android 8.0+ (API 26), package `com.pqm.camera`.
- Phiên bản, SHA-256 và ghi chú phát hành: xem GitHub Release hoặc
  [`update.json`](update.json).

## Tính năng chính

- **Camera chuyên nghiệp:** camera trước/sau, flash, hẹn giờ, tỷ lệ 4:3/16:9/1:1,
  lưới, zoom, lấy nét, EV, nút âm lượng; hàng đợi chụp bền, không mất ảnh khi
  xoay máy hoặc ứng dụng bị đóng.
- **Watermark 2.0:** 4 mẫu dấu (Kính tối giản, Kính bản đồ, Hiện trường chuyên
  nghiệp, Dấu thời gian gọn), ngày/giờ riêng, công việc, số thứ tự, mã ảnh, múi
  giờ, logo tùy chỉnh; preset import/export JSON.
- **Công việc:** tạo/sửa/đóng/lưu trữ, chọn trước khi chụp, đánh số ảnh không
  trùng, thống kê, lọc và xuất theo công việc.
- **Bản đồ:** tab bản đồ ghim ảnh, cụm ghim, lọc ngày; bản đồ mini trên ảnh dùng
  nhiều nguồn tile dự phòng và cache trên đĩa.
- **Offline nghiêm ngặt:** chặn tile/geocoder qua mạng; ảnh, GPS và xuất dữ liệu
  vẫn hoạt động.
- **Xuất dữ liệu:** PDF báo cáo A4, CSV, XLSX, KML, GeoJSON, ZIP kèm manifest và
  SHA-256; cảnh báo dữ liệu GPS.
- **Sao lưu/khôi phục:** qua SAF, có manifest/checksum, merge theo UUID, không
  ghi đè ảnh hiện có.
- **Riêng tư:** ảnh và metadata chỉ nằm trên thiết bị; không tải ảnh lên máy chủ.

## Cập nhật

Ứng dụng đọc `update.json` từ GitHub Releases, kiểm tra `versionCode`, package,
SHA-256 và chứng chỉ ký trước khi mở trình cài xác nhận của Android. Không cài
ngầm. Bản debug không nhận cập nhật.

## Phạm vi repository

Repository công khai này chỉ chứa README, `update.json` và APK trong GitHub
Releases. **Mã nguồn và khóa ký không được công bố.**
