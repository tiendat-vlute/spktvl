# SPKT VR Viewer

Dự án web tĩnh để xem file `.glb` trên điện thoại. Sau khi deploy lên GitHub Pages, bạn chỉ cần mở `qr.html` để tạo mã QR và quét bằng điện thoại là xem được ngay.

## Cấu trúc

- `index.html`: trang xem mô hình 3D/VR
- `qr.html`: trang tạo mã QR dẫn tới `index.html`
- `assets/spkt.glb`: file mô hình của bạn
- `.nojekyll`: giúp GitHub Pages phục vụ file tĩnh ổn định hơn

## Cách dùng với GitHub

### 1) Tạo repo mới
Ví dụ tên repo: `spkt-vr-viewer`

### 2) Upload toàn bộ file trong thư mục này lên repo
Giữ nguyên cấu trúc thư mục.

### 3) Bật GitHub Pages
- Vào **Settings** → **Pages**
- Ở mục **Build and deployment**
- Chọn **Deploy from a branch**
- Chọn branch `main` và folder `/ (root)`
- Save

GitHub sẽ tạo cho bạn một link dạng:

`https://TEN_GITHUB_USERNAME.github.io/spkt-vr-viewer/`

### 4) Tạo QR
Mở:

`https://TEN_GITHUB_USERNAME.github.io/spkt-vr-viewer/qr.html`

Sau đó quét QR bằng điện thoại để mở:

`https://TEN_GITHUB_USERNAME.github.io/spkt-vr-viewer/index.html`

## Gợi ý

- Nên mở bằng Chrome trên Android hoặc Safari/Chrome trên iPhone.
- Nếu điện thoại hỗ trợ WebXR, bạn có thể bấm biểu tượng kính để vào VR.
- Nếu chỉ muốn xem mô hình 3D bình thường, vẫn dùng được mà không cần kính VR.

## Tuỳ chỉnh nhanh

### Thay model khác
Chỉ cần thay file:

`assets/spkt.glb`

và giữ nguyên tên file.

### Đổi nền hoặc vị trí model
Sửa trong `index.html` các dòng:

- `a-sky color="..."`
- `a-plane color="..."`
- `id="model" position="0 0 -3"`
- `id="model" scale="1 1 1"`

## Lưu ý

Nếu model quá to hoặc quá nhỏ, chỉnh thuộc tính `scale` trong `index.html`.
