# 📰 Bảng Tin Tự Động — Hướng dẫn sử dụng

Công cụ thay thế PowerPoint để làm chữ tóm tắt kiểu thời sự cho video 9:16 (TikTok).
Thiết kế được dựng lại **theo đúng video gốc của bạn** (đo từ khung hình thật): banner navy
`#2B496B` rộng 84.4% chừa vùng UI TikTok, băng dọc vàng `#DCDD1E` tự giãn theo nhãn,
góc bo chéo "1 vuông + 1 bo" như bản gốc, hiệu ứng trượt đúng thứ tự + tốc độ, và font Bahnschrift gốc được nhúng sẵn trong file.

**Cách mở:** mở đường link Vercel của bạn bằng **Chrome hoặc Edge** (tốt nhất).
Không cần cài đặt gì; công cụ chạy hoàn toàn trong trình duyệt. Cài đặt tự lưu trong trình duyệt.

---

## 1. Cấu trúc nội dung: MỤC → TIN

```
# KINH TẾ TỪ ĐỐI TÁC

UNIQLO TĂNG GIÁ TẠI NHẬT BẢN

# GIÁO DỤC QUỐC TẾ

EAST RETAILING ĐẶT GIA CÔNG TẾ PHỔ BIẾN
TẠI CÁC NHÀ MÁY CỦA ĐỐI TÁC TRÊN THẾ GIỚI
```

- **Dòng bắt đầu bằng `#`** = mở **mục mới**. Chữ sau `#` là nhãn băng dọc của mục đó.
  Mỗi lần sang mục mới, băng vàng **rơi lại từ trên xuống với nhãn mới**, banner và chữ
  trong bảng tin chạy lại hiệu ứng — đúng như trong video của bạn.
- **1 dòng trống** = tin mới (banner giữ nguyên, chữ tin cũ mờ dần rồi tin mới trượt vào).
- **Xuống dòng trong một tin** = chủ động ngắt dòng như bạn đang chia tay trong PPT.
- Không có dòng `#` nào → cả video dùng "Nhãn băng dọc (mặc định)" ở ô phía trên.
- Viết thường cũng được — máy tự chuyển IN HOA.

## 2. Hiệu ứng (dựng lại từng khung hình từ video `công thức.mp4` 60fps)

| Mốc | Hiện tượng |
|---|---|
| 0 → 0.92s | **Dải vàng cao bằng cả màn hình quét từ trên xuống** — mép dưới dải trượt xuống tới đáy màn hình, sau đó mép trên trượt xuống và dải khuất dần xuống dưới (đúng "dải vàng đi xuống và biến mất") |
| 0 → 0.70s | **Băng dọc kèm nhãn** trượt từ trên xuống về đúng vị trí, chậm dần rồi dừng |
| 0.44 → 0.96s | **Banner xanh trượt từ trái vào** (bắt đầu ngoài hoàn toàn, chậm dần) |
| 0.64 → 1.14s | **Chữ trượt từ trái vào** (bắt đầu ngoài hoàn toàn) |
| mỗi tin **đúng 10s** | chữ cũ **mờ dần 0.25s** → tin mới trượt vào 0.5s |

**Thời lượng = số tin × 10 giây.** Mặc định mỗi tin hiện đúng **10 giây**, nên:
gõ 1 tin → video **10s**, 2 tin → **20s**, 3 tin → **30s**… Muốn khác thì kéo thanh "Mỗi tin hiện" (3–20s).
Tốc độ hiệu ứng (quét dải vàng, trượt banner, chữ) chỉnh riêng bằng thanh "Tốc độ hiệu ứng".
Nút **"Dải vàng quét khi vào mục"** bật/tắt hiệu ứng dải vàng.

## 3. Hình dạng đúng bản gốc: 1 góc vuông + 1 góc bo

Video của bạn dùng kiểu bo **chéo**: mỗi hình chỉ bo 1 cặp góc đối diện, cặp còn lại vuông:

- **Banner**: góc trên-phải **vuông**, góc dưới-phải **bo 24px**.
- **Băng dọc**: góc trên-phải **bo 24px**, góc dưới-phải **vuông** (đúng như khung hình).

Công cụ mặc định đã đúng như vậy. Muốn đổi: kéo **"Bo góc chéo chính"** (mặc định 24),
**"Bo góc chéo phụ"** (mặc định 0 = vuông), hoặc tick **"Đảo cặp góc chéo"** để lật sang góc đối diện.

## 4. Tự căn chữ (điểm khác PPT)

Máy chọn cỡ chữ lớn nhất vừa banner, tự cân 2 dòng đều nhau, số liệu tính ra nằm ngay dưới
khung nhập (VD: `Tin 1: 55px · 2 dòng`). Nếu có cảnh báo "chữ hơi nhỏ" → nên tách tin ngắn hơn.
File PPT mẫu của bạn là 52px — máy tính ra 52–58px, sát từng tin.

**Chữ được căn theo THÂN CHỮ KHÔNG DẤU (cap band).** Đây là điểm quan trọng: máy đo riêng
phần **thân chữ in hoa** (không tính dấu) rồi đặt phần đó vào **chính giữa** ô xanh. Các dấu
tiếng Việt (mũ, sắc, hỏi, ngã…) vươn lên vào phần lề trên, dấu nặng thụt xuống lề dưới —
nhờ vậy chữ **không bị đẩy lệch xuống** để nhường chỗ cho dấu. Cỡ chữ được chọn sao cho dấu
luôn nằm gọn trong ô, không tràn mép.

**Lớp trên cùng.** Dải vàng dọc (có nhãn như "NHIỄM KÝ 2 SỐNG GIÓ") **luôn nằm trên cùng** —
chữ vàng của bảng tin trượt vào từ bên trái sẽ đi **phía sau** dải vàng, không bao giờ đè lên
nhãn. Đúng như bản gốc: chữ "chui ra" từ sau dải vàng.

**Tin 2 dòng: dòng dưới vào chậm hơn 0,2 giây.** Mỗi dòng trượt vào riêng, dòng thứ 2 (và thứ 3)
khởi động chậm hơn dòng trước đúng **200ms** — tạo nhịp tự nhiên thay vì cả khối cùng lao vào.

**Chừa lề hai bên.** Chữ luôn có một khoảng lùi nhỏ ở mép trái (sau dải vàng) và mép phải
(mặc định 16px) để không dính sát viền ô xanh.

Tỷ lệ này lấy đúng từ video mẫu `TRUMP VỊT QUÈ.mp4` (đo từng khung hình 60fps):

| Chỉ số | Video gốc | Công cụ |
|---|---|---|

| Thân chữ (không dấu) so với tâm ô | — | **lệch 0,0px** |


**Tin 1 dòng LUÔN tự lấp đầy bề rộng.** Khi một tin chỉ có 1 dòng, máy tự tính cỡ chữ theo
số lượng ký tự: câu ngắn → chữ to, câu dài → chữ nhỏ, sao cho dòng đó **phủ ~98% bề rộng khả
dụng** của banner (chỉ dừng lại khi chạm giới hạn chiều cao ô). "Cỡ chữ tối đa" chỉ áp dụng
cho tin **nhiều dòng** — tin 1 dòng không bị giới hạn này.

**Giãn dòng để dấu không chạm nhau.** Với tiếng Việt, dấu hỏi/ngã của dòng dưới có thể vươn
lên chạm chân chữ dòng trên. Máy tự đo đỉnh dấu dòng dưới và đáy dòng trên rồi chèn khoảng hở
tối thiểu — mặc định **14% cỡ chữ**. Giãn dòng được **chặn trên ở ~1,24 × cỡ chữ** (video gốc 1,19) để hai dòng không bị xa quá khi gặp chữ có dấu nặng thụt sâu (Ệ, Ậ…). Chỉnh bằng thanh **"Khoảng cách 2 dòng"** (6–40%).

Muốn thay đổi độ "chặt": kéo **"Độ đầy chữ trong ô"** (mặc định 93%).
Hạ xuống 85–88% nếu muốn chữ thoáng hơn; nâng lên 95–96% nếu muốn chữ to sát viền.

## 5. Xuất file để ghép vào video

| Nút | Dùng khi | Ghi chú |
|---|---|---|
| **PNG khung hiện tại** | cần 1 ảnh tĩnh tại đúng thời điểm đang xem | |
| **PNG từng tin (.zip)** | muốn mỗi tin một ảnh tĩnh (đã hiện chữ xong) | nhanh, gọn nhất; có cả tin các mục |
| **Chuỗi PNG cả hiệu ứng (.zip)** | cần trọn hiệu ứng trượt/fade với nền trong suốt | chọn fps (12–30); fps càng thấp file càng nhẹ |
| **Quay video (WebM/MP4)** | muốn 1 file video cắm thẳng vào timeline | ghi realtime đúng độ dài hiệu ứng |

**Chọn "Nền khi xuất":**
- *Trong suốt* — ghép đè trực tiếp lên video (PNG và WebM trên Chrome/Edge giữ được độ trong suốt).
- *Xanh lá (#10E26F)* — đúng màu phông xanh trong video gốc của bạn; nếu trình dựng phim không
  nhận trong suốt, xuất nền này rồi key/chroma để xóa nền.
- *Đen / Trắng* — cho mục đích khác.

**Ghép vào CapCut/Premiere/DaVinci:** nhập file → đặt lớp **trên cùng** video chính →
PNG/video trong suốt để chế độ hòa trộn thường; nếu dùng nền xanh thì bật Chroma Key, chỉnh
giới hạn màu để mép chữ sạch. Chuỗi PNG: nhập cả thư mục, kéo theo thứ tự tên, mỗi khung 1/fps giây.

## 6. Tinh chỉnh kiểu dáng

- **Màu:** 4 ô màu + 5 preset (`Cali gốc`, `Đỏ cảnh báo`, `Xanh tài chính`, `Đêm trắng`, `Bão đỏ đen`).
- **Font:** mặc định **Bahnschrift — chính font gốc bạn gửi, đã nhúng sẵn trong file** (bản Condensed). Lưu ý: file TTF gốc **thiếu 80 glyph tiếng Việt** (các nguyên âm có dấu sắc/huyền/hỏi/ngã/móc…), nên tôi đã **bổ sung đầy đủ glyph tiếng Việt dựng sẵn** vào bản nhúng, dùng **bộ dấu riêng cho chữ in hoa (case variant)** của chính font để dấu gọn và cân đối (dấu chỉ vươn ~0,53 lần chiều cao chữ, sát với video gốc 0,57). Không cần cài font trên máy, mở file ở đâu cũng ra đúng font. Ngay dưới ô chọn font có dòng **"Đang dùng: …"** để kiểm tra font thực tế. Các lựa chọn khác (Barlow Condensed, DIN Condensed, Arial Narrow…) là font dự phòng trên máy.
- **Kích thước:** bề rộng banner (mặc định 84.4%), cao, vị trí dọc, cỡ chữ tối đa, số dòng tối đa (mặc định 3), **độ đầy chữ trong ô** (mặc định 93%), **khoảng cách 2 dòng** (mặc định 14%).
- **Bật "vùng an toàn UI TikTok"** khi xem để thấy vùng bị nút Like/Comment che.
- **Tab vàng góc dưới:** tick/bỏ ở mục Kiểu dáng nếu không muốn hiệu ứng này.
- **Quay vòng:** dùng khi trình chiếu liên tục.

## 7. Sự cố thường gặp

- **Video WebM mất nền trong suốt** → trình duyệt/trình dựng không hỗ trợ alpha. Dùng *Chuỗi PNG* hoặc *nền xanh lá + key*.
- **Font tự đổi khi mở máy khác** → công cụ luôn dùng font Bahnschrift nhúng sẵn; chỉ khi bạn chủ động chọn font máy (Barlow/DIN…) mới phụ thuộc máy đó.
- **Chọn Bahnschrift mà thấy vẫn giống Barlow** → xem dòng "Đang dùng" ngay dưới ô font: nếu ghi "✓ Bahnschrift — font gốc (nhúng sẵn)" là đúng. (Bản cũ có một lựa chọn `Bahnschrift Condensed` trỏ tới font cài trên máy — macOS không có nên tự rơi về Barlow; lựa chọn đó đã được bỏ, cài đặt cũ tự chuyển sang font nhúng.)
- **Dấu tiếng Việt bị lệch** → file font Bahnschrift gốc thiếu glyph dựng sẵn cho tiếng Việt nên trình duyệt tự ghép dấu và bị lệch. Bản nhúng trong công cụ đã được bổ sung đủ 80 glyph tiếng Việt (đo thực tế: dấu lệch 0px). Nếu bạn thay bằng file font khác, hãy chọn bản có hỗ trợ tiếng Việt đầy đủ.
- **File chuỗi PNG quá nặng** → hạ fps xuống 12–15, hoặc rút ngắn "mỗi tin hiện".
- **Mất cài đặt** → mọi thứ lưu theo trình duyệt; tránh xóa dữ liệu trang web của file này.

## 8. Mẹo theo đúng workflow cũ của bạn

- Mỗi **mục** = một "mục lớn" trong video (Kinh tế, Giáo dục…). Muốn đổi chủ đề giữa video → thêm dòng `# NỘI DUNG MỚI`.
- Muốn dòng thứ 2 ngắn nhấn mạnh (VD: "2012: PHÁ SẢN") → cứ xuống dòng chủ động, máy giữ đúng ý bạn thay vì tự cân.
- Nhãn dọc dài (tới ~40 ký tự) vẫn được: băng vàng tự dài ra, chữ tự thu nhỏ nếu cần.

## Lưu file khi xuất

Mỗi lần xuất (PNG, ZIP, video, cấu hình), công cụ mở **hộp thoại "Lưu thành…" của hệ điều hành**
để bạn chọn tên và chỗ lưu — không còn phải vào trình duyệt tìm mục Downloads nữa.
Sau khi lưu xong, một thông báo hiện lên: *"✓ Đã lưu: tên-file"*.

Hộp thoại hiện ra **ngay khi bấm nút**, trước khi máy kịp render/ghi — nên bạn chọn chỗ lưu trước,
rồi mới đợi máy chạy. (Nếu trình duyệt không hỗ trợ — ví dụ Safari — công cụ tự tải về Downloads như cũ.)

## Xuất video 60fps

Công cụ xuất được **video 60 khung/giây** theo 2 cách:

**Cách 1 — Quay video (nhanh, ra .mp4):**
1. Ở mục *Xuất file*, chọn **60** trong ô fps.
2. Bấm **"Quay video (WebM/MP4)"**.
3. Máy ghi đúng 60 khung/giây, đúng độ dài hiệu ứng (chừng 11 giây/tin, quay realtime nên mất chừng ấy thời gian).
4. Kết quả: `bang-tin-60fps.mp4` — mã H.264, mở được ở CapCut, Premiere, Final Cut.
5. Muốn giữ **nền trong suốt** thì dùng cách 2 (MP4 không giữ được alpha).

**Cách 2 — Chuỗi PNG 60fps (chắc chắn tuyệt đối, giữ nền trong suốt):**
1. Chọn **60** trong ô fps → bấm **"Chuỗi PNG cả hiệu ứng (.zip)"**.
2. Giải nén được 2.000+ ảnh PNG 1080×1920 có alpha.
3. Ghép thành video bằng ffmpeg:
   `ffmpeg -framerate 60 -i bang-tin-%04d.png -c:v libx264 -crf 16 -pix_fmt yuv420p out.mp4`
   (hoặc kéo cả thư mục vào CapCut, đặt 60fps).
4. Lưu ý: hiệu ứng 34 giây ở 60fps ≈ 2.000 ảnh, ZIP có thể ~900 MB và mất vài phút.

## Dùng bản web (Vercel)

- **Mở bằng link:** mỗi lần làm việc chỉ cần mở link `https://<tên>.vercel.app` — không cài đặt, không cập nhật thủ công, luôn là bản mới nhất.
- **Nên dùng Chrome hoặc Edge.** Safari thiếu hộp thoại "Lưu thành…" (sẽ tự tải file về Downloads) và ghi video kém ổn định hơn.
- **HTTPS là bắt buộc** để hộp thoại lưu file hoạt động — Vercel tự cấp.
- **Cài đặt lưu theo từng trình duyệt/thiết bị**, không đồng bộ giữa các máy. Muốn chuyển: bấm **"Lưu cấu hình (.json)"** ở máy cũ → **"Nạp cấu hình…"** ở máy mới.
- **Khi quay video**, giữ tab ở foreground: video được ghi realtime.
- **Kiểm tra phiên bản:** mở `/#selftest` để chạy bộ test tự động.
