# PQM Camera

Ứng dụng Android chụp ảnh hiện trường có dấu thời gian, tọa độ GPS, địa chỉ và
bản đồ mini độc lập, theo phong cách kính mờ. Offline-first, không tài khoản,
không quảng cáo.

- Package: `com.pqm.camera`
- Phiên bản: **1.0.1** (versionCode 2)
- Yêu cầu: Android 8.0+ (API 26)
- Tải APK: [GitHub Releases](https://github.com/PhamQuangMien/pqm_camera/releases/latest)

## Thay đổi 1.0.1

- Bản đồ mini tách khỏi bảng thông tin, mặc định ở góc trên trái và có thể đổi
  sang phải trong Cài đặt → Dấu ảnh. Kích thước mặc định 30% chiều rộng.
- Thêm vòng hướng nhìn camera và cụm zoom nhanh 0.5x / 1.0x / 2x.
- Bỏ màn hình Bản đồ ảnh; thanh điều hướng còn Camera, Thư viện, Cài đặt.
- Sắp xếp lại Cài đặt: Dấu ảnh, Cập nhật, Giao diện, Camera, GPS, Lưu trữ,
  Giới thiệu; rút gọn phần Giới thiệu.
- Nút **Cập nhật** tự kiểm tra và tải bản mới, sau đó thông báo để bạn xác nhận
  cài đặt với Android. Tự động kiểm tra 24 giờ vẫn chỉ kiểm tra.

## Cài đặt

1. Tải `pqm-camera-v1.0.1.apk` từ Releases.
2. Cho phép cài ứng dụng từ nguồn này và xác nhận với Android.
3. Cấp quyền camera; quyền vị trí có thể bỏ qua (khi đó ảnh không có tọa độ).

SHA-256 của APK 1.0.1:

```text
7ef167a5396952a7f4261e580e08f8fd0e4c1a1b5590a40db04b37f69dda0238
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
