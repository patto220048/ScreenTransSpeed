# Screen Trans Speed

App dịch màn hình cho Windows: quét một vùng chữ trên màn hình, rê chuột lên ô vật phẩm trong game, gõ chữ để dịch nhanh, **dịch cả văn bản dài và tệp** (.txt, phụ đề .srt, Word, PDF), hoặc **dịch giọng nói đang phát trên máy thành phụ đề** — gần như tức thì.

Dịch bằng **Claude** (chính xác nhất, tốn phí theo khóa API của bạn), **Google** (miễn phí), hoặc **model chạy ngay trên máy** (miễn phí, không cần mạng khi dịch).

> Phiên bản hiện tại: **1.5.0** · Windows 10/11 64-bit · [Tải bản mới nhất](https://github.com/patto220048/ScreenTransSpeed/releases/latest) · Hướng dẫn đầy đủ: [HUONG_DAN.md](HUONG_DAN.md)

---

## Tính năng chính

### 1. Dịch vùng chữ trên màn hình

Giữ `Ctrl+Alt` + kéo chuột trái quanh vùng chữ → bản dịch hiện trong khung nổi. Khung có nút đổi ngôn ngữ, đổi bộ dịch, ghim cố định, chép, sửa bản dịch; kéo được, co giãn được.

| Phím | Việc |
|---|---|
| `Ctrl+Alt` + chuột trái | Quét vùng và dịch |
| `Ctrl+Alt` + chuột phải | Dịch ô mô tả vật phẩm/kỹ năng dưới con trỏ |
| `Ctrl+Alt+X` | Dịch vùng quanh con trỏ (không cần kéo) |
| `Ctrl+Alt+R` | Dịch lại vùng vừa quét |
| `Ctrl+Alt+L` | Dịch trực tiếp: chữ trong vùng đổi là tự dịch lại |
| `Ctrl+Alt+C` | Dịch chữ trong clipboard |
| `Ctrl+Alt+T` | Ô gõ chữ để dịch |
| `Ctrl+Alt+V` | **Dịch giọng nói** (phụ đề) |
| `Ctrl+Alt+H` | Ẩn/hiện khung dịch |
| `Ctrl+Alt+S` | Chuyển nhanh Claude ↔ model miễn phí |

Đổi phím ở **Thiết lập → Phím tắt**.

### 2. Dịch ô vật phẩm trong game

Rê chuột lên vật phẩm rồi bấm `Ctrl+Alt` + chuột phải: app tự tìm ô mô tả quanh con trỏ và dịch, bản dịch hiện ở phía đối diện để không che ô. Tên riêng giữ nguyên tiếng Anh; món đã dịch hiện ngay từ bộ nhớ ở lần sau.

![Dịch ô vật phẩm](docs/images/item_translate.png)

### 3. Ô gõ chữ để dịch (`Ctrl+Alt+T`)

Mặc định ô chỉ **một dòng gọn**: nút ngôn ngữ (vd. `Auto → EN`), ô gõ, 📄 dịch tệp, 👁 hiện đủ, 📌 ghim. Gõ từ/câu rồi Enter là dịch, không cần quét chuột. Chọn **Từ** / **sang** (Việt, Anh, Nhật, Hàn, Trung giản thể & phồn thể, Pháp, Đức, Tây Ban Nha, Nga, Thái), `F2` đảo chiều, **Copy** (tự chép) để dán ngay vào khung chat game bằng `Ctrl+V`. Ô kéo đi được, co giãn được, ghim được; khung dịch đi theo ô.

![Ô gõ chữ và khung dịch](docs/images/typebox.png)

### 4. Dịch giọng nói thành phụ đề (`Ctrl+Alt+V`) — mới ở 1.4.2

Nghe âm thanh **đang phát trên máy** (video, livestream, game, cuộc gọi) và hiện phụ đề tiếng Việt chạy cuốn chiếu ở cuối màn hình. Chạy hoàn toàn trên máy, miễn phí:

- **Nghe:** Whisper turbo trên card NVIDIA (~0,1 giây mỗi lần nghe) hoặc Whisper small trên CPU.
- **Dịch:** Hy-MT3 1.8B (Tencent) trên máy (~0,1 giây mỗi câu); chưa tải thì dùng Google.
- **Mỗi câu một hàng**, căn giữa; câu cũ trượt lên và mờ dần, chữ mới hiện dần. Dòng nhỏ phía trên là chữ gốc đang nghe.
- **⚡ Chế độ nhanh:** dịch theo cụm từ đã nghe chắc, không chờ hết câu — chữ dịch chỉ chậm hơn lời nói ~0,8 giây (chế độ thường ~2 giây nhưng câu trọn ý hơn).

![Phụ đề giọng nói](docs/images/voice_subtitle.png)

**Chọn nguồn âm thanh:** nút 🔊 bên trái thanh phụ đề — nghe **tất cả âm thanh trên máy**, hoặc **chỉ một app** (vd. chỉ Chrome, bỏ qua tiếng Discord). App được chọn chưa mở thì thanh ghi "⏳ chờ mở…" và tự nghe khi app mở.

![Chọn nguồn âm thanh](docs/images/voice_source_menu.png)

Khi bật, thanh phụ đề hiện tiến trình nạp model lên card:

![Đang nạp model](docs/images/voice_loading.png)

### 5. Dịch văn bản dài và tệp — mới ở 1.5.0

Dán đoạn dài vào ô gõ (hoặc chép rồi `Ctrl+Alt+C`) là mở cửa sổ đọc: **bản gốc | bản dịch** cuộn cùng nhau, cùng số dòng. Kéo thả **tệp** `.txt` `.md` `.srt` `.vtt` `.docx` `.pdf` vào cửa sổ: dịch xong tự lưu bản dịch cạnh tệp gốc, giữ định dạng (phụ đề giữ mốc thời gian, Word giữ tiêu đề/bảng/hình). Chọn Hy-MT3 (miễn phí), Google hoặc Claude Haiku.

![Dịch văn bản dài](docs/images/dich_van_ban.png)

### 6. Model miễn phí chạy trên máy

**Thiết lập → Model miễn phí**: tải Hy-MT3 (dịch chữ), các model AI qua Ollama (đọc được ảnh), và **bộ nghe Whisper** cho dịch giọng nói. Tải chạy nền, tải tiếp được khi bị ngắt, mọi tệp được kiểm tra mã SHA-256.

![Thiết lập → Model miễn phí](docs/images/settings_models.png)

Lần đầu mở app, có hộp đề nghị tải sẵn (không bắt buộc, app tự đánh dấu theo cấu hình máy và chỗ trống trên ổ):

![Tải sẵn lần đầu](docs/images/first_run.png)

### 7. Khác

- **Hồ sơ game** (thuật ngữ song ngữ, từ giữ nguyên) — áp dụng cho cả dịch chữ và dịch giọng nói. **Thêm hồ sơ** tự nhận game trên máy và đọc wiki của game để lập danh sách tên riêng, biệt danh, thuật ngữ.
- **Bộ nhớ dịch**: câu đã dịch hiện ngay lần sau; sửa bản dịch và app nhớ bản sửa.
- **Ưu tiên game**: tự gỡ model khỏi card đồ hoạ khi lâu không dùng.
- **Tự cập nhật** qua GitHub Releases.

---

## Cài đặt

1. Tải `ScreenTransSpeed_Setup.exe` ở [trang phát hành](https://github.com/patto220048/ScreenTransSpeed/releases/latest) và cài.
2. Lần đầu mở: chọn bộ dịch (nhập khóa API Claude, hoặc dùng Google / model miễn phí), tuỳ chọn tải sẵn model.
3. App chạy ở khay hệ thống; nhấn `Ctrl+Alt` + kéo chuột trái để dịch.

**Dung lượng model (tuỳ chọn):**

| Gói | Tải | Chiếm ổ |
|---|---|---|
| Hy-MT3 1.8B (model dịch) | 1,3 GB | 1,3 GB |
| Whisper turbo cho card NVIDIA | 1,3 GB | 1,9 GB |
| Whisper small cho CPU | 274 MB | 290 MB |

Model lưu cạnh thư mục model của Ollama nếu đã chọn, nếu không ở `%LOCALAPPDATA%\DichManHinh` (không nằm trong OneDrive).

---

## Lịch sử cập nhật

### 1.5.0 — 19/12/2026

**Mở app nhanh hơn 3 lần**
- Biểu tượng khay sẵn sàng sau **0,7 giây** kể từ lúc bấm mở, trước đây là 2,3 giây (đo 3 lần, máy RTX 4070 SUPER).
- Nguyên nhân: lúc dựng menu khay, app hỏi thử Ollama. Ollama không chạy thì Windows mất khoảng 1,5 giây mới báo "từ chối kết nối", và app đứng chờ trong lúc đó.
- Cách sửa:
  - app thử cổng Ollama nhanh (tối đa 0,25 giây) trước khi hỏi;
  - menu "Bộ dịch" chỉ được dựng khi bạn mở nó. Mở menu này cũng nhanh hơn: 0,3 giây, trước đây 1,6 giây.
- Hy-MT3 vẫn nạp ngầm sau khi app mở (khoảng 2,7 giây) và không chặn thao tác.

**Mở Thiết lập nhanh hơn, có báo "Đang mở…"**
- Bấm mở Thiết lập thì ngay lập tức hiện khung nhỏ **"Đang mở Thiết lập…"** và con trỏ chờ, nên app không còn trông như bị đứng. Cửa sổ "Dịch văn bản dài / tệp" cũng có khung này.
- Lần mở đầu giờ mất **0,37 giây**, trước đây 1,56 giây. Các lần sau khoảng 0,2 giây.
- Những chỗ đã sửa:
  - kiểm tra card NVIDIA bằng tệp driver `nvcuda.dll`, không gọi PowerShell nữa (trước mất 0,36 giây);
  - hỏi Ollama: chờ tối đa 0,1 giây, bỏ qua nếu máy không cài Ollama, và dùng lại kết quả trong 3 giây;
  - khoảng 5 giây sau khi app mở, app tranh thủ lúc rảnh để nạp trước font chữ Nhật/Hàn/Thái của danh sách ngôn ngữ và thư viện giọng nói (trước đây làm lần mở đầu chậm thêm 0,5 giây).

![Đang mở](docs/images/dang_mo.png)

**Dịch văn bản dài và dịch tệp**
- Cửa sổ mới **"Dịch văn bản dài / tệp…"**: bản gốc bên trái, bản dịch bên phải. Hai bên **cuộn cùng nhau** và có **cùng số dòng**, nên đọc đối chiếu dễ. Dòng nào dịch xong thì hiện ngay dòng đó, có thanh tiến độ, thời gian còn lại và nút **Dừng**.
- Mở cửa sổ này bằng một trong các cách:
  - dán đoạn dài (trên 400 ký tự hoặc từ 6 dòng) vào ô gõ dịch rồi Enter;
  - chép đoạn dài rồi bấm **Ctrl+Alt+C**;
  - menu khay **"Dịch văn bản dài / tệp…"**;
  - **chuột phải lên khung ô gõ dịch** hoặc menu ngôn ngữ → **"Dịch văn bản dài / tệp…"**. Nút **📄 dịch tệp** hiện sẵn trên khung (cả chế độ gọn lẫn đầy đủ) và có trong menu khay; không dùng thì tắt bằng **"Hiện nút 📄 dịch tệp trên khung"** trong menu chuột phải.
- Đoạn dài được chia theo câu (tối đa khoảng 600 ký tự mỗi mẩu) nên không còn bị cắt cụt. Dòng trống, số, đường kẻ và khoảng thụt đầu dòng giữ nguyên.
- **Dịch tệp**: bấm **Mở tệp…** hoặc kéo thả tệp vào cửa sổ. Dịch xong, app tự lưu bản dịch cạnh tệp gốc và không ghi đè tệp đã có:
  - **.txt / .md**: giữ nguyên từng dòng;
  - **.srt / .vtt** (phụ đề): chỉ dịch lời thoại, giữ số thứ tự và mốc thời gian, ví dụ `phim.srt` thành `phim.vi.srt`;
  - **.docx** (Word): dịch từng đoạn, giữ kiểu đoạn (tiêu đề…), bảng và hình. Định dạng in đậm/nghiêng bên trong một đoạn được gộp theo phần đầu đoạn.
  - **.pdf**: lấy chữ từng trang, tự nối lại những câu bị ngắt dòng và giữ tiêu đề riêng. Bản dịch lưu thành **.txt** có ghi số trang, vì không giữ được bố cục trang. PDF dạng ảnh scan không có lớp chữ nên chưa đọc được.
- Chọn **bộ dịch**: Hy-MT3 trên máy (miễn phí), Google Dịch (miễn phí, cần mạng) hoặc Claude Haiku (tốn phí; app hiện ước tính chi phí trước khi dịch). Mặc định theo bộ dịch app đang dùng. Hy-MT3 dịch kèm 2 câu trước để xưng hô và thuật ngữ nhất quán, và dùng thuật ngữ của hồ sơ game đang bật.
- Có nút **Chép bản dịch** và **Lưu…**.
- Đo thực tế: Hy-MT3 dịch một bản ghi chú cập nhật 4 đoạn (khoảng 800 ký tự) trong **5 giây**, đủ cả đoạn, giữ tên Spirit Ashes, Site of Grace và Mohgwyn Palace.

![Dịch văn bản dài](docs/images/dich_van_ban.png)

**Ô gõ dịch gọn một dòng**
- Mặc định ô gõ dịch giờ chỉ còn **một dòng**, gồm: ⠿ kéo · nút ngôn ngữ nhỏ **"Auto → EN"** · ô gõ chữ · 📄 · 👁 · 📌 · ✕. Khung cao khoảng 49 px, rộng mặc định 420 px; trước đây khung cao 150 px.
- Bấm nút ngôn ngữ để mở menu: chọn ngôn ngữ **Dịch từ** và **Dịch sang**, **Đảo chiều (F2)**, bật/tắt **Tự chép bản dịch**. Rê chuột lên nút để xem các phím tắt: Enter dịch, Shift+Enter xuống dòng, Esc đóng.
- Ô gõ tự cao thêm khi gõ câu dài (tối đa 4 dòng) và tự co lại khi xoá bớt chữ.
- Kéo mép trái hoặc phải để đổi bề rộng, app nhớ bề rộng cho lần mở sau. Ghim để khoá vị trí như trước.
- Ở chế độ đầy đủ, **"Tự chép"** đổi thành nút bật/tắt **"Copy"** có biểu tượng chép: bật thì sáng theo màu viền khung, tắt thì mờ. Rê chuột lên nút để xem trạng thái.
- Chuột phải lên khung (ngoài ô gõ) để mở menu nhanh: dịch văn bản dài / tệp, hiện nút 📄, bật/tắt chế độ gọn.
- Nút **mắt** chuyển về chế độ đầy đủ cũ (hai ô chọn ngôn ngữ và dòng gợi ý phím tắt). Bấm lần nữa để thu gọn lại.

![Ô gõ dịch gọn](docs/images/go_dich_gon.png)
![Menu ngôn ngữ](docs/images/go_dich_menu.png)
![Chế độ đầy đủ](docs/images/go_dich_day_du.png)

**Tự tạo hồ sơ game từ wiki (miễn phí): app tự tìm game trên máy, đọc wiki, giữ nguyên tên riêng**
- Thiết lập → Hồ sơ game → **Thêm ▾ → Từ game trên máy / theo tên game**. App tự liệt kê các game đã cài (Steam, Epic, Riot và các game cài qua Windows). Nếu game không có trên máy (ví dụ chỉ xem video trên YouTube), bạn gõ tên game vào ô tìm.
- App tìm wiki của game trên Fandom / wiki.gg, hoặc dùng địa chỉ wiki bạn dán vào. Từ đó app lấy tên nhân vật, boss, địa danh, phe phái, phép, vật phẩm… (Elden Ring: khoảng 4.900 tên). Câu đầu bài Wikipedia về game được lấy làm ngữ cảnh. File chạy của game cũng được điền sẵn để app tự nhận ra khi bạn mở game.
- Chỉ những tên **có trong câu đang dịch** mới được đưa vào lời nhắc dịch, nên app không chậm đi. App khớp được cả khi bộ nghe viết sai: "Erd Tree" được sửa thành **Erdtree**, "greater will" thành **Greater Will**. Từ thường không bị nhận nhầm là tên, ví dụ "I will go" không bị đổi.
- Danh sách tên lưu ở tệp riêng, không làm settings.json phình to. Tạo lại hồ sơ cho cùng một game sẽ cập nhật danh sách tên mà vẫn giữ những gì bạn đã tự gõ.
- Menu **bánh răng** trên thanh phụ đề có thêm mục **Hồ sơ game**: *Tự động* (theo game đang mở) hoặc chọn một game. Khi xem video game trên trình duyệt, app không tự nhận ra game nên cần chọn hồ sơ ở đây.
- Kết quả đo trên 13 câu lore Elden Ring lấy từ một video YouTube: tên riêng được giữ đúng ở **17/20** chỗ, trước đây là 12/20. Ví dụ: "Ý Chí Tối Cao" nay thành **Greater Will**, "vị thần bên ngoài" nay thành **Outer God**.
- **Thuật ngữ cơ chế game được dịch sẵn và dùng thống nhất.** App lấy các từ trong danh mục Stats, Status Effects, Mechanics, Gameplay… trên wiki, dịch một lần bằng Hy-MT3 trên máy (cả danh sách đánh số, kèm tên game làm ngữ cảnh), rồi điền vào Bảng thuật ngữ của hồ sơ để bạn sửa lại nếu muốn. Elden Ring có 48 thuật ngữ, ví dụ Vigor → Sức sống, Mind → Tâm trí, Endurance → Sức bền, Frostbite → Băng giá. Thuật ngữ chứa tên riêng (như "Stakes of Marika") được giữ nguyên. Từ quá thông dụng (Map, Fire…) không bị ép một nghĩa. Thuật ngữ chỉ được áp dụng khi khớp **nguyên từ**: "Mind" không khớp với "reminded".
- **Tên gọi khác của cùng một nhân vật.** App đọc thêm các trang chuyển hướng và ô "aka" trên wiki (Elden Ring: 758 tên gọi khác). Ví dụ app nhận ra "Renna" và "Lunar Princess Ranni" đều là Ranni, "General Radahn" là Starscourge Radahn, "Kindling Maiden" là Melina. Khi dịch, tên vẫn được giữ đúng như người nói đã gọi.
- **Mớm tên cho bộ nghe (Whisper).** Mỗi lần nghe, Whisper được báo trước những tên vừa nghe thấy gần đây và những tên quan trọng nhất của game. Tên quan trọng là các nhân vật được nhắc đến trong bài Wikipedia về game và có nhiều tên gọi khác. Lời mớm giới hạn 40 từ để không làm chậm Whisper. Đã kiểm tra: chỉ có nhạc nền thì Whisper vẫn không "nghe" ra các tên được mớm.
- **Giới tính và vai trò nhân vật** (292 nhân vật Elden Ring, lấy từ hộp thông tin và đoạn mở bài trên wiki) được đưa vào bản dịch **khi dịch bằng Claude**, để Claude xưng hô hợp vai. Model Hy-MT3 trên máy **không** dùng phần này. Lý do: khi đo, tiếng Anh đã có he/she nên model tự xưng hô đúng ("Hắn là kẻ hèn nhát"), còn ép "ngài/bà" lại làm sai sắc thái ("Ngài là kẻ hèn nhát").
- Tạo hồ sơ Elden Ring đầy đủ mất khoảng 70 giây.
- Không tốn tiền: app chỉ đọc wiki công khai, không dùng AI trả phí.

![Thêm hồ sơ game](docs/images/them_ho_so.png)
![Hồ sơ Elden Ring tạo từ wiki](docs/images/ho_so_elden.png)

**Thanh phụ đề gọn hơn: nút cài đặt, thu gọn bằng nút mắt, kéo mép để đổi cỡ, ghim để khoá cứng**
- Nút **bánh răng** ở đầu thanh gom các nút điều chỉnh vào một menu, thanh chỉ còn: bánh răng · dòng trạng thái · mắt · ghim · đóng.
  - Trong menu: Nguồn âm thanh, Chế độ nhanh (bật/tắt), Chế độ nghe (Nói chuyện / Game / Bài hát), Hiện phụ đề gốc, Sửa câu dịch, Lưu phụ đề ra tệp, Thiết lập hiển thị.
  - **Hiện phụ đề gốc**: bật / tắt dòng chữ gốc nhỏ phía trên bản dịch ngay trong menu (cũng là ô "Hiện phụ đề gốc" ở Thiết lập → Hiển thị, hai chỗ luôn khớp nhau). Tắt đi thì khung thấp bớt, mép dưới đứng yên.
  - Phụ đề gốc nay **giữ lại câu gốc vừa dịch** tới khi có câu sau (trước đây chỉ hiện lúc đang nghe rồi biến mất ngay). Câu bị cắt thành nhiều vế (chế độ nhanh) được ghép liền thành một câu trên dòng gốc.
  - **Thiết lập hiển thị…** mở thẳng hộp Thiết lập ở tab Hiển thị, cuộn sẵn tới phần phụ đề giọng nói (cỡ chữ, số dòng, độ đậm nền, chữ gốc, tự lưu). Nếu hộp Thiết lập đang mở thì đưa nó lên trước và nhảy tới đúng chỗ.
  - Mỗi mục ghi luôn trạng thái hiện tại (vd "Nguồn âm thanh: Google Chrome", "Chế độ nhanh: BẬT"), mở menu là biết đang chạy thế nào.
  - Khi thu gọn, bánh răng cũng có ở góc phải lúc rê chuột vào.

![Menu cài đặt bánh răng](docs/images/menu_cai_dat.png)

- Nút **ghim** (giữa nút mắt và nút đóng) khoá cứng khung: không kéo đi được, không đổi cỡ được, nhấp đúp cũng không về mặc định. Tránh kéo nhầm khi đang chơi game.
  - Khi ghim, đinh ghim chuyển màu vàng, tô đặc. Bấm lại để bỏ ghim.
  - Ở chế độ thu gọn, nút ghim nằm cùng nút mắt và nút đóng ở góc phải khi rê chuột vào.
  - App nhớ trạng thái ghim cho lần mở sau.
- Nút **mắt** (cạnh nút đóng) ẩn hết các nút chức năng, khung chỉ còn chữ dịch và thấp hơn khoảng 28 px.
  - Rê chuột vào khung: góc phải hiện bánh răng, nút mắt gạch (bấm để hiện lại các nút), ghim và nút đóng.
  - App nhớ trạng thái thu gọn cho lần mở sau.
- **Kéo mép trái / phải** để đổi bề rộng (tối thiểu 320 px, tối đa bằng màn hình).
- **Kéo mép trên** để thêm / bớt dòng chữ (1–6 dòng, cùng tuỳ chọn "số dòng" trong Thiết lập). Mép dưới đứng yên nên chữ không nhảy khỏi chỗ đã đặt.
- Nhấp đúp vào khung: về chỗ và bề rộng mặc định.
- **Viền phát sáng** màu vàng khi đang kéo hoặc đổi cỡ khung, để thấy rõ khung nằm đâu trên nền game. Thả chuột thì viền còn sáng thêm khoảng nửa giây rồi tắt dần. Khung đang ghim thì không sáng (vì không kéo được).

![Viền phát sáng khi kéo khung](docs/images/khung_phat_sang.png)

| Đầy đủ | Thu gọn + đã ghim (đang rê chuột) |
|---|---|
| ![Thanh phụ đề đầy đủ](docs/images/khung_day_du.png) | ![Thanh phụ đề thu gọn](docs/images/khung_thu_gon.png) |

**Phụ đề giọng nói nhẹ CPU hơn khoảng 45%**
- Đo 1 tiếng dùng thật: bộ nghe Whisper ngốn trung bình khoảng 1 nhân CPU dù đã chạy trên card NVIDIA.
- Nguyên nhân: các luồng tính toán (OpenMP) cứ quay vòng chờ việc giữa hai lần nghe, nên có tiếng nói là khoảng 2 nhân CPU bận liên tục.
- Nay các luồng này ngủ khi rảnh. Kết quả đo xen kẽ 3 lần trên cùng bản thu:

  | | CPU (% của 1 nhân) | Độ trễ trung bình | Nghe sai |
  |---|---|---|---|
  | Trước | 132–151% | 0.37 s | 5–7% |
  | Sau | 74–76% | 0.36 s | 5–9% |

- Chỉ áp dụng khi Whisper chạy trên card. Máy dùng Whisper bằng CPU giữ nguyên như cũ, để không bị chậm đi.
- Chế độ Bài hát thêm chặn câu lời bị Whisper lặp vòng (một câu lặp tới 10 lần).

**Bộ icon mới cho thanh phụ đề**
- Các nút trên thanh phụ đề trước dùng emoji (🔊 ⚡ 💬 🎮 🎵 ✎ 💾 ✕). Nay chúng được thay bằng một bộ icon nét mảnh, cùng kiểu với nhau. Có 8 icon: loa, tia sét, khung chat, tay cầm game, nốt nhạc, bút, lưu, đóng.
- Lý do đổi: mỗi máy Windows vẽ emoji một kiểu, emoji bị nhoè khi nhỏ và không đổi màu được.
- Icon mới:
  - vẽ sắc nét ở mọi độ phóng màn hình (100%, 125%, 150%…);
  - đổi màu theo trạng thái, ví dụ tia sét chuyển sang màu tối khi nút Nhanh đang bật;
  - sáng lên khi di chuột qua.
- Menu chế độ nghe cũng có icon tương ứng (ảnh ở mục "Chế độ nghe" bên dưới).

**Chế độ nghe: 💬 Nói chuyện · 🎮 Game · 🎵 Bài hát**

![Ô chế độ nghe trên thanh phụ đề](docs/images/che_do_nghe.png)

Thanh phụ đề có thêm một ô chọn chế độ nghe. App nhớ chế độ đã chọn cho lần sau.

| Chế độ | Dùng khi | App làm gì |
|---|---|---|
| 💬 Nói chuyện | Video, livestream, gọi video, hội thoại | Lọc giọng người. Chỉ dùng thuật ngữ của hồ sơ và các câu bạn đã sửa, không dùng bộ thuật ngữ game. Như vậy "tank", "drop", "carry"… trong câu nói thường không bị dịch thành từ game. |
| 🎮 Game (mặc định) | Chơi hoặc xem game | Giữ như trước: lọc giọng người, lọc nhạc nền, dùng bộ thuật ngữ game. |
| 🎵 Bài hát | MV, nhạc, karaoke | Nghe được giọng hát. Trước đây bộ lọc giọng người (Silero) coi giọng hát là nhạc và chặn gần hết lời: một bài tiếng Nhật dài 75 giây chỉ ra 1 câu đúng. |

Chi tiết chế độ 🎵 Bài hát:
- Giữ lời nằm trong "♪ … ♪".
- Vẫn bỏ câu ma ("(音楽)", "Music", "作詞・作曲", "ご視聴ありがとうございました", "me me") và câu Whisper lặp vòng.
- Mẩu chỉ có 1–2 chữ (đuôi một từ bị cắt) không bị đem dịch riêng. Trước đó "く" bị dịch thành "k".
- Đo trên cùng bài hát:
  - Bài hát: 13–18 câu, tất cả là lời tiếng Nhật.
  - Bản cũ: 4 câu, chỉ 1 câu đúng.
  - Nhạc không lời: 0 chữ ma.

Nếu trước đây bạn đã bật nút 🎵, app tự chuyển sang chế độ Bài hát.
- **Tự khoá ngôn ngữ nghe.** Khi để "tự nhận", Whisper hay nhảy tiếng giữa bài, ví dụ nghe ra "I like it" hay "嗨" trong một bài tiếng Nhật.
  - Nay khi 2 đoạn liên tiếp cùng một tiếng, app khoá luôn tiếng đó. Cứ 6 lần nghe, app để Whisper tự nhận lại 1 lần, nên vẫn theo kịp khi người nói đổi tiếng.
  - Ở chế độ thường, số câu sai tiếng cũng giảm, từ 3/4 xuống 0/4.
- **Sửa lỗi nghe riêng Chrome.** App tự nối lại bộ thu mỗi 4 giây, làm mất tiếng. Nguyên nhân: Chrome có lúc sinh thêm tiến trình phụ, và app tưởng Chrome vừa mở lại. Nay app chỉ nối lại khi Chrome thật sự tắt.
- **Lọc câu ma tiếng Trung.** Ví dụ watermark "优优独播剧场——YoYo Television Series Exclusive".
- **Lọc câu ma tiếng Việt.** Video tiếng Việt có nhạc nền hay bị Whisper bịa câu "Hãy subscribe cho kênh Ghiền Mì Gõ… video hấp dẫn", có lúc 6 lần trong 1 phút. Câu này và vài câu chào kênh quen thuộc khác nay bị bỏ.

**Sửa câu dịch sai — app học theo ngay, không cần huấn luyện lại**
- Thanh phụ đề có nút **✎ Sửa câu**: chọn một trong 12 câu vừa nghe, gõ bản dịch đúng, bấm Lưu.
- App nhớ bản sửa trên máy (không gửi đi đâu) và dùng ngay cho các câu sau:
  - gặp lại đúng câu đó → dùng luôn bản của bạn;
  - câu đã sửa giống câu đang dịch nhất (và câu sửa gần nhất) được đưa cho Hy-MT3 làm mẫu → model bắt chước **cách xưng hô**, giọng văn, cách dịch thuật ngữ của bạn;
  - tên bạn để nguyên tiếng gốc trong bản sửa (vd. "Withering Presence") → các câu sau cũng giữ nguyên.
- Đo trên phụ đề thật: chỉ sau 2 câu sửa "tao" → "mình/các bạn", số câu còn xưng "tao/mày/tui" giảm **3/14 → 0/14**.
- Nút **👎 Chỉ báo dịch kém** (không cần sửa): lưu lại trên máy, chuẩn bị cho tính năng góp câu để cải thiện model sau này.
- Sửa bản dịch chữ màn hình (nút ✎ trên khung dịch) cũng được học theo cách này.

![Sửa câu phụ đề](docs/images/sua_phu_de.png)

**Hy-MT3 dịch câu tiếng Anh tự nhiên hơn — gói học thêm cho game (~39 MB)**
- Hy-MT3 được huấn luyện thêm (LoRA) trên ~9.900 câu game do Claude Opus dịch mẫu: lời thoại NPC, vật phẩm, voice chat, stream, tiếng lóng Anh/Trung/Nhật/Hàn/Việt, phụ đề nối tiếp, khối nhiều dòng. Tên vật phẩm/kỹ năng/nhân vật giữ nguyên tiếng gốc.
- Claude chấm mù 407 câu chưa dùng để học: câu nguồn **tiếng Anh** đúng nghĩa hơn (3,74 → 3,89/5) và tự nhiên hơn hẳn (3,08 → 3,64/5), ít câu sai nghĩa hơn; chiều **Việt → Trung/Nhật** (gõ chat cho bạn nước ngoài) cũng tốt hơn. Ví dụ "I gave her hay, she just side-eyed me." → "Tao cho nó ăn cỏ khô rồi, nó chỉ liếc xéo tao thôi."
- Với câu nguồn Trung/Nhật/Hàn và khối nhiều dòng, bản học thêm lại sai nghĩa nhiều hơn → app **tự tắt gói** cho những câu này và dịch như Hy-MT3 gốc. Gói chỉ là một tệp nhỏ đi kèm model gốc, bật/tắt theo từng câu: không tải thêm model, RAM như cũ, chậm thêm ~0,03 giây/câu khi bật.
- Kiểm tra các chiều không học (Anh → Pháp/Nga/Đức…): không bị "quên", còn nhỉnh hơn bản gốc.

**Sửa sau khi dùng thật (15 phút phụ đề video build Path of Exile 2)**
- Phụ đề giọng nói: khi dịch lại cả câu mà bản dịch hỏng (ví dụ câu dài 14 mẩu chỉ ra "DPS là DPS"), app giữ các mẩu đã dịch thay vì thay bằng bản hỏng.
- Bộ thuật ngữ game thêm từ ARPG mà model hay dịch nghĩa đen: chaos → Chaos (không còn "hỗn mang"), rune (không còn "linh thú"), dagger → dao găm (không còn "kiếm"), armour → giáp (không còn "khiên"), ailment, evasion, stack → cộng dồn, reroll, weapon set → bộ vũ khí, attack skills, critical damage, best in slot, energy shield.
- Bỏ gợi ý "drop → đồ rơi": làm câu "drop it onto your daggers" bị dịch thành "đồ rơi".

**Dịch giọng nói nhanh hơn trên máy không có card NVIDIA (bộ nghe chạy bằng CPU)**
- Whisper trên CPU chỉ xử lý khung 10 giây thay vì 30 giây (mỗi đoạn được giới hạn ≤ 7 giây cho vừa khung): mỗi lần nghe nhanh gấp ~3 lần (đoạn 8 giây: 3,0 → 1,0 giây), chữ nghe được vẫn như cũ.
- Whisper chạy ở mức ưu tiên thấp và chỉ dùng khoảng nửa số luồng CPU, nhường phần còn lại cho game.
- Đo trên đoạn nói tiếng Anh 40 giây (Core i5-13400F, không dùng card): phụ đề chậm hơn lời nói trung bình **3,9 → 1,6 giây** ở chế độ ⚡ Nhanh, **4,7 → 3,0 giây** ở chế độ thường; Whisper chiếm **51% → 38%** CPU cả máy lúc đang có tiếng nói. Trên CPU nên bật ⚡ Nhanh.
- Máy có card NVIDIA không thay đổi.

**Máy không có card rời / driver cũ**
- Model dịch Hy-MT3 tự nhận card: có card rời (NVIDIA, AMD Radeon RX, Intel Arc) thì chạy trên card; không có card hoặc card lỗi khi mở (driver Vulkan hỏng…) thì **tự chạy lại bằng CPU** thay vì báo lỗi.
- Trên CPU Hy-MT3 mất 1–3 giây/câu — đủ cho dịch chữ nhưng chậm cho phụ đề, nên máy không có card rời thì **phụ đề giọng nói dịch bằng Google**; dòng trạng thái ghi rõ lý do.
- Card NVIDIA mà CUDA không chạy (thường do driver cũ): trước đây bộ nghe lặng lẽ chạy bằng CPU với model turbo, ~20 giây cho 6 giây âm thanh. Nay app phát hiện, **tự chuyển sang Whisper small trên CPU** (~1 giây) và nhắc cập nhật driver; chưa có gói CPU thì hỏi tải (274 MB).

**Thiết lập phụ đề** (Thiết lập → Hiển thị → *Phụ đề dịch giọng nói*)
- Cỡ chữ, số dòng giữ lại (1–6), độ đậm nền (0–100%), bật/tắt dòng chữ gốc. Áp dụng ngay khi bấm Lưu, kể cả khi thanh phụ đề đang mở.

**Lưu phụ đề**
- Nút 💾 trên thanh phụ đề: lưu phụ đề phiên đang dịch ra `.srt` (mở được bằng trình phát video, mỗi câu có bản dịch + chữ gốc in nghiêng) hoặc `.txt` (có mốc thời gian).
- Tuỳ chọn **tự lưu** mỗi phiên vào thư mục *Tài liệu\DichManHinh\phu_de* (ghi lại sau mỗi câu, app tắt đột ngột cũng không mất); nút *Mở thư mục phụ đề* trong Thiết lập.

**Sửa lỗi ngốn RAM của model dịch (Hy-MT3)**
- Bộ chạy llama-server có bộ đệm lời nhắc trong RAM, mặc định tới 8 GB, và nó phình theo từng câu: dịch 84 câu thì RAM lên 1,6 GB và còn tăng nữa. Nay đã tắt bộ đệm này.
- RAM đứng yên khoảng **490 MB** dù dịch bao lâu, và dịch còn nhanh hơn (**0,34 → 0,21 giây/câu**).
- Khi bật phụ đề dịch, tổng cộng còn khoảng 1 GB (model dịch ~0,5 GB + bộ nghe Whisper ~0,5 GB) và không tăng dần theo thời gian.

**Dịch chính xác hơn với model nhỏ (Hy-MT3)**: đo trên bộ 82 câu thử (16 đoạn hội thoại game Anh/Trung/Nhật), Claude chấm mù thang 100, chấm nhiều lần.
- **Dịch có ngữ cảnh**: mỗi câu được dịch kèm tối đa 3 câu vừa dịch trước đó, nên xưng hô, đại từ và thuật ngữ nhất quán hơn.
  - Phụ đề giọng nói: dùng các câu trong 30 giây trước.
  - Chữ quét trên màn hình: dùng các lần quét trong 60 giây trước, **cùng game, cùng ngôn ngữ đích và cùng chỗ trên màn hình** (khung thoại cố định), nên menu ở chỗ khác không bị kéo theo văn phong thoại.
  - Không dùng ngữ cảnh cho: ô vật phẩm, chữ gõ trong ô nhập, clipboard, và chữ quá ngắn như nút hay mục menu (dưới 3 từ).
  - Phụ đề xoá ngữ cảnh khi bật lại, đổi nguồn âm thanh, đổi game hoặc đổi ngôn ngữ đích.
- **Bộ thuật ngữ game có sẵn** (tank, aggro, cooldown, wipe, crit, 副本, 大招…) cho cả dịch chữ và giọng nói, nên bớt dịch nghĩa đen kiểu "tank → xe tăng", "wipe → xoá". Thuật ngữ của hồ sơ game vẫn được ưu tiên.
- Điểm: giọng nói **61,6 → 72,1**, chữ trên màn hình **61,8 → 69,3**; tiếng Trung tăng nhiều nhất (45 → 74). Chậm thêm khoảng 5% mỗi câu.
- **Bắt bản dịch hỏng**: rỗng, lặp vòng, lộ lời nhắc, còn nguyên chữ gốc, độ dài bất thường. Gặp lỗi thì tự dịch lại bằng Google. Trên 164 câu thật không báo nhầm câu nào.
- **Chế độ ⚡ Nhanh dịch lại cả câu**: câu bị cắt thành nhiều mẩu thì khi hết câu, app dịch lại cả câu một lượt và thay trên thanh phụ đề lẫn tệp phụ đề. Ví dụ "mang về em trai của tôi / những hiệp sĩ" thành "mang về các hiệp sĩ của anh trai ta".
- Phụ đề giọng nói gọn hơn: bỏ dấu ngoặc kép Whisper tự thêm, không còn dấu cách lạc kiểu "haven 't", đầu câu luôn viết hoa.
- **Bộ nghe chính xác hơn trên card NVIDIA**: Whisper dò 5 khả năng (beam search). Tỉ lệ sai từ 3,9% → 3,2%, không chậm hơn. Máy dùng CPU giữ như cũ.
- Đã thử và không dùng:
  - mớm câu vừa nghe cho Whisper (làm sai nhiều hơn: chế độ nhanh 3,7% → 17%)
  - gợi ý xưng hô (không tăng điểm)

**Phụ đề không còn "nghe" nhạc nền**
- Lỗi cũ: lúc chỉ có nhạc hoặc tiếng động, Whisper bịa ra chữ, ví dụ:
  - tên loại nhạc: "*music*", "ТРЕВОЖНАЯ МУЗЫКА" (tiếng Nga, nghĩa là "nhạc căng thẳng");
  - tên tiếng động: "*Gunshot*";
  - câu quen thuộc: "We'll be right back.", "I'll see you next time.";
  - câu lặp: "Oh. Oh. Oh…".
- Nay bật **bộ nhận giọng người Silero** trong Whisper: đoạn không có giọng người bị bỏ trước khi Whisper nghe.
  - Tệp 0,9 MB, tải kèm gói Whisper.
  - Máy đã cài Whisper từ bản cũ thì app tự tải thêm khi bật phụ đề; không có mạng thì vẫn chạy như cũ.
- Thêm bộ lọc chữ cho các dòng trên, phòng khi bộ nhận giọng người để lọt.
- Đo bằng nhạc game tự tạo (`danh_gia/nhac_nen.py`):
  - chỉ có nhạc: **62 → 0 từ ma**;
  - lời nói lẫn nhạc nhỏ hơn lời 12 dB: nghe sai 7,4% → 5,7%;
  - nhạc nhỏ hơn lời 6 dB: nghe sai 9,4% → 7,0%.
- Sửa lỗi chế độ nhanh **lặp chữ ở chỗ nối mẩu câu** (ví dụ "bring back my Snack my brother's").
  - Nguyên nhân: app nhớ số từ đã dịch chứ không nhớ chính các từ đó. Whisper nghe lại cùng đoạn mà ra số từ khác thì phần còn lại bị cắt lệch.
  - Nay app dò đúng chỗ khớp với các từ đã dịch.
  - Chế độ nhanh, tiếng Anh: nghe sai **4,7% → 1,8%**, trễ 0,27 giây.

**Khi Google Dịch tạm chặn** (lỗi 429 do gọi quá nhiều; Google có thể chặn hàng giờ)
- App **ngừng gọi Google** một thời gian thay vì gọi tiếp (gọi tiếp chỉ làm bị chặn lâu hơn): nghỉ 5 phút, chặn tiếp thì 10 → 20 → 30 phút; gọi được lại thì về 5 phút.
- Báo lỗi dễ hiểu ("Google Dịch đang tạm chặn… thử lại sau khoảng N phút") thay cho "HTTP Error 429".
- Máy đã tải Hy-MT3: tự dịch bằng Hy-MT3 trong lúc chờ.
  - Dịch chữ và ô vật phẩm: khung dịch ghi "(Google đang tạm chặn)".
  - Phụ đề trên máy không có card rời: Hy-MT3 chạy CPU (1–3 giây/câu) và báo một lần.
- Máy chưa có Hy-MT3: phụ đề hiện chữ gốc kèm một thông báo, không im lặng như trước.
- Sửa lỗi: Hy-MT3 dịch không ổn mà Google cũng lỗi thì phụ đề **mất luôn bản dịch**. Nay giữ bản của Hy-MT3.

**Khác**
- Thêm bộ kiểm tra nhanh `kiem_tra_nhanh.py` (12 mục, khoảng 2 phút) chạy trước mỗi lần phát hành.
- README trên GitHub: bỏ mục chạy từ mã nguồn (mã không nằm trong kho), thay bằng hướng dẫn báo lỗi kèm nhật ký.

### 1.4.2 — 17/12/2026

**Mới: Dịch giọng nói thành phụ đề (`Ctrl+Alt+V`)**
- Nghe âm thanh đang phát trên máy bằng Whisper (whisper.cpp) chạy cục bộ: bản card NVIDIA (Whisper turbo) hoặc bản CPU (Whisper small).
- Dịch bằng Hy-MT3 trên máy (~0,1 giây/câu); không có thì dùng Google. Không bao giờ dùng Claude cho giọng nói (để khỏi tốn phí liên tục).
- Nghe cuốn chiếu: chốt câu theo dấu câu và ranh giới đoạn, chốt theo vế (dấu phẩy, cụm đã nghe chắc) để hiện sớm; tiếng Trung/Nhật/Hàn chốt theo đoạn.
- Ngưỡng tiếng tự dò + tự khuếch đại: nghe được cả tai nghe ảo có tiếng rất nhỏ (vd. HyperX Virtual Surround).
- **Chọn nguồn âm thanh**: tất cả âm thanh máy, hoặc chỉ một app (thu âm theo tiến trình của Windows 11 qua bộ thu `audiotap.exe`). Bám theo tiến trình gốc của app nên vẫn nghe đúng khi app tạm im lặng; không bao giờ tự chuyển sang nghe tất cả.
- **⚡ Chế độ nhanh**: dịch theo cụm từ đã nghe chắc 2 lần (LocalAgreement), không cắt sau từ đệm; dịch **nối tiếp** với phần câu đã hiện để câu liền mạch. Đo trên đoạn tiếng Anh: chữ dịch chậm hơn lời nói ~0,8 giây (bản thường ~2 giây).
- Thanh phụ đề: mỗi câu một hàng, căn giữa, trượt lên mờ dần, chữ mới hiện dần; dòng chữ gốc nhỏ; kéo đi được (nhớ vị trí, nhấp đúp để đặt lại); nút 🔊 chọn nguồn, nút ⚡ Nhanh; dòng trạng thái ghi model nghe và model dịch; vòng xoay + thanh tiến trình khi nạp model lên card.
- **Tải bộ nghe Whisper ngay trong app**: Thiết lập → Model miễn phí → *Dịch giọng nói*; hoặc bấm `Ctrl+Alt+V` khi chưa có, app hỏi tải gói hợp với máy. Nguồn chính thức (GitHub ggml-org/whisper.cpp bản b5907, Hugging Face ggerganov/whisper.cpp), kiểm tra SHA-256, tải tiếp khi bị ngắt, chỉ giữ tệp cần thiết.
- **Lần đầu mở app**: hộp đề nghị tải sẵn Hy-MT3 và bộ nghe Whisper (tải nền, không bắt buộc).

**Ô gõ chữ (`Ctrl+Alt+T`)**
- Kéo đi được, co giãn được; thêm tiếng Trung giản thể và phồn thể.
- Đóng ô gõ thì khung dịch đóng theo; di chuyển ô thì khung dịch đi theo; nút ghim.

**Khung dịch**
- Đầu khung có nút ngôn ngữ ("Auto → Việt ▾") để đổi ngôn ngữ gốc/đích, nút đổi bộ dịch/model ngay tại chỗ, nút ghim.
- Tự nhận ngôn ngữ chữ gốc khi quét (hiện "Auto"), có dòng tiếng Việt trong danh sách ngôn ngữ gốc.

**Sửa lỗi & tinh chỉnh**
- Lần đầu mở app không còn hiện tượng chuột bị "lắc"/con trỏ bận; bảng chào lần đầu gọn hơn.
- Nút **Thoát** dời xuống cuối menu khay, có hỏi xác nhận để khỏi bấm nhầm.
- Lưu Thiết lập không còn làm mất trạng thái ghim của khung dịch; sửa dấu `*` của ngôn ngữ tự nhận.

### 1.4.1

- Sửa lỗi tự cập nhật: bộ cài chờ app tắt hẳn rồi mới cài, cài xong tự mở lại app.
- Ghi việc kiểm tra/cài bản mới vào nhật ký `app.log`.

### 1.4.0 trở về trước

- Dịch vùng màn hình, dịch ô vật phẩm, dịch trực tiếp, dịch clipboard, ô gõ chữ.
- Bộ dịch Claude / Google / model miễn phí trên máy (Hy-MT3, NLLB, model AI qua Ollama).
- Hồ sơ game, thuật ngữ song ngữ, bộ nhớ dịch, chế độ ưu tiên game, tự cập nhật qua GitHub Releases.

---

## Báo lỗi, góp ý

Mở [Issue trên GitHub](https://github.com/patto220048/ScreenTransSpeed/issues), mô tả lỗi và đính kèm tệp nhật ký `app.log` (và `whisper.log` nếu lỗi ở dịch giọng nói) trong thư mục **Tài liệu\DichManHinh**. Nhật ký không chứa khóa API.
