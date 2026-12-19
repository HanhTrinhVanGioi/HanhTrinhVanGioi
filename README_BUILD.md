# Hướng dẫn Build APK – HÀNH TRÌNH VẠN GIỚI

Trạng thái hiện tại: **Phase 1 – Foundation** (chưa có file `.apk` hoặc `.zip` được tạo sẵn trong môi trường này).

## Yêu cầu môi trường
- Godot 4.3+ (bản chuẩn + Export Templates cho Android).
- JDK 17 (`JAVA_HOME`).
- Android SDK (`ANDROID_SDK_ROOT` hoặc `ANDROID_HOME`).
- Với bản Release: cấu hình keystore trong `export_presets.cfg` hoặc Editor Export.

## Chạy kiểm thử Phase 1
```bash
godot --headless --path . --script res://tests/unit/phase1_smoke_test.gd
