# PQM Camera

Ứng dụng Android chụp ảnh hiện trường có dấu thời gian, tọa độ GPS, địa chỉ và
bản đồ theo phong cách kính mờ. Offline-first, không tài khoản, không quảng cáo.

- Package: `com.pqm.camera`
- Phiên bản: **1.0.0** (versionCode 1)
- Yêu cầu: Android 8.0+ (API 26)
- Tải APK: [GitHub Releases](https://github.com/PhamQuangMien/pqm_camera/releases/latest)

## Cài đặt

1. Tải `pqm-camera-v1.0.0.apk` từ Releases.
2. Cho phép cài ứng dụng từ nguồn này và xác nhận với Android.
3. Cấp quyền camera; quyền vị trí có thể bỏ qua (khi đó ảnh không có tọa độ).

SHA-256 của APK 1.0.0:

```text
b87e0e741767693f498a43cd9a7963b92e225023e88530aaa08d480a36b39840
```

## Cập nhật

Ứng dụng đọc `releases/latest`, tải `update.json`, kiểm tra `versionCode`,
`packageName`, SHA-256 và chữ ký APK trước khi mở trình cài xác nhận của Android.
Bản debug không nhận cập nhật.

`update.json` trong repo và trong Release có cùng nội dung. Mỗi bản mới phải tăng
`versionCode`, ký bằng cùng keystore và cập nhật `apkName`/`sha256`/`versionName`.

## Ghi chú

- Ảnh và metadata chỉ nằm trên thiết bị; chia sẻ ảnh có GPS có thể lộ vị trí.
- Bản đồ dùng tile OpenStreetMap và cần mạng; chưa có tile offline.
- Repo này chỉ chứa README và `update.json`; APK nằm trong GitHub Releases.
  Mã nguồn không được phát hành ở đây.
