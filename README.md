# Chống nhìn trộm

Ứng dụng Android phát hiện người lạ nhìn vào màn hình và che màn hình lại.
Mọi xử lý nhận diện đều chạy trong máy, không gửi dữ liệu đi đâu.

## Tính năng
- Nhận diện chủ máy bằng khuôn mặt (YuNet và SFace)
- Hỗ trợ đeo khẩu trang, người tin cậy, mở khoá bằng bàn tay
- Màn che đặt mật khẩu 4 số, có câu hỏi thành phố để khôi phục
- Chế độ chỉ cảnh báo, chọn app cần bảo vệ, tiết kiệm pin

## Cần có trước khi build
Đặt các file model vào `app/src/main/assets/`:
- `yunet.onnx`
- `sface.onnx`
- `hand_landmarker.task`

## Build
Yêu cầu JDK 17 và Android SDK 34.

    gradle assembleDebug

File APK nằm trong `app/build/outputs/apk/debug/`.
