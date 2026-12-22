# Firmware Hub - luot.org

Trang nạp firmware trực tuyến qua USB-C (esp-web-tools / Web Serial).

## Sản phẩm hiện có
- **Pomodoro AI Chat Bot** (v1.0.0): ESP32-S3 tím XH-S3E-AI_V1.0, OLED 0.96 inch (128x64), 16MB Flash.

## Thêm sản phẩm mới (không sửa HTML)
1. Chép các file .bin sạch vào `firmware/<slug>/v1.0.0/` (tuyệt đối không đưa file `nvs`).
2. Tạo `manifests/<slug>-update.json` (path tương đối từ `manifests/`, offset hệ thập phân).
3. Thêm 1 mục mới vào mảng JSON trong `products.json`, commit & push lên GitHub.
