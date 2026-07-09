# Dashboard Báo cáo vĩ mô Việt Nam T6/2026

Đây là bản static web có thể deploy trực tiếp lên Vercel.

## Cấu trúc file

```text
bcvm_t6_2026_vercel_deploy/
├── index.html
├── package.json
├── vercel.json
└── README.md
```

## Cách deploy nhanh lên Vercel

### Cách 1: Kéo-thả trực tiếp

1. Giải nén file ZIP.
2. Vào Vercel Dashboard.
3. Chọn **Add New → Project** hoặc **Deploy**.
4. Kéo cả thư mục `bcvm_t6_2026_vercel_deploy` lên Vercel.
5. Framework Preset: chọn **Other** nếu được hỏi.
6. Build Command: để trống.
7. Output Directory: để trống hoặc dùng root mặc định.
8. Deploy.

### Cách 2: Đưa lên GitHub rồi import vào Vercel

1. Giải nén ZIP.
2. Tạo repository GitHub mới.
3. Upload toàn bộ file trong thư mục này.
4. Vào Vercel → **Add New Project**.
5. Import repository.
6. Framework Preset: **Other**.
7. Build Command: để trống.
8. Output Directory: để trống.
9. Deploy.

## Ghi chú

- File chính là `index.html`.
- Biểu đồ sử dụng ECharts qua CDN, vì vậy cần kết nối internet khi mở trang.
- Đây là dashboard tĩnh, không cần backend.
