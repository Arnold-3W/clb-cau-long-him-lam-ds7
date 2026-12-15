# CLB Cầu Lông Him Lam – Đường Số 7

Landing page giới thiệu Câu lạc bộ Cầu Lông Him Lam – Đường Số 7, Phường Tân Hưng, TP.HCM.

Sinh hoạt mỗi sáng **5:30 – 7:00**, hằng ngày. Khởi đầu ngày mới với năng lượng, sức khỏe và bạn bè.

## Nội dung trang
- Hero giới thiệu + chỉ số nổi bật
- 7 lợi ích của việc dậy sớm chơi cầu lông
- Video thực tế tại sân
- Lịch tập & địa điểm
- Thư viện ảnh
- Cảm nhận thành viên
- Thông tin liên hệ / tham gia

## Cấu trúc
```
index.html      # Trang chính
styles.css      # Giao diện
images/         # Hình ảnh (site/ = hero, giới thiệu, lịch tập; gallery/<chủ-đề>/ = thư viện ảnh)
assets/         # Video (club-video.mp4, warmup-stretching.mp4) – file lớn, giữ nguyên đường dẫn
```

## Triển khai (Vercel)
Đây là trang tĩnh (HTML/CSS), không cần build. Trên Vercel:
1. Import repo này.
2. Framework Preset: **Other**.
3. Build Command: để trống. Output Directory: để trống (mặc định gốc repo).
4. Deploy.
