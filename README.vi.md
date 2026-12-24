![聪聪学堂 · Học tập, bắt đầu từ sự tò mò. Toàn bộ môn học tiểu học, miễn phí và mã nguồn mở.](docs/banner.svg)

> 🌐 Ngôn ngữ: **Tiếng Việt** · [中文 (README.md)](README.md)

**Trải nghiệm trực tuyến: [聪聪学堂 (Congcong School)](https://d3nmsqi4n72idj.cloudfront.net/)** · Hỗ trợ trình duyệt máy tính và điện thoại, không cần cài đặt.

<details>
<summary>Thông tin phiên bản và tài nguyên</summary>

> **Web v1.9.0** bổ sung 10 cuốn Ngữ văn hệ năm-bốn (五四制) và phần nghe–đọc theo trang gốc của bộ Tinh thông lớp 5 kỳ 1, hoàn thiện phần thử thách Toán lớp 2 kỳ 1, đọc đáp án và lối vào truyện. Tổng cộng 95 cuốn (gồm 14 cuốn tương thích bản cũ). [Hướng dẫn cài đặt và nâng cấp](docs/releases/v1.9.0.md)

> **Phiên bản đồng bộ cho client gốc (native) v1.8.3**: bổ sung bộ Nhân Giáo (Tinh thông) lớp 5 kỳ 1 (bản mùa thu 2026), song song với PEP, vẫn giữ nguyên các giáo trình và thành tích cũ. Thêm 6 đơn vị, 2 tiết ôn tập, 96 mục từ vựng, 32 tiết học nhỏ, 216 bài luyện tập và 36 câu thử thách; đầy đủ âm thanh cho từ vựng, câu hỏi và phần giảng giải, với 847 đoạn giọng mới tạo bằng Edge TTS, đồng thời tái sử dụng 197 đoạn âm thanh sẵn có. Phần nghe–đọc bao phủ từ vựng theo đơn vị, chưa bao gồm toàn bộ bài khóa, bài hát hay đọc theo trang gốc. [Nguồn và phạm vi](docs/issue-62-jingtong-2026.md). Kế thừa phần nhập số dài, cập nhật tài nguyên tăng dần (incremental) và sửa lỗi bộ đếm thời gian học tiếp. Phần nghiệm thu với giáo viên, trẻ em và trên thiết bị thật của #12 vẫn còn chờ hoàn thành.

</details>

> **Một nền tảng học tập toàn bộ môn học tiểu học miễn phí, mã nguồn mở, hoàn toàn phi lợi nhuận**
>
> Chúng tôi tin rằng: **mỗi đứa trẻ Trung Quốc, dù ở Bắc Kinh – Thượng Hải – Quảng Châu – Thâm Quyến, hay ở một trường tiểu học vùng núi sâu, đều xứng đáng có được nguồn tài nguyên học tập tốt như nhau.**
>
> Để trẻ học trong khi chơi, để AI phục vụ tất cả chúng ta. ❤️

---

## 🌱 Tầm nhìn dự án

Sự phân bổ không đồng đều của nguồn lực giáo dục ở Trung Quốc là một vấn đề tồn tại dai dẳng. Trẻ em ở các thành phố lớn có thể mua những bộ sách bổ trợ hàng trăm tệ, đi học thêm với chi phí đắt đỏ; trong khi trẻ em ở vùng sâu vùng xa thường khó mà có nổi một cuốn sách bài tập đi kèm.

**ChinaStudyFree** mong muốn thay đổi điều này nhờ sức mạnh của AI:

- 📚 **Bao phủ toàn bộ môn học tiểu học**: Ngữ văn, Toán, Tiếng Anh, Khoa học
- 🆓 **Sử dụng miễn phí**: không bán khóa học, không quảng cáo; bản ghi học tập trên Web được lưu trong trình duyệt hiện tại
- 🤖 **Câu hỏi do AI tạo**: dựa trên hệ thống kiến thức của giáo trình để tạo bài kiểm tra theo đơn vị và phần giảng giải kiến thức, liên tục được giáo viên thẩm định
- 🔊 **Giọng đọc toàn trang**: câu hỏi, đáp án lựa chọn, phần giảng giải kiến thức đều có giọng đọc TTS
- 📖 **Nghe–đọc bài khóa**: bài khóa Ngữ văn/Tiếng Anh đọc theo từng câu, kèm hiển thị trang sách gốc
- 📚 **Truyện đọc thêm**: 284 bài đọc phân cấp do AI tạo + câu hỏi đọc hiểu + tranh minh họa, củng cố kiến thức trong lớp
- 🎮 **Học trong khi chơi**: dạng câu hỏi sinh động, phản hồi tức thì, giúp trẻ xây dựng hứng thú với kiến thức qua các màn chơi và tương tác
- 🌏 **Phục vụ mỗi đứa trẻ**: từ lớp 1 đến lớp 6, chỉ cần có một thiết bị kết nối mạng là dùng được

---

## Tổng quan sản phẩm

![Hình ảnh chủ đạo thương hiệu với Congcong, quả táo và sách](docs/visuals/hero.png)

### Luyện tập thực hành, phản hồi tức thì

![iPhone hiển thị đếm số tương tác và phản hồi trả lời](docs/visuals/feature-learning.png)

Hiểu kiến thức qua việc đếm số tương tác và nhiều dạng câu hỏi, xem lời giải sau khi trả lời, bất cứ lúc nào cũng có thể học tiếp bài học còn dang dở.

### Trang sách gốc, nghe–đọc theo câu

![Máy tính bảng và iPhone hiển thị trang sách gốc, đọc toàn văn và luyện đọc theo](docs/visuals/feature-reading.png)

Nghe–đọc đối chiếu với trang sách gốc, hỗ trợ đọc toàn văn và luyện đọc theo.

### Đọc truyện và tủ đồ của Congcong

![Laptop và máy tính bảng hiển thị đọc truyện, đọc hiểu và tủ đồ của Congcong](docs/visuals/feature-explore.png)

Từ truyện phân cấp đến đọc hiểu, rồi dùng viên đá quý kiếm được khi học để mở khóa trang phục cho Congcong.

**[Thư viện poster và ảnh chụp màn hình](docs/web-showcase.html)** (mở cục bộ sau khi tải repo về) · [PNG kích thước gốc](docs/visuals) · [Hướng dẫn tư liệu và dựng lại](docs/showcase/README.md)

<details>
<summary>Xem ảnh chụp màn hình giao diện Web</summary>

### Web · Bắt đầu từ bước đầu tiên

<table width="100%">
  <tr>
    <td align="center"><img src="docs/screenshots/web/01-onboarding.jpg" width="220" alt="Chọn lớp trên điện thoại, nút Tiếp tục hiển thị đầy đủ" /><br/><b>Tìm điểm xuất phát của mình</b><br/>Chọn lớp, bắt đầu khám phá</td>
    <td align="center"><img src="docs/screenshots/web/04-counting.jpg" width="220" alt="Nhấn ba quả táo, hoàn thành đếm số tương tác" /><br/><b>Tự tay đếm thử</b><br/>Làm trước, rồi hiểu sau</td>
    <td align="center"><img src="docs/screenshots/web/05-feedback.jpg" width="220" alt="Sau khi đúng hiển thị 10 XP và lời giải cụ thể" /><br/><b>Hiểu rõ từng phản hồi</b><br/>Biết đáp án, và biết cả vì sao</td>
  </tr>
</table>

### Web · Trên màn hình lớn hơn, mở rộng sự tò mò

<table width="100%">
  <tr>
    <td width="50%"><img src="docs/screenshots/web/02-subjects.jpg" width="520" alt="Tổng quan các môn học trên desktop" /><br/><b>Học toàn bộ môn, lựa chọn thong thả</b></td>
    <td width="50%"><img src="docs/screenshots/web/03-learning-path.jpg" width="520" alt="Lộ trình học Toán mở ra theo đơn vị của giáo trình" /><br/><b>Theo giáo trình, tiến từng bước một</b></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/web/06-reading.jpg" width="520" alt="Trang sách gốc và bài Vịnh Nga nghe–đọc theo câu" /><br/><b>Trang sách gốc, nghe–đọc theo câu</b></td>
    <td><img src="docs/screenshots/web/08-story-reader.jpg" width="520" alt="Tranh minh họa Chiếc ô nhỏ trước cửa và đọc truyện theo câu" /><br/><b>Trong truyện, khám phá thế giới mới</b></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/web/09-wardrobe.jpg" width="520" alt="Xem trước lớn tủ đồ của Congcong và thẻ sản phẩm" /><br/><b>Đổi cho Congcong một diện mạo khác</b></td>
    <td><img src="docs/screenshots/web/10-review.jpg" width="520" alt="Sổ câu sai ở trạng thái trống, khích lệ thử và cung cấp lối vào củng cố" /><br/><b>Mỗi lần thử, đều là tiến bộ</b></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/web/07-stories.jpg" width="520" alt="Giờ kể chuyện của Congcong và danh sách truyện phân cấp" /><br/><b>Chọn một câu chuyện, cùng đọc</b></td>
    <td><img src="docs/screenshots/web/11-profile.jpg" width="520" alt="Trung tâm cá nhân, báo cáo tuần này và lối vào thành tích" /><br/><b>Lưu lại dấu chân học tập của riêng mình</b></td>
  </tr>
</table>

</details>

### Giao diện gốc iPhone và iPad · 1.0 (6)

Cùng Congcong bắt đầu một tiết học từ bản đồ. Trong phần luyện Toán có thể chọn tầng, kéo trục số, di chuyển hạt tính hoặc ghép hình. Khi trong ngày có câu sai đến hạn, bản đồ học tập còn gợi ý bài luyện chuyên đề của giáo trình hiện tại, mỗi lượt tối đa 5 câu. Cửa sổ rộng trên iPad hiển thị nhiệm vụ mỗi ngày và tiến độ học trong tuần bên cạnh bản đồ; khi thu hẹp cửa sổ có thể chuyển trang từ thanh dưới cùng. Các hình dưới đây là ảnh thực tế chạy App gốc trong trình giả lập.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/ios-1.0-6/home.png" width="190" alt="Bản đồ học tập của giáo trình Toán" /><br/><b>Bản đồ học tập</b></td>
    <td align="center"><img src="docs/screenshots/ios-1.0-6/question.png" width="190" alt="Congcong và câu hỏi trắc nghiệm Toán" /><br/><b>Luyện tập trên lớp</b></td>
    <td align="center"><img src="docs/screenshots/ios-1.0-6/result.png" width="190" alt="Số sao, điểm kinh nghiệm và phần thưởng" /><br/><b>Phần thưởng vượt ải</b></td>
    <td align="center"><img src="docs/screenshots/ios-1.0-6/downloads.png" width="190" alt="Tìm giáo trình offline, xem dung lượng sách và âm thanh" /><br/><b>Quản lý tải xuống</b></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="docs/screenshots/ios-1.0-6/ipad.png" width="390" alt="Lộ trình học và nhiệm vụ hôm nay ở cửa sổ rộng" /><br/><b>Trang học iPad</b></td>
    <td align="center" colspan="2"><img src="docs/screenshots/ios-1.0-6/shop.png" width="390" alt="Cửa hàng iPad trưng bày Congcong bản gốc và 11 trang phục mới" /><br/><b>Cửa hàng đá quý iPad</b></td>
  </tr>
</table>

Congcong bản gốc và cả 11 bộ trang phục đều biết chớp mắt, vẫy tay, mở–khép miệng theo âm lượng đọc, nhảy lên hái sao khi trả lời đúng, và dừng lại suy nghĩ khi trả lời sai. Mở trang phục trong cửa hàng để xem trước các động tác này. [Xem tập hình nhân vật](apps/mobile/ARTWORK.md) · [Chuẩn bị phát hành và phạm vi kiểm thử](apps/mobile/APPSTORE.md) · [Ảnh chụp màn hình lịch sử](docs/ios-ux-gallery.html)

---

## ✨ Tính năng chính

| Tính năng | Mô tả |
|------|------|
| **Kiểm tra theo đơn vị** | Đi theo chương của giáo trình, học xong một bài là luyện được ngay |
| **Giảng giải kiến thức** | 4.480 tiết học thông thường đều có phần giảng giải, mỗi bài theo nhóm câu có tối thiểu 6 câu; [nguồn và phạm vi hệ năm-bốn](docs/five-four-2026-10-27/README.md) |
| **Nghe–đọc bài khóa** | Bài khóa Ngữ văn/Tiếng Anh đọc theo từng câu, hỗ trợ luyện đọc theo, hiển thị trang sách gốc |
| **Ghi âm đọc theo** | Ghi âm và phát lại ngay trong trình duyệt, không tải lên bản ghi; cần HTTPS và quyền micro, chưa có chấm điểm nhận dạng giọng nói |
| **Truyện đọc thêm** | Mỗi đơn vị 2 bài truyện phân cấp do AI tạo + câu hỏi đọc hiểu + tranh minh họa trẻ em |
| **TTS toàn trang** | Câu hỏi, đáp án, phần giảng giải, văn bản truyện đều đọc được; gói đầy đủ cung cấp 119.219 tệp MP3; âm thanh tương ứng với nội dung đã khôi phục đều đầy đủ, tái sử dụng giọng Edge sẵn có và bổ sung những phần còn thiếu, giữ nguyên đường dẫn gốc để tương thích tài nguyên |
| **Giảng giải lần đầu** | Vào tiết học sẽ tự động thử phát, nghe xong mới mở khóa bước tiếp theo; viền nút sẽ có quầng sáng chạy theo tiến độ phát thực, không hiển thị số giây |
| **Tiến độ học tập** | Trình duyệt hiện tại lưu mức độ hoàn thành, tỉ lệ đúng và số sao đọc; chưa có tài khoản đám mây và đồng bộ liên thiết bị |
| **Hệ thống combo** | Trả lời đúng liên tiếp sẽ kích hoạt hiệu ứng combo và lời cổ vũ bằng giọng nói |
| **Sổ câu sai và báo cáo học tập** | Ôn câu sai, mục tiêu mỗi ngày, báo cáo tuần này và giới hạn thời gian học mỗi ngày do phụ huynh đặt |

Trình duyệt có thể hạn chế tự động phát lần đầu; có thể nhấn vào biểu tượng loa nhỏ bên cạnh tiêu đề để khôi phục phát. Khi tắt tiếng hoặc phát thất bại sẽ có tùy chọn "Đọc xong rồi tiếp tục". Xóa dữ liệu trình duyệt sẽ ảnh hưởng đến bản ghi học tập cục bộ.

**Các môn học và phiên bản được bao phủ:**

| Môn học | Phiên bản | Lớp | Truyện đọc thêm |
|------|------|------|----------|
| Toán | Nhân Giáo (人教版) | Lớp 1 đến lớp 6 | — |
| Ngữ văn | Thống Biên (统编版) | Lớp 1 đến lớp 6 | 188 bài |
| Tiếng Anh | Nhân Giáo PEP | Lớp 3 đến lớp 6 | 96 bài |
| Khoa học | Giáo Khoa (教科版) | Lớp 1 đến lớp 6 | — |

**Quy mô tài nguyên Web (v1.9.0)**: 95 cuốn, 5.158 tiết học thông thường, 32.108 câu hỏi thông thường, 721 thử thách, 7.452 câu hỏi thử thách, 1.679 nhóm nghe–đọc và 284 truyện, bao gồm phần tái sử dụng giữa các phiên bản.

**Quy mô tài nguyên gốc (native) (v1.8.3)**: 85 phiên bản giáo trình (71 cuốn phiên bản hiện hành, 14 cuốn tương thích bản cũ), trong đó hệ sáu-ba 59 cuốn, hệ năm-bốn 26 cuốn; 4.480 tiết học thông thường, 635 thử thách theo đơn vị, 27.885 câu hỏi thông thường, 6.375 câu hỏi thử thách, cùng 1.317 bài/nhóm bài khóa và 284 truyện. Đây là thống kê phạm vi bao phủ tài nguyên, không có nghĩa tất cả câu hỏi đã được giáo viên thẩm định từng câu.

Bộ Nhân Giáo Tinh thông lớp 5 kỳ 1 đã được đưa vào giáo trình và tài nguyên giọng nói của phiên bản này, với ID độc lập là `english-g5up-jingtong-2026`; nguồn, phạm vi bao phủ và phương pháp xây dựng xem [giải thích giáo trình #62](docs/issue-62-jingtong-2026.md).

**Trạng thái kiểm toán lịch sử (v1.4.3, không phải quy mô hiện tại)**: 2.356 tiết, 15.117 câu hỏi thông thường và phần giảng giải của bản bổ sung gốc đã được khôi phục; giữ lại 28 tiết, 168 câu của Toán lớp 2 kỳ 1 bản mùa thu 2026, cùng 18 câu của ba tiết trình diễn cảm số trực quan. 24 câu của tiết cảm số gốc được giữ thành ba tiết luyện tập củng cố, câu sai cũ vẫn ôn được theo bản ghi gốc. Toàn kho có 2.387 tiết học thông thường, 15.303 câu, thiếu giảng giải 0, bài một câu 0, bài dưới sáu câu 0. Tổng cộng 20.804 câu hỏi và câu hỏi truyện đã qua kiểm tra chấm điểm thực tế, âm thanh và kiểm tra Docker đều đạt; việc ký duyệt của giáo viên vẫn là hạng mục tồn đọng độc lập. Chi tiết xem [bản ghi kiểm toán và nghiệm thu của phiên bản này](docs/content-audit-v1.4.3.md).

---

## 🚀 Bắt đầu nhanh

### Triển khai mới bằng Docker và nâng cấp bản cũ

Chỉ cần Git và Docker Desktop (Windows/macOS) hoặc Docker Engine + Compose (Linux), không cần cài Node.js, Python, FFmpeg trên máy, cũng không cần API Key của AI. Khuyến nghị dành ít nhất 100 GB dung lượng đĩa để chứa image, bộ nhớ đệm build và tài nguyên tạm.

**Triển khai mới**:

```sh
git clone --branch main https://github.com/wuwangzhang1216/congcong-school.git
cd congcong-school
docker compose build --build-arg ASSETS_RELEASE=v1.9.0
docker compose up -d --no-build --wait --wait-timeout 120
```

Mở [http://localhost:8080](http://localhost:8080). Lần build đầu sẽ tự động tải, xác thực toàn bộ tài nguyên `v1.9.0`, tái sử dụng MP3 đã xác thực và bộ nhớ đệm chuyển đổi, rồi build website.

**Nâng cấp từ bản cũ**: trước khi nâng cấp hãy sao lưu mã tùy chỉnh, chạy các lệnh dưới đây trong thư mục gốc dự án cũ, và giữ nguyên `.env`, tên project Compose cũng như giao thức truy cập, tên miền/IP, cổng ban đầu; nếu trước đó dùng các tham số như `-p`, `-f`, thì mỗi lệnh `docker compose` dưới đây đều giữ nguyên các tham số đó. Sau khi build xong mới thay container, bản ghi học tập trong trình duyệt vẫn được lưu dưới cùng một địa chỉ.

```sh
git switch main
git pull --ff-only origin main
docker compose build --build-arg ASSETS_RELEASE=v1.9.0
docker compose up -d --no-build --force-recreate --wait --wait-timeout 120
```

**Xác nhận dịch vụ khỏe mạnh**: các lệnh dưới đây sẽ hiển thị container `healthy` và in ra `ok`; `wget` chạy bên trong container.

```sh
docker compose ps
docker compose exec -T web wget -q -O - http://127.0.0.1:8080/healthz
```

Sau khi tải lại trang gốc, có thể mở [phần giảng giải Toán tiếng Trung](http://localhost:8080/lesson/g6up/g6up-u4-kp1/) rồi nhấn "Đọc giảng giải", cũng như [bài khóa tiếng Trung](http://localhost:8080/reading/chinese-g5down/chinese-g5down-p20/) rồi nhấn "Đọc câu thứ 5" để xác nhận phát bình thường. Khi dùng cổng tùy chỉnh thì dùng địa chỉ gốc.

**Kiểm thử Docker (v1.4.3) đã đạt**: trên Apple Silicon/ARM64 đã xác thực build mới gói tư liệu đầy đủ, cùng việc nâng cấp từ hai loại container cũ `v1.4.0-content`, `v1.4.2-edge-audio` theo đúng project gốc, cổng gốc. Cả ba container đang chạy đều vượt qua kiểm tra giữ nguyên kho câu hỏi, SHA-256 toàn bộ âm thanh, tham chiếu media, HTTP và Range 206; phần giảng giải tiếng Trung phát hết tự nhiên và mở khóa bước tiếp theo, nâng cấp vẫn giữ mục tiêu học tập trong trình duyệt. Lệnh và phạm vi nghiệm thu xem [hướng dẫn cài đặt Docker](docs/docker.md). Chưa xác thực trên máy chủ x86 hoặc điện thoại/iPad thật trong lượt này.

### Các cách khởi chạy khác

**Tự cài trên Android**: mở `apps/android` bằng Android Studio, hoặc tải APK debug đã build thành công từ GitHub Actions. Hiện tại đây là client trực tuyến tải lớp học qua HTTPS; các bước build, quyền ghi âm và giới hạn đã biết xem [giải thích công trình Android](docs/android.md).

### 1. Clone repo

Các bước dưới đây khởi chạy phiên bản đang chạy trực tuyến. Cần Node.js 20+, Python 3.9+, cùng FFmpeg có `libmp3lame`; hãy thêm Python và FFmpeg vào PATH hệ thống.

```bash
git clone --branch main https://github.com/wuwangzhang1216/congcong-school.git
cd congcong-school
```

### 2. Tải hoặc nâng cấp tài nguyên đầy đủ

Âm thanh, hình ảnh và dữ liệu đi kèm được phân phối qua [Release v1.9.0](https://github.com/wuwangzhang1216/congcong-school/releases/tag/v1.9.0). Âm thanh được chia thành nhiều file ZIP độc lập theo dung lượng, mỗi file không quá 1,4 GB; trình cài đặt bản mới sẽ xác thực từng tệp tài nguyên sẵn có trước, chỉ tải những gói cần cập nhật, giải nén xong lại kiểm tra lần nữa, các thư mục sẵn có cũng được cập nhật bình thường.

```bash
# macOS / Linux: chạy ở thư mục gốc repo
python3 scripts/install-release.py --tag v1.9.0

# Windows PowerShell
py -3 scripts/install-release.py --tag v1.9.0
```

Gói đầy đủ bao gồm MP3, âm thanh theo đường dẫn gốc, dữ liệu, tranh minh họa và trang sách gốc, cùng mã nguồn khớp phiên bản và website dựng sẵn tùy chọn. `manifest.json`, `files.jsonl` và `SHA256SUMS` cung cấp phần đính kèm và xác thực từng tệp. Trình cài đặt bản mới trong repo mặc định cập nhật tăng dần theo gói: những gói mà tệp cục bộ hoàn toàn trùng với phiên bản đích sẽ không tải lại, `--dry-run` cho phép xem trước các gói cần thiết và dung lượng. Lần cài đặt đầy đủ đầu tiên khuyến nghị dành ít nhất 80 GB cho việc tải, lưu tạm và cài đặt, chưa tính bản sao lưu sẵn có; khi có thay đổi cục bộ hãy sao lưu trước. Cập nhật tăng dần, tải riêng từng tài nguyên, cài đặt offline và lệnh xác thực xem [hướng dẫn cài đặt và nâng cấp](docs/release-install.md).

### 3. Chạy Web

```bash
npm ci
npm run dev
```

Truy cập [http://localhost:3000](http://localhost:3000). Build tái sử dụng âm thanh trong gói và bộ nhớ đệm chuyển đổi đã xác thực, không cần gọi TTS trực tuyến. Build production chạy `npm run build`, xuất ra `apps/web/out/`; kiểm tra kiểu dùng `npm run type-check`.

**Dùng trực tiếp website dựng sẵn**: không cần Git, Node.js hay FFmpeg. Tải `install-release.py` bản mới từ Release rồi chạy:

```bash
python3 install-release.py --tag v1.9.0 --mode static --root ChinaStudyFree-site
python3 -m http.server 8080 --directory ChinaStudyFree-site
```

Mở [http://localhost:8080](http://localhost:8080). Khi nâng cấp site tĩnh sẵn có, trỏ `--root` vào thư mục site gốc; trang, dữ liệu và âm thanh sẽ được cập nhật cùng lúc. Khi host chính thức hãy dùng máy chủ tĩnh hỗ trợ HTTP Range, và làm mới bộ nhớ đệm CDN sau khi phát hành.

### Máy tính, điện thoại và triển khai

Máy tính dùng thanh bên và bố cục đọc màn hình rộng, điện thoại dùng điều hướng đáy và đọc một cột. Phiên bản trực tuyến trước đó đã kiểm tra 23 loại trang × 7 kích thước (320×568 đến 1920×1080), và kiểm thử đầy đủ việc trả lời câu hỏi, đọc, làm mới khôi phục, câu sai, cửa hàng và giới hạn thời gian của phụ huynh. Bản cập nhật `main` ngày 2026-10-05 còn vượt qua 45 kiểm tra HTTP trực tuyến, đối chiếu đầy đủ tệp và tham chiếu media, đồng thời xác thực phần giảng giải tiết học và tiến độ viền phát ở các chiều rộng 320, 390 và 1440 pixel. Việc mô phỏng kích thước điện thoại không tương đương với nghiệm thu trên máy thật: phần phát và quyền micro trên iPhone/Android thật, trình duyệt tích hợp trong Douyin vẫn cần kiểm tra lại. Chi tiết xem [báo cáo kiểm thử sâu Web](https://github.com/wuwangzhang1216/congcong-school/blob/codex/publish-tested-web/docs/web-deep-qa-2026-10-03.md).

Trực tuyến dùng S3 riêng tư + CloudFront HTTPS ở khu vực Tokyo, dùng liên kết do AWS cung cấp; không có EC2/Lightsail, cơ sở dữ liệu hay backend nghiệp vụ. Tính phí theo lưu trữ, số yêu cầu và lưu lượng, không có khoản phí máy chủ cố định 7,50 USD/tháng. Các bước triển khai xem [hướng dẫn triển khai Web trên AWS](https://github.com/wuwangzhang1216/congcong-school/blob/main/docs/aws-web-deployment.md).

### 4. Chạy iOS

Cần macOS + Xcode 16+ + [XcodeGen](https://github.com/yonaskolb/XcodeGen):

```bash
brew install xcodegen      # cài lần đầu
cd apps/mobile
xcodegen generate          # tạo .xcodeproj
open ChinaTextbookStudy.xcodeproj
```

Trong Xcode chọn trình giả lập iPhone / iPad, nhấn Cmd+R là chạy được. App tích hợp sẵn dữ liệu Toán lớp 1 kỳ 1 bản cũ và bản chỉnh sửa 2026, cùng âm thanh AAC của bài đầu tiên mỗi bản và hoạt động khởi đầu bản chỉnh sửa; phần hướng dẫn người mới ưu tiên hiển thị giáo trình hiện hành, chọn Toán lớp 1 bản mới cũng có thể bắt đầu bài đầu tiên offline. Mã nguồn hiện tại đi kèm danh mục 85 cuốn của v1.8.3, hỗ trợ hệ sáu-ba và hệ năm-bốn. Các giáo trình khác và âm thanh đầy đủ được tải theo nhu cầu. Vào "Quản lý tải xuống" từ "Đổi giáo trình", "Của tôi" hoặc "Cài đặt", có thể xếp hàng, hủy, thử lại và gỡ tài nguyên offline theo từng cuốn. Nâng cấp gói seed sẽ giữ lại giáo trình và âm thanh đã tải.

**Đặc điểm của bản iOS:**
- **Nâng cấp UX gốc của Congcong School**: hướng dẫn người mới bốn bước, trang chủ học tiếp, điều hướng có chữ, danh sách câu sai và đọc có thể lọc, khu thao tác đọc cố định, màn kết quả có thể quay thẳng về lộ trình; hỗ trợ cỡ chữ động và chia cột trên iPad. Ảnh chụp thực tế và kết quả nghiệm thu xem [thư viện UX iOS](docs/ios-ux-gallery.html).

- SwiftUI gốc (không phải React Native), hỗ trợ iPhone + iPad (iPad tự động bố cục chia cột)
- Logic nghiệp vụ (SRS / chấm điểm / thành tích / rương báu / linh vật) được dịch từng tệp từ `packages/core` sang Swift
- Âm thanh: Opus được chuyển mã trước sang AAC m4a, phát bằng `AVAudioPlayer`, không phụ thuộc bộ giải mã bên thứ ba
- Dữ liệu được tải theo từng cuốn từ GitHub Release theo nhu cầu, không cần tải hết giáo trình khi khởi động lần đầu
- Bao gồm unit test và UI test (vòng trả lời khép kín, xác nhận thoát, điều hướng tab, mua trang phục, nhiệm vụ mỗi ngày)

**Hệ thống thiết kế thống nhất (`DesignSystem/`)**

Toàn bộ các nền tảng dùng chung một bộ token, không trang nào rơi về control hệ thống gốc:

| Token | Nội dung |
|------|------|
| `DuoColors` | Màu thương hiệu + màu ngữ nghĩa (`bg` / `surface` / `border` / `ink`…), **lấy sáng làm chủ đạo, tối là tùy chọn**, cùng một mã tự động thích ứng |
| `DuoFont` | Vai trò cỡ chữ bo tròn (display / title / heading / body / caption…), gốc thống nhất `.fontDesign(.rounded)` |
| `DuoLayout` | Ba nhóm token `Space` / `Radius` / `Motion`, toàn cục dùng chung một bộ đường cong chuyển động |
| `DuoButtonStyle`·`DuoCardStyle` | Cảm giác nhấn với "viền dưới" nổi khối mang tính biểu tượng |

**Trải nghiệm học tập**

- Lộ trình là trang chủ: nút hiện tại có hiệu ứng "thở" + vòng tiến độ đơn vị thực, nhấn vào hiện bong bóng bắt đầu
- Sai thì luyện lại: thanh tiến độ chỉ tiến khi trả lời đúng, và chắc chắn sẽ đi hết; câu sai tự động vào sổ câu sai SRS
- Chặn khi hết tim, xác nhận hai lần khi thoát, rung màn và lắc thẻ khi sai, mỗi lần chọn đều có phản hồi xúc giác và hiệu ứng âm thanh
- Màn kết quả ăn mừng chuỗi thắng và đạt mục tiêu mỗi ngày; ôn câu sai không trừ tim và vẫn thưởng điểm kinh nghiệm
- Bài khóa/truyện hỗ trợ "Đọc toàn văn" tô sáng theo từng câu, đọc xong thưởng điểm kinh nghiệm
- Linh vật "Congcong" (gấu trúc) được vẽ bằng SwiftUI Canvas, có thở, chớp mắt và phản ứng cảm xúc

**Hệ thống trang phục (vòng khép kín earn → spend → express)**
- Dùng đá quý kiếm được khi học để mua skin / chủ đề / nền bài học, mua là trang bị ngay
- **Skin**: 11 phụ kiện (mũ cử nhân, kính gọng tròn, vương miện, mũ pháp sư, mũ phi hành gia, tai nghe DJ…) vẽ trực tiếp lên người Congcong, có hiệu lực toàn cục
- **Chủ đề**: 10 bộ phối màu vẽ lại màu thương hiệu toàn cục qua `DuoColors.themeOverride`; chủ đề hệ tối (chế độ đêm / đen obsidian) tự động chuyển sang giao diện tối
- **Nền bài học**: 8 kiểu gradient áp dụng cho trang trả lời, tự động giảm cường độ theo nhu cầu tương phản, đảm bảo câu hỏi luôn đọc được
- Mỗi ô trong cửa hàng đều là **xem trước thời gian thực**: ô skin là chính Congcong đang đeo phụ kiện đó, ô chủ đề là màu thật của chủ đề đó

**Cơ chế giữ chân**

- **Nhiệm vụ mỗi ngày**: mỗi ngày 3 nhiệm vụ khác loại (kiếm kinh nghiệm / hoàn thành tiết nhỏ / ôn câu sai / đọc bài khóa),
  sinh ra xác định dựa trên ngày làm hạt giống (seed) — mở bất cứ lúc nào trong cùng một ngày cũng là một bộ như nhau, và không cần máy chủ;
  hoàn thành xong có thể nhận thưởng đá quý
- **Báo cáo tuần này**: biểu đồ cột điểm kinh nghiệm 7 ngày gần nhất + so sánh tăng giảm với tuần trước, như một cách "so với chính mình" của bản offline
- **Nhắc chuỗi thắng**: thông báo cục bộ tùy chọn, nhắc giữ chuỗi thắng lúc 20:00 mỗi tối; nếu hôm đó đã học thì tự động dời sang
  hôm sau, tuyệt đối không làm phiền. Mặc định tắt, chỉ xin quyền hệ thống khi bật trong phần cài đặt

Thêm chi tiết liên quan đến phát hành App Store xem [`apps/mobile/APPSTORE.md`](apps/mobile/APPSTORE.md).

### 5. (Tùy chọn) Chạy Pipeline tạo dữ liệu

Phiên bản, danh mục, nguồn và phạm vi thẩm định của 26 cuốn mới bổ sung lần này xem [báo cáo đối chiếu hệ năm-bốn](docs/five-four-2026-10-27/README.md); bản ghi lịch sử khôi phục kho câu hỏi gốc xem [kiểm toán bản cũ](docs/content-audit-v1.4.3.md). Quy trình hiệu chỉnh độ khó lịch sử và chỉnh sửa phần đọc mở rộng Ngữ văn xem [giải thích kiểm toán chất lượng nội dung và nâng cấp](https://github.com/wuwangzhang1216/congcong-school/blob/codex/publish-tested-web/docs/content-quality-review.md).

Việc bổ sung âm thanh tiếng Trung hiện dùng Edge TTS, mặc định 4 luồng song song, mỗi giây khởi động tối đa 2 lần tổng hợp (kể cả thử lại), khi thất bại sẽ lùi theo cấp số nhân. Các lệnh tạo dữ liệu dưới đây chỉ dùng để tạo lại sau khi sửa nội dung; cài đặt và build Release dựng sẵn không cần gọi TTS trực tuyến. Khi viết lại nội dung nên hoàn thành việc duyệt mẫu trước, rồi mới đồng bộ văn bản, tranh minh họa, âm thanh, và giữ bản sao lưu dữ liệu gốc.

Nếu cần tạo lại dữ liệu kho câu hỏi từ PDF giáo trình:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Cấu hình .env (điền API Key)

# Tạo kho câu hỏi
python scripts/quiz/pipeline.py --subject all

# Tạo truyện đọc thêm
python scripts/stories/pipeline.py --subject all

# Tạo tranh minh họa cho truyện
python scripts/stories/images.py --subject all

# Bổ sung âm thanh cho nội dung tiếng Trung đã sửa (cần mạng; không cần chạy khi cài Release)
pip install 'edge-tts>=7.0'
python scripts/tts/collect_texts.py
python scripts/tts/edge_tts_batch.py --language Chinese --workers 4 --requests-per-second 2

# Build dữ liệu frontend
npm run build:data --workspace=china-study-free
```

---

## 🏗️ Cấu trúc dự án

```
ChinaStudyFree/
│
├── scripts/
│   ├── quiz/                       # Pipeline tạo kho câu hỏi
│   │   ├── pipeline.py             #   PDF → dàn ý → kho câu hỏi
│   │   ├── prompts.py              #   Mẫu Prompt AI (tùy biến theo môn)
│   │   └── subjects.py             #   Cấu hình môn / phiên bản / lớp
│   ├── stories/                    # Pipeline tạo truyện đọc thêm
│   │   ├── pipeline.py             #   dàn ý → truyện phân cấp + câu hỏi đọc hiểu
│   │   ├── prompts_story.py        #   Mẫu Prompt truyện + JSON Schema
│   │   └── images.py               #   Tạo tranh minh họa bằng Gemini AI
│   ├── passages/                   # Trích xuất bài khóa
│   │   ├── extract_passages.py     #   PDF → JSON bài khóa theo câu
│   │   └── render_pages.py         #   PDF → trang sách gốc JPG
│   ├── tts/                        # Tổng hợp giọng nói TTS
│   │   ├── collect_texts.py        #   Quét toàn bộ văn bản, tạo danh sách cần tổng hợp
│   │   └── api_tts.py              #   Tổng hợp hàng loạt bằng API DashScope
│   ├── install-release.py          # Xác thực và cài/nâng cấp tài nguyên Release (nhánh phiên bản trực tuyến)
│   ├── download-assets.sh          # Trình tải tài nguyên bản cũ (Linux/macOS)
│   ├── download-assets.ps1         # Trình tải tài nguyên bản cũ (Windows)
│   └── package-release.sh          # Đóng gói tài nguyên thành phần đính kèm Release
│
├── output/                         # Sản phẩm Pipeline (dàn ý + kho câu hỏi JSON)
│   ├── math/chinese/english/science/
│   │   ├── outlines/               #   Dàn ý kiến thức giáo trình
│   │   └── quizzes/                #   Kho câu hỏi theo đơn vị
│
├── data/                           # Dữ liệu nguồn (tải qua Release)
│   ├── passages/                   #   JSON nguồn nghe–đọc bài khóa (Ngữ văn/Tiếng Anh)
│   └── stories/                    #   JSON nguồn truyện đọc thêm (Ngữ văn/Tiếng Anh)
│
├── packages/core/                  # Logic nghiệp vụ dùng chung TypeScript (runtime bản Web + bản thiết kế dịch sang iOS)
│
└── apps/
    ├── mobile/                         # Bản iOS SwiftUI (iPhone + iPad)
    │   ├── project.yml                 #   Định nghĩa project XcodeGen
    │   ├── ChinaTextbookStudy/
    │   │   ├── App/                    #   SwiftUI @main + NavigationStack/SplitView + định tuyến
    │   │   ├── DesignSystem/           #   DuoColors / DuoFont / DuoLayout / Button / Card / Effects
    │   │   ├── Models/                 #   CoreTypes.swift (dịch từ packages/core/types.ts)
    │   │   ├── Domain/                 #   SRS / Grade / Achievements / Chest / Cosmetics / MascotTriggers
    │   │   ├── Services/               #   DataLoader / AssetDownloader / AudioPlayer / Haptic / SFX
    │   │   ├── Stores/                 #   ProgressStore / SettingsStore (lưu trữ bền)
    │   │   ├── Features/               #   Onboarding / Home / Lesson / Review / Reading /
    │   │   │                           #   Stories / Shop / Profile / Settings / Achievements
    │   │   └── Components/             #   PathMapView / MascotView / BottomTabBar / thành phần phản hồi & ăn mừng
    │   ├── ChinaTextbookStudyTests/    #   Unit test (logic nghiệp vụ + nhiệm vụ mỗi ngày)
    │   └── ChinaTextbookStudyUITests/  #   UI test (vòng trả lời / điều hướng / trang phục / nhiệm vụ)
    │
    └── web/                            # Frontend Next.js (nguyên là frontend/)
        ├── scripts/
        │   └── build-data.ts           #   Build output/ + data/ → public/data/
        ├── src/
        │   ├── app/                    # Định tuyến và các trang
        │   │   ├── book/               #   Chi tiết giáo trình / lộ trình học
        │   │   ├── reading/            #   Nghe–đọc bài khóa
        │   │   ├── stories/            #   Đọc truyện đọc thêm + trả lời
        │   │   ├── lesson/             #   Trang trả lời câu hỏi
        │   │   ├── grade/              #   Tổng quan theo lớp
        │   │   ├── profile/            #   Hồ sơ học tập
        │   │   ├── review/             #   Ôn lại câu sai
        │   │   └── shop/               #   Cửa hàng / phần thưởng
        │   ├── components/             # Thành phần UI
        │   ├── lib/                    # Thư viện tiện ích (TTS, hiệu ứng âm thanh, trạng thái)
        │   ├── store/                  # Quản lý trạng thái Zustand
        │   └── types/                  # Định nghĩa kiểu TypeScript
        └── public/
            ├── audio/                  # Âm thanh TTS (tải qua Release)
            ├── data/                   # Kho câu hỏi + truyện JSON (tải qua Release)
            ├── story-images/           # Tranh minh họa truyện AI (tải qua Release)
            └── textbook-pages/         # Hình trang sách gốc (tải qua Release)
```

---

## 📖 Nguồn giáo trình và bản quyền

Cấu trúc giáo trình mà dự án này trích dẫn đến từ dự án mã nguồn mở [TapXWorld/ChinaTextbook](https://github.com/TapXWorld/ChinaTextbook).

**Lưu ý về nội dung**:

1. Gói tài nguyên bao gồm dàn ý kiến thức giáo trình, văn bản bài khóa và trang sách gốc; bản quyền văn bản và hình ảnh giáo trình thuộc về các chủ sở hữu quyền tương ứng
2. Bài luyện tập theo đơn vị và truyện đọc thêm do AI tạo và liên tục được chỉnh sửa, nội dung tạo ra vẫn cần giáo viên thẩm định
3. Giấy phép mã MIT của dự án không đồng nghĩa với việc trao quyền sử dụng nội dung giáo trình của bên thứ ba
4. Nếu các bên liên quan đến bản quyền cho rằng dự án này tồn tại bất kỳ vấn đề nào, xin liên hệ với chúng tôi, chúng tôi sẽ phản hồi và xử lý ngay lập tức

---

## 🤝 Cách tham gia

Đây là một **dự án phi lợi nhuận thuần túy**, chúng tôi rất hoan nghênh mọi hình thức tham gia:

- 👩‍🏫 **Giáo viên trực tiếp đứng lớp**: giúp chúng tôi thẩm định chất lượng câu hỏi, chỉ ra lỗi, góp ý dạng câu hỏi
- 👨‍👩‍👧 **Phụ huynh**: chia sẻ nền tảng đến những gia đình cần, phản hồi trải nghiệm sử dụng của con
- 💻 **Lập trình viên**: gửi PR sửa lỗi, thêm tính năng, tối ưu UI
- 🎨 **Nhà thiết kế**: giúp chúng tôi làm cho giao diện thân thiện và thú vị hơn với trẻ
- 📣 **Bất kỳ ai**: kể về dự án này cho một thầy cô ở trường tiểu học vùng quê

---

## 🛣️ Lộ trình

- [x] Pipeline Toán, Ngữ văn, Tiếng Anh, Khoa học
- [x] Frontend Web (kiểm tra theo đơn vị / giảng giải kiến thức / lộ trình học)
- [x] Web tương thích đọc MP3 và ghi âm đọc theo phát lại trong trình duyệt
- [x] Kiểm thử sâu bố cục PC / mobile và triển khai S3 Tokyo + CloudFront
- [x] Nghe–đọc bài khóa (Ngữ văn / Tiếng Anh, 779 bài)
- [x] Đọc truyện đọc thêm (Ngữ văn 188 bài + Tiếng Anh 96 bài, có tranh minh họa AI)
- [x] Bản iOS (SwiftUI, iPhone + iPad)
- [x] Hệ thống thiết kế thống nhất iOS và trải nghiệm học tập game hóa (lấy sáng làm chủ đạo + tối tùy chọn)
- [x] Vòng khép kín hệ thống trang phục (skin / chủ đề / nền bài học mua xong có hiệu lực toàn cục)
- [x] Cơ chế giữ chân (nhiệm vụ mỗi ngày / báo cáo tuần này / nhắc chuỗi thắng qua thông báo)
- [x] Nâng cấp phần đọc mở rộng Ngữ văn; cấu trúc toàn kho, tài nguyên và kiểm toán phạm vi hiện đã công khai, xem [báo cáo kiểm toán](docs/content-audit-v1.4.3.md)
- [x] Bổ sung Edge TTS tiếng Trung và thay toàn bộ âm thanh GPT cũ đã biết, đã xác thực tính đầy đủ và phát thực tế
- [x] [Gói tư liệu đầy đủ bản sửa v1.4.3-content-restored](https://github.com/wuwangzhang1216/congcong-school/releases/tag/v1.4.3-content-restored): khôi phục kho câu hỏi, gói âm thanh Edge, các trang, dữ liệu, danh sách xác thực và hướng dẫn cài đặt
- [x] [Triển khai Docker nội bộ gia đình / trường học](docs/docker.md): build mới bản mới, nâng cấp bản cũ và xác thực phát âm thanh tiếng Trung đều đạt (ARM64)
- [x] Toán lớp 2 kỳ 1 bản mùa thu 2026 (28 tiết, 168 câu), giữ nguyên định tuyến và tiến độ bản cũ
- [x] Nhiều hồ sơ học tập của nhiều trẻ trên cùng một trình duyệt, cùng xuất / nhập sao lưu thủ công bản ghi học tập
- [x] Công trình Android WebView và build APK qua CI, xem [giải thích công trình Android](docs/android.md)
- [x] Bổ sung kho câu hỏi RealRouter / GPT Luna và phát hành v1.4.0-content (2.356 tiết, 15.117 câu, đều có giảng giải và mỗi bài ít nhất 6 câu)
- [x] Kho câu hỏi đã bổ sung và khôi phục được hợp nhất vào `main`, giữ nguyên tiết học và tính năng bản mới; build, đóng gói, triển khai và CI bổ sung kiểm tra giữ nguyên nội dung từng tiết, từ chối việc kho câu hỏi bị thụt lùi
- [ ] Giáo viên ký duyệt toàn kho, thẩm định ngữ nghĩa từng câu và nghe duyệt thủ công; phần đọc duyệt bằng mô hình và kiểm tra kỹ thuật hiện tại không tương đương với việc giáo viên đã ký duyệt
- [ ] Nội dung Đạo đức và Pháp luật (道德与法治)
- [ ] Bản ghi học tập trên đám mây và tự động đồng bộ liên thiết bị (hiện hỗ trợ di chuyển sao lưu thủ công)
- [ ] Bản dành cho giáo viên và báo cáo học tập theo lớp
- [ ] Nghiệm thu đầy đủ trên máy iOS / Android thật, ký chính thức và phát hành lên app store

Lộ trình bao gồm cả các hạng mục đã hoàn thành trong lịch sử, phiên bản và quy mô tài nguyên hiện tại xem hướng dẫn cài đặt và nâng cấp ở trên. Gói tư liệu đầy đủ hỗ trợ cài đặt offline sau khi tải; lần build đầu bằng Docker cần mạng để tải tài nguyên. Ghi âm đọc theo trong mạng nội bộ trường học cần HTTPS; việc tiền-cache offline toàn kho qua PWA và nghiệm thu trên điện thoại / iPad thật vẫn cần bổ sung.

---

## 📜 Giấy phép

Dự án này phát hành mã nguồn mở theo **Giấy phép MIT**, chi tiết xem [LICENSE](LICENSE).

Copyright (c) 2026 wangzhang wu

---

## 💌 Lời cuối

> Chúng tôi không biết dự án này sẽ đi được bao xa,
> nhưng chúng tôi biết, chỉ cần thêm một đứa trẻ nhờ nó mà làm đúng thêm một câu,
> hiểu thêm một điểm kiến thức, thích thêm một môn học,
> thì việc này đã là xứng đáng.

Nếu bạn đồng cảm với lý tưởng của chúng tôi, hãy ⭐ Star ủng hộ, và cũng hoan nghênh bạn chuyển tiếp nó đến bất kỳ thầy cô và phụ huynh nào bạn quen biết.

**Để mỗi đứa trẻ Trung Quốc, đều có thể học trong khi chơi.**
