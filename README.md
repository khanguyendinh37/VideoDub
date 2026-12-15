<div align="center">

<img src="images/home.jpg" alt="VideoDub" width="820">

# VideoDub — Lồng tiếng Việt cho video bằng AI

**Dán link video Trung, Anh, Hàn, Nhật… nhận lại video nói tiếng Việt, có phụ đề và logo của bạn.**
Chạy ngay trên máy tính Windows hoặc Mac, không cần biết dựng phim.

[![Tải cho Windows](https://img.shields.io/badge/T%E1%BA%A3i%20cho-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/khanguyendinh37/VideoDub/releases/latest/download/VideoDub-Setup.exe)
[![Tải cho macOS](https://img.shields.io/badge/T%E1%BA%A3i%20cho-macOS-000000?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/khanguyendinh37/VideoDub/releases/latest/download/VideoDub-macOS.dmg)

> 🆕 **Mới ở bản 1.6:** **Chuyển văn bản thành giọng nói** (xuất MP3/WAV kèm phụ đề SRT), **clone giọng** của bạn từ 5–10 giây ghi âm, **24 giọng Việt offline** chạy không cần mạng, và **làm mờ nhiều logo, chữ, phụ đề cũ** trong video. [Xem cách dùng ↓](#6-chuyển-văn-bản-thành-giọng-nói-mới)

[Tải về](#-tải-về) · [Cài đặt](#-cài-đặt) · [Kích hoạt](#-kích-hoạt-bản-quyền) · [Hướng dẫn sử dụng](#-hướng-dẫn-sử-dụng) · [Câu hỏi thường gặp](#-câu-hỏi-thường-gặp) · [Có gì mới](CHANGELOG.md)

</div>

---

## ✨ VideoDub làm được gì?

| | Tính năng | Mô tả |
|---|---|---|
| 🌐 | **Tải video từ 10 nền tảng** | YouTube, TikTok, Douyin, Facebook, Instagram, X (Twitter), Bilibili, Xiaohongshu, Vimeo, Twitch — hoặc chọn video có sẵn trong máy |
| 📺 | **Tải theo kênh & playlist** | Dán link kênh / playlist YouTube, trang TikTok, Douyin, Instagram (và thử nghiệm: Facebook, X, Xiaohongshu, Bilibili): app liệt kê **toàn bộ** video, bạn chọn (hoặc lấy N video mới nhất, lọc theo thời lượng) rồi lồng tiếng cả loạt |
| 💾 | **Tải video về máy** | Tải hàng loạt video gốc (chưa lồng tiếng) về thư mục bạn chọn, mỗi file đặt theo tên video |
| 🎧 | **Nghe và chép lời tự động** | AI nhận dạng giọng nói (Whisper) chép lại lời thoại gốc, kể cả tiếng Trung, Nhật, Hàn và video nói lẫn nhiều thứ tiếng; máy có card NVIDIA chạy nhanh hơn nhiều lần |
| 🈯 | **Dịch theo ngữ cảnh** | Dịch miễn phí bằng Google, dùng AI (Gemini, ChatGPT…) để dịch sát nghĩa cả video, hoặc **dịch offline** bằng model AI chạy ngay trên máy |
| 🗣️ | **Lồng giọng đọc tự nhiên** | Hơn 100 giọng đọc: giọng Microsoft (Hoài My, Nam Minh…) và **24 giọng Việt offline**; mỗi nhân vật một giọng; tự khớp thời gian với lời gốc |
| 📝 | **Văn bản thành giọng nói** 🆕 | Dán kịch bản, truyện, bài viết (tới 100.000 ký tự), nhận file **MP3 / WAV** kèm phụ đề **SRT** khớp từng câu |
| 🎙️ | **Clone giọng** 🆕 | Tạo giọng đọc tiếng Việt giống giọng bạn từ 5–10 giây ghi âm; dùng được cả khi lồng tiếng video |
| 🎵 | **Giữ nguyên nhạc nền** | Tách giọng nói gốc ra khỏi nhạc và tiếng động, chỉ thay phần lời |
| 💬 | **Phụ đề tiếng Việt** | In phụ đề vào video, chỉnh cỡ chữ, màu, nền chữ, vị trí |
| 🌫️ | **Làm mờ logo, chữ, phụ đề cũ** 🆕 | Kéo bao nhiêu khung mờ cũng được lên logo, watermark, phụ đề có sẵn trong video |
| 🏷️ | **Gắn logo thương hiệu** | Kéo thả logo ngay trên video xem trước, chỉnh độ mờ, kích thước, bo góc |
| 📚 | **Dán nhiều link một lúc** | Dán tới 200 link từ mọi nền tảng, dùng chung một bộ cài đặt; app tự xếp hàng xử lý lần lượt |
| 🌗 | **Giao diện sáng / tối** | Giao diện tiếng Việt, gọn gàng theo phong cách iOS |

---

## 🎬 Video hướng dẫn

[![Xem video hướng dẫn](video/poster.jpg)](video/videodub-huong-dan.mp4)

> Bấm vào ảnh để xem video hướng dẫn (khoảng 7 phút rưỡi, có thêm phần tạo giọng nói và clone giọng). Video này cũng có sẵn trong app, mục **Hướng dẫn**.

---

## 💻 Yêu cầu máy tính

| | Windows | macOS |
|---|---|---|
| Hệ điều hành | Windows 10 hoặc 11 (64-bit) | macOS trên máy **chip Apple** (M1, M2, M3, M4). Mac chip Intel **không** chạy được |
| RAM | 8 GB (khuyên dùng 16 GB cho video dài trên 20 phút) | 8 GB (khuyên dùng 16 GB) |
| Ổ cứng trống | khoảng 5 GB (app + model AI + video) | khoảng 5 GB |
| Mạng | Cần có mạng khi tải video và dịch bằng Google / AI trên mạng. Giọng Việt offline, giọng clone và dịch offline chạy không cần mạng | Như Windows |

---

## 📥 Tải về

| Máy của bạn | File tải | Ghi chú |
|---|---|---|
| 🪟 **Windows** (khuyên dùng) | [**VideoDub-Setup.exe**](https://github.com/khanguyendinh37/VideoDub/releases/latest/download/VideoDub-Setup.exe) | Bộ cài đặt, tự tạo biểu tượng trên Desktop |
| 🪟 Windows (bản giải nén) | [VideoDub-Windows-Portable.zip](https://github.com/khanguyendinh37/VideoDub/releases/latest/download/VideoDub-Windows-Portable.zip) | Không cần cài, giải nén là chạy |
| 🍎 **macOS** (chip Apple) | [**VideoDub-macOS.dmg**](https://github.com/khanguyendinh37/VideoDub/releases/latest/download/VideoDub-macOS.dmg) | Kéo vào thư mục Applications |

Các link trên luôn là **phiên bản mới nhất**. Xem các phiên bản cũ và nội dung cập nhật ở trang [Releases](https://github.com/khanguyendinh37/VideoDub/releases).

---

## 🛠️ Cài đặt

### Windows

1. Tải **VideoDub-Setup.exe** ở trên, mở file vừa tải.
2. Nếu Windows hiện khung xanh *"Windows protected your PC"*: bấm **More info** → **Run anyway**.
   *(Cảnh báo này xuất hiện với ứng dụng mới chưa mua chứng chỉ của Microsoft, không phải virus.)*
3. Bấm **Next** → **Install** → **Finish**. Không cần quyền quản trị.
4. Mở **VideoDub** từ biểu tượng trên Desktop hoặc menu Start.

> Bản giải nén (.zip): bấm chuột phải → **Extract All**, mở thư mục `VideoDub` và chạy **`Start-VideoDub.bat`** lần đầu (file này gỡ chặn các file tải từ mạng để app mở được). Những lần sau chạy `VideoDub.exe` hoặc `Start-VideoDub.bat` đều được.
> Nếu cửa sổ app trắng trơn, cài thêm [Microsoft WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (bộ cài .exe đã tự làm bước này).

### macOS

1. Tải **VideoDub-macOS.dmg** ở trên, mở file vừa tải.
2. Kéo biểu tượng **VideoDub** vào thư mục **Applications**.
3. Lần đầu mở: vào **Applications**, **bấm chuột phải** (hoặc giữ Control + bấm) vào VideoDub → **Open** → bấm **Open** lần nữa.
4. Nếu macOS vẫn chặn: mở **System Settings** → **Privacy & Security** → kéo xuống, bấm **Open Anyway** cạnh dòng VideoDub.

> Lần đầu lồng tiếng, app tải model nhận dạng giọng nói (khoảng 250 MB – 1,5 GB tùy model) nên sẽ lâu hơn một chút. Những lần sau không cần tải lại.

---

## 🔑 Kích hoạt bản quyền

VideoDub cần **mã bản quyền** để lồng tiếng. Mỗi mã dùng cho **1 máy tính**.

1. Mở app, màn hình **Kích hoạt** hiện ra.
2. Dán mã bạn nhận được (dạng `XXXXXX-XXXXXX-XXXXXX-XXXXXX-XXXXXX-V3`) → bấm **Kích hoạt**.
3. Xong! Xem thời hạn còn lại trong **Cài đặt → License**. App nhắc bạn trước khi hết hạn 7 ngày. **Gia hạn: nhắn Zalo 0925531655.**

**Bảng giá** (xem đầy đủ trong app, mục **Bảng giá**):

| Gói | Giá |
|---|---|
| Dùng thử 3 ngày | Miễn phí |
| 1 tháng | 199.000đ |
| 3 tháng | 499.000đ ~~597.000đ~~ (-16% so với mua 3 lần gói tháng) |
| 1 năm | **1.490.000đ** ~~2.388.000đ~~ (-37% so với mua 12 lần gói tháng) |
| Vĩnh viễn | **4.990.000đ** ~~10.000.000đ~~ (khuyến mãi đến hết 31/12/2026; sau đó 10.000.000đ) |

Mua mã hoặc gia hạn: **Zalo 0925531655**. Gia hạn giữ nguyên mã đang dùng; app tự nhận sau vài phút, không cần nhập lại mã.

Bản dùng thử dùng đủ tính năng, có giới hạn: nút **Tải về máy** tải tối đa **5 video**, hàng đợi lồng tiếng tối đa **5 video**, mục Tải theo kênh hiện **10 video** đầu của kênh.

**Lưu ý:**
- Cần có mạng khi kích hoạt. Sau đó app vẫn chạy khi mất mạng tối đa **3 ngày**.
- Muốn **chuyển sang máy khác**: nhắn Zalo 0925531655 để gỡ máy cũ, rồi nhập lại mã trên máy mới.
- Cập nhật app lên bản mới **không** cần nhập lại mã.

---

## 📖 Hướng dẫn sử dụng

### 1. Lồng tiếng một video

<img src="images/dubbing.jpg" alt="Trang Lồng tiếng" width="820">

1. Vào mục **Lồng tiếng**.
2. **Dán link video** (YouTube, TikTok, Douyin…) rồi bấm **Tải video** — hoặc bấm **Chọn video từ máy** để dùng file có sẵn.
3. Chọn **Ngôn ngữ gốc** (tiếng trong video), **Ngôn ngữ đích** (thường là Tiếng Việt) và **Giọng lồng tiếng**. Bấm **Nghe thử** để nghe trước giọng đọc.
4. Video tải xong sẽ hiện ở khung xem trước. Chỉnh phụ đề, logo nếu muốn (xem bên dưới).
5. Bấm **Bắt đầu lồng tiếng**. Thanh tiến trình cho biết app đang ở bước nào.
6. Khi xong, bấm **Tải video lồng tiếng** để lưu video về máy. Muốn dịch lại và tạo giọng mới, bấm **Lồng tiếng lại** (app dùng lại video và lời thoại đã nghe, không tải lại).

<img src="images/result.jpg" alt="Video đã lồng tiếng xong" width="820">

> ⏱️ Thời gian xử lý trên máy tính phổ thông: video 7 phút mất khoảng 8 phút; video 20 phút khoảng 20–25 phút.

### 2. Phụ đề tiếng Việt, làm mờ phụ đề cũ và logo có sẵn

<img src="images/blur.jpg" alt="Làm mờ chữ và logo có sẵn trong video" width="820">

- Bật **Thêm phụ đề** để in phụ đề tiếng Việt vào video. Chỉnh **cỡ chữ**, **màu chữ**, **nền sau chữ** và **vị trí** (Trên / Giữa / Dưới hoặc kéo dòng chữ mẫu trên video).
- Video gốc đã có phụ đề tiếng Trung in sẵn? Bật **Video có phụ đề cũ đã in sẵn**, bấm **Chỉnh vùng làm mờ**, kéo khung mờ đè lên phụ đề cũ rồi bấm **Xong**.
- Video có logo, watermark hay chữ của người khác? Bấm **Thêm vùng che chữ/logo** ngay dưới video, kéo khung vàng lên chỗ cần che. Thêm bao nhiêu khung cũng được; **Xóa hết** để bỏ.

### 3. Gắn logo của bạn

<img src="images/logo.jpg" alt="Gắn logo" width="820">

- Bật **Gắn logo vào video** → chọn file ảnh logo (PNG nền trong suốt là đẹp nhất).
- **Kéo logo** trên video xem trước để đặt vị trí, **kéo góc khung** để phóng to / thu nhỏ, chỉnh **độ đậm** cho logo mờ hơn và **bo góc** logo.
- Logo được nhớ cho những video sau.

### 4. Làm nhiều video cùng lúc

<img src="images/queue.jpg" alt="Danh sách đang xử lý" width="820">

Trong lúc một video đang lồng tiếng, bấm **Tải video khác** để dán link mới. Các video được xếp hàng và xử lý **lần lượt**; danh sách **Video đang xử lý khác** cho biết tiến độ từng video, có nút **Hủy** từng video hoặc **Hủy tất cả**. Chuông 🔔 báo khi mỗi video xong. Lỡ tắt app giữa chừng: mở lại, các video tự chạy tiếp.

### 5. Tải video theo kênh & playlist

Mục **Tải theo kênh** giúp làm **cả loạt video** một lúc thay vì dán từng link: lồng tiếng hàng loạt, hoặc tải video gốc về máy.

**Cách 1 — Từ kênh / playlist**

<img src="images/channel-link.jpg" alt="Dán link kênh rồi bấm Lấy danh sách video" width="820">

1. Vào mục **Tải theo kênh** → tab **Từ kênh / playlist**.
2. Dán link **kênh YouTube** (ví dụ `https://www.youtube.com/@tenkenh`), **playlist YouTube**, **trang người dùng TikTok** (`https://www.tiktok.com/@nguoidung`), **Douyin** (`https://www.douyin.com/user/...`) hoặc **Instagram** (`https://www.instagram.com/ten/`).
   Thử nghiệm: trang **Facebook** (`facebook.com/tentrang`), **X** (`x.com/ten`), **Xiaohongshu** (`xiaohongshu.com/user/profile/...`), kênh **Bilibili** (`space.bilibili.com/...`).
3. **Douyin, Instagram, Facebook, X, Xiaohongshu, Bilibili — đăng nhập một lần để lấy toàn bộ video** (xem mục dưới). YouTube và TikTok bỏ qua bước này.
4. Bấm **Lấy danh sách video**. App hiện danh sách video kèm ảnh, thời lượng và ngày đăng (chỉ đọc thông tin, chưa tải video).

<img src="images/channel-list.jpg" alt="Danh sách video của kênh" width="820">

5. Kênh nhiều video: bấm **Tải thêm 50 video**, hoặc **Lấy toàn bộ video** để liệt kê hết kênh (kênh lớn mất vài phút; ví dụ một kênh Douyin 1.500 video mất khoảng 2–3 phút). Số video hiện dần trong lúc chờ.
6. Chọn video muốn làm:
   - Bấm vào từng video để chọn / bỏ chọn, hoặc **Chọn tất cả**.
   - Hoặc gõ số rồi bấm **video mới nhất** để chọn nhanh N video mới nhất.
   - Lọc theo **Thời lượng (phút)** để bỏ video quá ngắn hoặc quá dài.
7. Ở khung **Cài đặt chung cho các video đã chọn**, chọn ngôn ngữ gốc, ngôn ngữ đích, giọng lồng tiếng, model nhận dạng; bật **Thêm phụ đề** / **Gắn logo** nếu cần (dùng kiểu phụ đề, logo và âm lượng bạn đã lưu).
8. Bấm **Đưa vào hàng đợi lồng tiếng**. Thanh dưới cùng cho biết số video đã chọn và tổng thời lượng.

**Đăng nhập trong app (để lấy toàn bộ video của kênh)**

Khi chưa đăng nhập, các trang này chỉ cho xem một phần hoặc chặn hẳn (ví dụ Douyin chỉ cho xem khoảng **20 video mới nhất**, X không cho xem). Để lấy hết, ví dụ với Douyin:

<img src="images/channel-login.jpg" alt="Đăng nhập Douyin trong app" width="820">

1. Dán link kênh Douyin: bên dưới ô link hiện thanh **Chưa đăng nhập Douyin** → bấm **Đăng nhập Douyin**.
2. App mở một **cửa sổ Chrome riêng** tại douyin.com (máy không có Chrome thì dùng Edge). Đăng nhập như bình thường: **quét mã QR bằng app Douyin** trên điện thoại, hoặc dùng số điện thoại.
3. Thanh trong app đổi thành **Đã đăng nhập Douyin** → **đóng cửa sổ Chrome đó** rồi bấm **Lấy danh sách video**.

Chỉ cần đăng nhập **một lần**; lần sau app tự dùng lại. App chỉ giữ phiên đăng nhập trong máy bạn, **không biết và không lưu mật khẩu**. Bấm **Đăng xuất** trên thanh đăng nhập để xoá phiên. Nếu sau này app báo chỉ lấy được ít video, phiên đã hết hạn: bấm **Đăng nhập** lần nữa.

Các trang khác làm giống hệt: dán link kênh, bấm **Đăng nhập Instagram / Facebook / X / Xiaohongshu / Bilibili** ở thanh dưới ô link. Đăng nhập xong, app cũng tự lưu cookies của trang đó nên **tải video** từ trang đó cũng được, không cần thêm cookies thủ công.

> ⚠️ Nên dùng **tài khoản phụ**: đọc rất nhiều kênh liên tục có thể khiến trang hạn chế tài khoản.

**Cách 2 — Dán nhiều link**

<img src="images/channel-links.jpg" alt="Dán nhiều link video" width="820">

1. Chọn tab **Dán nhiều link**.
2. Dán các link video, **mỗi dòng một link**, từ bất kỳ nền tảng nào app hỗ trợ (YouTube, Douyin, TikTok, Facebook, Instagram, X, Bilibili…). App hiện biểu tượng nền tảng cạnh từng link; link trùng được bỏ qua, tối đa 200 link mỗi lần.
3. Chọn cài đặt chung rồi bấm **Đưa vào hàng đợi lồng tiếng** (hoặc **Tải về máy**).

**Tải video về máy (không lồng tiếng)**

<img src="images/channel-download.jpg" alt="Tải video gốc về thư mục" width="820">

Ở cả hai cách trên, thanh dưới cùng còn có:

- Nút **📁 thư mục**: chọn nơi lưu video (mặc định thư mục `Downloads\VideoDub`, app nhớ cho lần sau).
- Nút **Tải về máy**: tải lần lượt các video đã chọn về thư mục đó, mỗi file đặt theo tên video (trùng tên thì tự đánh số, không ghi đè). Khung tiến độ cho biết từng video đã xong hay lỗi, có nút **Mở thư mục** và **Dừng**.

> 💡 Danh sách, lựa chọn và tiến độ tải được giữ nguyên khi bạn chuyển sang mục khác rồi quay lại. Các video lồng tiếng được xử lý **lần lượt từng video**; bạn xem tiến độ ở trang **Lồng tiếng** và **Lịch sử**, app báo khi mỗi video xong. Video Douyin / TikTok / Facebook / Instagram cần đăng nhập để tải thì thêm **cookies** trước (xem [Câu hỏi thường gặp](#-câu-hỏi-thường-gặp)).

### 6. Chuyển văn bản thành giọng nói (mới)

<img src="images/tts-text.jpg" alt="Dán văn bản, chọn giọng rồi bấm Tạo audio" width="820">

Biến kịch bản, bài viết, truyện thành file giọng đọc để dựng video, làm podcast hay đọc truyện:

1. Mở mục **Tạo giọng nói** ở thanh bên trái, dán văn bản (tối đa 100.000 ký tự). Xuống dòng ở chỗ muốn ngắt đoạn: giữa các đoạn app nghỉ lâu hơn giữa các câu.
2. Chọn **giọng đọc** (giọng clone của bạn, 24 giọng Việt offline hoặc giọng Microsoft nhiều ngôn ngữ), bấm ▶ để nghe thử. Chỉnh **tốc độ**, **cao độ** nếu cần.
3. Chọn **MP3** (nhẹ, dùng ở mọi nơi) hoặc **WAV** (không nén, để dựng video) rồi bấm **Tạo audio**.
4. Xong thì nghe ngay trong app, bấm **MP3 / WAV** để lưu file giọng và **SRT** để lưu phụ đề khớp từng câu. Muốn sửa câu chữ, bấm **Dùng lại**.

<img src="images/tts-result.jpg" alt="Nghe và tải file giọng, phụ đề SRT" width="820">

> 💡 Giọng offline và giọng clone chạy ngay trên máy, không cần mạng. Cần tải **Giọng đọc offline** một lần trong **Cài đặt** (xem [mục 9](#9-cài-đặt-dịch-bằng-ai-giọng-offline-card-nvidia)).

### 7. Clone giọng (mới)

<img src="images/tts-clone.jpg" alt="Tạo giọng clone từ một đoạn ghi âm ngắn" width="820">

Tạo giọng đọc tiếng Việt giống giọng một người từ **5–10 giây ghi âm**. Giọng clone dùng được ở mọi nơi chọn giọng: lồng tiếng video, tải theo kênh và tạo giọng nói từ văn bản.

1. Tải **Giọng đọc offline** trong **Cài đặt** trước (một lần).
2. Chuẩn bị đoạn ghi âm: một người nói liên tục 5–10 giây, rõ ràng, không nhạc nền, ít tiếng ồn.
3. Ở cuối trang **Tạo giọng nói**, thẻ **Clone giọng**: nhập tên giọng, chọn giới tính, bấm **Chọn file** (MP3, WAV, M4A hoặc video) hoặc **Ghi âm** bằng micro.
4. Tích ô xác nhận rồi bấm **Tạo giọng clone** (khoảng 10 giây). Giọng mới hiện trong ô chọn giọng với đuôi **· clone**.

> ⚠️ Chỉ clone giọng của chính bạn hoặc người đã đồng ý. App chỉ lưu đặc trưng giọng nói trong máy bạn, không giữ file ghi âm gốc và không gửi đi đâu.

### 8. Cài đặt nâng cao

<img src="images/advanced.jpg" alt="Cài đặt nâng cao" width="820">

Mở **Cài đặt nâng cao** ngay trên trang Lồng tiếng. Giá trị mặc định đã hợp với đa số video, chỉ chỉnh khi cần:

| Mục | Ý nghĩa | Mặc định |
|---|---|---|
| Giọng lồng tiếng | Độ to của giọng đọc tiếng Việt | 2.0 |
| Nhạc nền | Độ to nhạc và tiếng động của video gốc | 1.0 |
| Giọng gốc | Giữ lại chút giọng gốc cho tự nhiên (0 = tắt hẳn) | 0.10 |
| Model nhận dạng giọng nói | **Small** cho tiếng Anh; **Medium / Large V3** nghe đúng hơn với tiếng Trung, Nhật, Hàn (chậm hơn, lần đầu tải model lớn hơn) | Small |
| Tốc độ giọng nói | Đọc nhanh / chậm cả video. App đã tự tăng tốc câu dài cho khớp thời gian | 1x |

Bấm biểu tượng **Lưu** (hình đĩa mềm, *Lưu cài đặt mặc định*) ở góc khung cài đặt để dùng cho các video sau.

### 9. Cài đặt: dịch bằng AI, giọng offline, card NVIDIA

<img src="images/settings-translation.jpg" alt="Chọn nhà cung cấp dịch AI" width="820">

**Dịch sát nghĩa hơn bằng AI.** Mặc định app dịch bằng **Google miễn phí** (dịch từng câu). Để dịch theo ngữ cảnh cả video, tự nhiên hơn:

1. Tạo API key **Google Gemini** miễn phí tại [aistudio.google.com/apikey](https://aistudio.google.com/apikey).
2. Trong app, vào **Cài đặt → Dịch thuật** → chọn **Google Gemini** → dán key → bấm **Kết nối key & tải model** → chọn model → **Lưu cài đặt**.

App cũng hỗ trợ OpenAI (ChatGPT), Anthropic (Claude), OpenRouter, NVIDIA NIM và các dịch vụ tương thích OpenAI. Khi dịch bằng AI, app hiểu ai nói với ai và có thể **đổi giọng theo nhân vật**.

<img src="images/settings-offline.jpg" alt="Dịch offline trên máy" width="820">

**Dịch offline trên máy.** Không có key, AI trên mạng quá tải hoặc mất mạng: cài **Dịch offline trên máy** (app gợi ý model hợp với máy bạn). Khi AI trên mạng lỗi, app tự chuyển sang dịch offline, video vẫn chạy tiếp.

<img src="images/settings-voice.jpg" alt="Tải giọng đọc offline tiếng Việt" width="820">

**Giọng đọc offline (tiếng Việt).** Bấm **Tải giọng offline** ở mục Giọng đọc (khoảng 640 MB, một lần) để có 24 giọng Việt chạy không cần mạng và dùng được clone giọng. Khi giọng Microsoft bị từ chối, app tự đọc thay bằng giọng offline cùng giới tính.

<img src="images/settings-gpu.jpg" alt="Nhận giọng nói bằng card NVIDIA" width="820">

**Máy có card NVIDIA:** cài gói **Nhận giọng nói bằng card NVIDIA** (khoảng 1,2 GB, một lần) để bước nghe lời gốc nhanh hơn nhiều lần. App cũng tự dùng card đồ họa để xuất video khi máy hỗ trợ.

### 10. Lịch sử

<img src="images/history.jpg" alt="Lịch sử và tiến độ" width="820">

Mục **Lịch sử** lưu mọi video đã làm, kể cả video đang chạy (có thanh tiến độ từng bước): xem lại, xem phóng to, tải lại video kết quả, **Lồng tiếng lại** (dịch lại và tạo giọng mới), hoặc **Chạy lại** video bị lỗi (app làm tiếp phần còn thiếu, không làm lại từ đầu).

---

## ❓ Câu hỏi thường gặp

<details>
<summary><b>Không tải được video Douyin / TikTok / Facebook / Instagram?</b></summary>

Một số nền tảng yêu cầu đăng nhập. Bạn thêm **cookies** cho nền tảng đó:

1. Cài tiện ích **"Get cookies.txt LOCALLY"** cho Chrome hoặc Firefox.
2. Mở trang web của nền tảng (ví dụ douyin.com) và đăng nhập.
3. Bấm vào tiện ích → **Export** để lấy nội dung cookies.txt.
4. Trong VideoDub, vào **Cài đặt → Cookies cho nền tảng video** → chọn nền tảng → dán nội dung → **Lưu cookies**.

Cookies hết hạn sau một thời gian; nếu lại không tải được thì làm lại các bước trên.
</details>

<details>
<summary><b>Báo lỗi "Không tạo được … đoạn lồng tiếng"?</b></summary>

Dịch vụ giọng đọc của Microsoft đôi lúc quá tải hoặc bị mạng chặn. Cách khắc phục:

- Tải **Giọng đọc offline** trong **Cài đặt** (một lần): app tự đọc thay các câu bị từ chối bằng giọng Việt offline, hoặc bạn chọn hẳn giọng offline để không cần mạng.
- Các đoạn đã làm xong vẫn được giữ lại — vào **Lịch sử** và bấm **Chạy lại**, app chỉ tạo tiếp các đoạn còn thiếu.
</details>

<details>
<summary><b>Giọng offline và giọng Microsoft khác nhau thế nào?</b></summary>

- **Giọng Microsoft** (Hoài My, Nam Minh…): nhiều ngôn ngữ, cần mạng, đôi lúc bị quá tải.
- **Giọng Việt offline** (24 giọng) và **giọng clone**: chỉ tiếng Việt, chạy ngay trên máy, không cần mạng, không bị giới hạn. Tải một lần trong **Cài đặt → Giọng đọc offline**.
</details>

<details>
<summary><b>Bản dịch chưa đúng ý video?</b></summary>

- Với video tiếng Trung, Nhật, Hàn: mở **Cài đặt nâng cao** và chọn model **Medium** hoặc **Large V3** để app nghe đúng lời gốc hơn.
- Dùng dịch bằng AI (Gemini miễn phí) như [mục 9](#9-cài-đặt-dịch-bằng-ai-giọng-offline-card-nvidia).
</details>

<details>
<summary><b>Giọng lồng tiếng bị nhạc nền át mất / quá to?</b></summary>

Trong **Cài đặt nâng cao**, tăng **Giọng lồng tiếng** hoặc giảm **Nhạc nền**, rồi lồng tiếng lại.
</details>

<details>
<summary><b>Xử lý video dài có chậm không?</b></summary>

App chạy hoàn toàn trên máy của bạn. Video dài (trên 20 phút) cần máy RAM 16 GB và mất thời gian gần bằng độ dài video. Bạn có thể tiếp tục dùng app (dán video khác) trong lúc chờ; app báo khi xong.
</details>

<details>
<summary><b>Video đã làm lưu ở đâu?</b></summary>

- Windows: `%LOCALAPPDATA%\VideoDub\` (dán vào thanh địa chỉ File Explorer)
- macOS: `~/.local/share/VideoDub/`

Dữ liệu được giữ lại khi cập nhật hoặc gỡ cài đặt app.
</details>

<details>
<summary><b>Cập nhật lên bản mới thế nào?</b></summary>

Tải file cài đặt mới ở mục [Tải về](#-tải-về) và cài đè lên bản cũ. Mã bản quyền, cài đặt và lịch sử đều được giữ nguyên.
</details>

<details>
<summary><b>Mac chip Intel có dùng được không?</b></summary>

Không. Các thư viện AI mà VideoDub dùng không còn hỗ trợ Mac chip Intel. Kiểm tra chip: menu  → **About This Mac** → dòng **Chip** phải là Apple M1/M2/M3/M4.
</details>

---

## 📞 Liên hệ

Mua bản quyền, gia hạn, chuyển máy hoặc cần hỗ trợ, liên hệ:

- **Zalo / Điện thoại:** 0925531655
- **Facebook:** https://www.facebook.com/profile.php?id=61596276504892

---

<div align="center">
<sub>© VideoDub. Trang này chỉ chứa file cài đặt và hướng dẫn sử dụng.</sub>
</div>
