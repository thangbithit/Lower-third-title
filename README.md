<p align="center">
  <img src="previews/icon.png" width="120" alt="Bảng Tin">
</p>

<h1 align="center">Bảng Tin Tự Động — phụ đề thời sự 9:16</h1>

<p align="center">
Công cụ tạo <b>bảng tin lower-third</b> (dải xanh + băng vàng dọc) cho video dọc 1080×1920,<br>
dựng lại đúng thiết kế PowerPoint gốc của kênh <b>Để Thắng Kể Bạn Nghe</b>.
</p>

<p align="center">
Chạy hoàn toàn trong trình duyệt · Không cần cài đặt · Không cần mạng · Font tiếng Việt nhúng sẵn
</p>

---

![Bảng tin 3 dòng](previews/01-banner-3-dong.png)

## Vì sao dùng cái này thay PowerPoint

Bạn chỉ cần **dán văn bản** — phần dàn trang, cỡ chữ, khoảng cách dòng, hiệu ứng đều tự động:

- **Mỗi dòng trống = một tin mới.** Mỗi `# NHÃN` = mở mục mới (băng vàng đổi nhãn, hiệu ứng chạy lại).
- **Tự chọn cỡ chữ**: tin 1 dòng tự phóng to phủ ~95% bề rộng banner; tin nhiều dòng tự thu vừa ô.
- **Căn theo thân chữ không dấu** — dấu tiếng Việt (mũ, sắc, hỏi, ngã, nặng) vươn đều vào lề trên/dưới nên chữ không bị đẩy lệch xuống.
- **Giãn dòng thông minh**, dấu câu dòng dưới không bao giờ chạm chữ dòng trên.
- **Hiệu ứng đúng video gốc**: dải vàng quét xuống → banner trượt vào → băng dọc rơi xuống → chữ trượt vào; **dòng sau trễ 0,2 giây**.
- **Mỗi tin đúng 10 giây**: 1 tin = 10s, 2 tin = 20s, 3 tin = 30s.
- **Màu chuẩn bản gốc**: xanh `#2B496B`, vàng `#DCDD1E`.
- **Xuất file**: PNG khung hiện tại · ZIP từng tin · chuỗi PNG cả hiệu ứng (12–60 fps) · **video 60fps MP4/H.264**.
- **Lưu / nạp cấu hình** (`.json`) để mang nội dung + thiết lập sang máy khác.

## Công nghệ

Toàn bộ công cụ là **một file `index.html` tự chứa** (HTML + CSS + JS + font Bahnschrift base64).
Không build, không dependency, không gọi API ngoài — tải xong là chạy, kể cả offline.

## Dùng thế nào

**Trên web (khuyên dùng):** mở link Vercel của bạn bằng **Chrome hoặc Edge**.

**Trên máy, không cần mạng:** tải `index.html` về rồi nhấp đúp — chạy y như vậy.

> Safari thiếu hộp thoại "Lưu thành…" (file tự tải về Downloads) và ghi video kém ổn định hơn.

## Deploy lên Vercel

1. Đưa thư mục này lên GitHub.
2. Vào <https://vercel.com/new> → **Import Git Repository** → chọn repo.
3. Framework Preset: **Other**. Build Command: *để trống*. Output Directory: *để trống*.
4. **Deploy** → nhận link `https://<tên>.vercel.app`. Mỗi lần `git push` Vercel tự deploy lại.

Hoặc dùng CLI:

```bash
npm i -g vercel
vercel          # lần đầu: đăng nhập + tạo project
vercel --prod   # đẩy bản chính thức
```

## Đưa lên GitHub

```bash
git init
git add .
git commit -m "Bảng Tin Tự Động"
git branch -M main
git remote add origin https://github.com/<TÀI-KHOẢN>/<TÊN-REPO>.git
git push -u origin main
```

## Link preview khi chia sẻ

`index.html` đã có sẵn thẻ **Open Graph** + **Twitter Card** trỏ tới `og-image.png` (1200×630).
Dán link vào Facebook, Zalo, Messenger, Telegram, Discord… sẽ hiện ảnh preview kèm tiêu đề.

> Khi đổi domain, nhớ cập nhật `og:url`, `og:image`, `canonical` trong `index.html`.

## Cấu trúc

```
index.html           toàn bộ công cụ (HTML + CSS + JS + font base64)
og-image.png         ảnh preview 1200×630 khi chia sẻ link
favicon-32.png       icon tab trình duyệt
icon-192.png         icon Android / PWA
apple-touch-icon.png icon khi lưu ra màn hình chính iOS
HUONG-DAN.md         hướng dẫn sử dụng chi tiết (tiếng Việt)
vercel.json          cấu hình static + cache header
previews/            ảnh xem trước dùng trong README
robots.txt, LICENSE
```

## Lưu ý

- **HTTPS** là bắt buộc để hộp thoại "Lưu thành…" hoạt động — Vercel/GitHub Pages tự cấp.
- **Cài đặt lưu theo từng trình duyệt/thiết bị** (localStorage), không đồng bộ giữa các máy.
  Muốn chuyển: **"Lưu cấu hình (.json)"** → **"Nạp cấu hình…"**.
- **Quay video là ghi realtime**: video 30 giây mất 30 giây để ghi, nên giữ tab ở foreground.
- Muốn chạy bộ test tự động: mở `/#selftest`.

## Giấy phép

MIT — xem [LICENSE](LICENSE).
