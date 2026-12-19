# Screen Trans Speed — hướng dẫn

Nhấn phím tắt → kéo chọn vùng chữ trên màn hình → bản dịch hiện dần ngay cạnh chữ gốc.
Dùng được cho mọi game, phim, ứng dụng. App chỉ nhìn hình ảnh màn hình, **không đọc bộ nhớ hay sửa file game**.

## Cài đặt và chạy app

**Cách 1 — bộ cài (đề xuất):** chạy **`ScreenTransSpeed_Setup.exe`** → Next → Install. Không cần quyền quản trị. Bộ cài tạo lối tắt ở menu Start (tùy chọn thêm ngoài Desktop và tự chạy cùng Windows). Gỡ app: Settings → Apps → Installed apps → *Screen Trans Speed* → Uninstall; thiết lập và khóa API trong `Documents\DichManHinh` được giữ lại.

**Cách 2 — bản giải nén:**

1. Giải nén `ScreenTransSpeed.zip` vào chỗ bất kỳ (ví dụ `D:\ScreenTransSpeed`). Không cần cài Python.
2. Nháy đúp **`ScreenTransSpeed.exe`**.

Cả hai cách: nếu Windows hiện "Windows protected your PC": bấm **More info → Run anyway** (app chưa có chữ ký số nên Windows cảnh báo; app bắt phím/chuột toàn cục để phím tắt chạy được trong game).
Lần đầu, app hỏi **khóa API Claude** — xem mục *Lần đầu dùng* bên dưới. Không muốn trả phí thì bấm bỏ qua và dùng *Model miễn phí*.

Chạy từ mã nguồn thì nháy đúp `DichManHinh.pyw`. Biểu tượng **Vi** xuất hiện ở khay hệ thống (góc phải thanh taskbar, có thể nằm trong mũi tên ^).

- Bấm vào biểu tượng: mở Thiết lập. Mở lại app khi app đang chạy cũng mở Thiết lập.
- Chuột phải: menu đầy đủ (quét vùng, hồ sơ game, bộ dịch, lịch sử, thoát).
- Quét vùng: dùng phím tắt bên dưới (Thiết lập có thể để mở, khung quét vẫn hoạt động).

Muốn app tự chạy khi bật máy: Thiết lập → Chung → *Tự chạy khi đăng nhập Windows*.

## Lần đầu dùng: khóa API Claude (tuỳ chọn)

Claude dịch tốt nhất và đọc được mọi loại chữ trong game, nhưng tốn phí theo lượt dùng (rất rẻ: khoảng 0,0001–0,0004 USD/lần, 1 USD dịch được vài nghìn lần).

1. Tạo tài khoản ở **console.anthropic.com**, nạp tiền (tối thiểu 5 USD), vào **API Keys → Create Key**.
2. Mở Thiết lập → **Dịch** → dán khóa → **Kiểm tra** → **Lưu**.
3. **Mỗi người dùng khóa của riêng mình — đừng chia sẻ khóa** (ai có khóa đều tiêu được tiền của bạn).
4. Giới hạn chi tiêu mặc định 5 USD; đổi ở Thiết lập → Dịch.

## Phím tắt mặc định

| Phím | Việc |
|---|---|
| `Ctrl+Alt` + chuột trái | Quét vùng và dịch (bấm xong thì kéo chuột trái để chọn; Esc hoặc chuột phải để hủy). Cú click này không truyền vào game |
| `Ctrl+Alt` + chuột phải | Không cần tính năng này thì tắt ở menu khay → bỏ chọn **Bật dịch ô vật phẩm** (hoặc Thiết lập → Phím tắt); khi tắt, cú click trả lại cho game. Rê chuột lên vật phẩm rồi bấm: tự tìm và dịch ô mô tả vật phẩm/kỹ năng gần con trỏ (cần Claude, hoặc model miễn phí đọc được ảnh như Gemma 4). Tên riêng của vật phẩm giữ tiếng Anh; bản dịch hiện ở phía màn hình đối diện để không che ô mô tả. App gửi ảnh thu nhỏ để tìm ô trước rồi chỉ gửi đúng ô đó (bản dịch bắt đầu hiện sau ~2 giây); món đồ đã dịch sẽ hiện ngay từ bộ nhớ |
| `Ctrl+Alt+X` | Dịch vùng quanh con trỏ: rê chuột lên chữ rồi nhấn, không cần kéo |
| `Ctrl+Alt+R` | Dịch lại vùng vừa quét |
| `Ctrl+Alt+L` | Bật/tắt **dịch trực tiếp** vùng vừa quét: chữ đổi là tự dịch lại (hợp hội thoại, phụ đề) |
| `Ctrl+Alt+C` | Dịch chữ đang có trong clipboard. Đoạn dài (trên 400 ký tự hoặc từ 6 dòng) thì mở cửa sổ **Dịch văn bản dài / tệp** |
| `Ctrl+Alt+T` | Mở **ô gõ chữ** giữa phía trên màn hình: gõ từ/câu rồi Enter là dịch, không cần quét chuột (Shift+Enter xuống dòng, Esc đóng). Mặc định ô chỉ **một dòng gọn**: bấm nút ngôn ngữ (vd. `Auto → EN`) để đổi ngôn ngữ, đảo chiều, bật/tắt Copy; nút 👁 hiện đủ; nút 📄 mở dịch tệp; chuột phải lên khung để bật/tắt nút 📄 và chế độ gọn. Dán đoạn dài rồi Enter thì mở cửa sổ dịch văn bản. Ở chế độ đầy đủ, trên ô chọn **Từ** (ngôn ngữ gốc, mặc định *Tự nhận*) và **sang** (ngôn ngữ đích): Việt, Anh, Nhật, Hàn, Trung, Pháp, Đức, Tây Ban Nha, Nga, Thái. Bấm **⇄** hoặc **F2** để đảo chiều. Khi để *Tự nhận → Tiếng Việt* mà gõ tiếng Việt, app tự dịch sang ngôn ngữ nước ngoài bạn chọn gần nhất (mặc định tiếng Anh). Bật nút **Copy** (tự chép bản dịch) thì kết quả được chép sẵn — vào khung chat game bấm Ctrl+V. App nhớ lựa chọn cho lần sau |
| `Ctrl+Alt+V` | Bật/tắt **dịch giọng nói** thành phụ đề (xem mục dưới) |
| `Ctrl+Alt+H` | Ẩn/hiện khung dịch |
| `Ctrl+Alt+S` | Chuyển nhanh Claude ↔ model miễn phí |

Đổi phím ở Thiết lập → Phím tắt.

## Dịch giọng nói (`Ctrl+Alt+V`)

Nghe âm thanh đang phát trên máy (video, livestream, game, cuộc gọi) và hiện phụ đề tiếng Việt ở cuối màn hình. Chạy trên máy, miễn phí.

- **Lần đầu:** cần bộ nghe Whisper. Nhấn `Ctrl+Alt+V`, app hỏi tải gói hợp với máy (card NVIDIA: 1,3 GB; CPU: 274 MB), hoặc tải ở Thiết lập → Model miễn phí → *Dịch giọng nói*. Tải chạy nền, xong app báo.
- **Dịch** bằng Hy-MT3 trên máy nếu đã tải (nhanh nhất), không thì Google.
- **🔊 Nguồn âm thanh** (nút bên trái thanh phụ đề): *Tất cả âm thanh trên máy*, hoặc chỉ một app (vd. chỉ Chrome, bỏ qua Discord). App chưa mở thì thanh ghi "chờ mở…" và tự nghe khi app mở.
- **⚡ Nhanh:** hiện bản dịch theo cụm từ, không chờ hết câu (chậm hơn lời nói ~0,8 giây thay vì ~2 giây); câu có thể kém trọn ý hơn một chút.
- Kéo thanh phụ đề để đổi chỗ; nhấp đúp để đặt lại; nút ✕ hoặc `Ctrl+Alt+V` để tắt.
- **💾** lưu phụ đề phiên này ra `.srt` hoặc `.txt`. Muốn tự lưu mỗi lần: Thiết lập → Hiển thị → *Phụ đề dịch giọng nói*.
- Cỡ chữ, số dòng, độ đậm nền, dòng chữ gốc: Thiết lập → Hiển thị → *Phụ đề dịch giọng nói*.
- Máy không có card NVIDIA: bộ nghe chạy bằng CPU (nên bật ⚡ Nhanh); máy không có card rời thì phụ đề dịch bằng Google.

## Khung dịch

- Chữ dịch hiện dần ngay khi Claude trả về, không phải chờ hết câu.
- Kéo bằng chuột trái để dời chỗ; chuột phải hoặc ✕ để đóng; ⧉ để chép.
- Kéo góc dưới phải (hoặc mép phải / mép dưới) để chỉnh chiều rộng, chiều cao; app nhớ kích thước cho lần sau. Chữ dài hơn khung thì lăn chuột để cuộn. Nháy đúp vào góc để trở về kích thước tự động.
- Không lấy focus khỏi game, và không lọt vào ảnh chụp, nên chế độ trực tiếp không tự dịch chính nó.
- Vị trí (dưới / đè lên / bên phải vùng, cạnh con trỏ, cố định), phông, cỡ chữ, màu, độ trong, tự ẩn, xuyên chuột, hiện cả chữ gốc: Thiết lập → Hiển thị.

**Game phải để chế độ “Windowed Fullscreen / Borderless”**, nếu không game sẽ che khung dịch.

## Bộ dịch (Thiết lập → Dịch)

| Bộ dịch | Khi nào dùng | Giá (Haiku 5.5) |
|---|---|---|
| Claude đọc ảnh + dịch *(mặc định)* | Mọi loại chữ, phông cách điệu, chữ trên nền rối | ~0,0001 USD/lần |
| OCR Windows + Claude | Chữ rõ nét, muốn rẻ hơn chút | ~0,0001 USD/lần |
| OCR Windows + Google | Miễn phí, chất lượng thấp hơn | 0 |
| OCR Windows + model miễn phí trên máy | Không tốn phí, không cần mạng (xem mục *Model miễn phí*) | 0 |

- **Bộ nhớ bản dịch**: gặp lại chữ hoặc ảnh giống hệt thì hiện ngay, không tốn tiền.
- **Giới hạn chi tiêu**: mặc định 5 USD (đổi được). Chạm giới hạn thì app dừng gọi Claude và báo.
- Khóa API được mã hóa bằng tài khoản Windows của bạn (DPAPI). Nút *Kiểm tra* gọi thử một câu.

## Dịch văn bản dài và tệp

Mở bằng: menu khay **Dịch văn bản dài / tệp…**, nút 📄 trên ô gõ chữ, dán đoạn dài vào ô gõ chữ, hoặc `Ctrl+Alt+C` khi clipboard có đoạn dài.

- Bên trái bản gốc, bên phải bản dịch; hai bên cuộn cùng nhau, cùng số dòng. Dòng nào xong hiện ngay, có nút **Dừng**.
- **Mở tệp…** hoặc kéo thả tệp vào cửa sổ: `.txt` `.md`, phụ đề `.srt` `.vtt` (giữ số thứ tự và mốc thời gian), Word `.docx` (giữ tiêu đề, bảng, hình), `.pdf` (lấy chữ, lưu bản dịch thành `.txt`; PDF ảnh scan chưa đọc được).
- Dịch xong tự lưu cạnh tệp gốc, vd. `phim.srt` → `phim.vi.srt`; không ghi đè tệp đã có.
- Bộ dịch: Hy-MT3 trên máy (miễn phí), Google (miễn phí, cần mạng), Claude Haiku (tốn phí, có ước tính trước).

## Hồ sơ game

Mỗi game một hồ sơ: **ngữ cảnh** (giúp dịch đúng văn phong), **từ giữ nguyên** (tên riêng, vật phẩm), **bảng thuật ngữ** (ví dụ Life = Máu).
Điền tên file `.exe` của game thì app tự đổi hồ sơ khi bạn đang chơi game đó. Có sẵn hồ sơ *Path of Exile 2*.

**Thêm hồ sơ tự động** (Thiết lập → Hồ sơ game → **Thêm ▾** → *Từ game trên máy / theo tên game*): app tìm game đang có trên máy, đọc wiki của game (Fandom / wiki.gg) để lập danh sách tên riêng, biệt danh và thuật ngữ (khoảng 1 phút, miễn phí). Tên riêng được giữ nguyên khi dịch và giúp bộ nghe giọng nói nghe đúng tên nhân vật.

## Tiết kiệm tài nguyên (bật sẵn, tắt ở Thiết lập → Chung → *Ưu tiên game*)

- App chạy ở mức ưu tiên CPU **dưới mức thường**: máy bận thì game luôn được chạy trước.
- Rảnh 15 giây thì app bật chế độ tiết kiệm điện của Windows 11 và trả RAM cho Windows (còn khoảng 8 MB).
- Khi rảnh không tốn CPU (0%).
- Dịch trực tiếp chỉ chụp đúng vùng đã chọn, mất khoảng 7 ms mỗi lần.
- Chữ đứng yên lâu thì nhịp kiểm tra tự giãn từ 0,7 giây lên 1,4 giây rồi 2,8 giây. Chữ đổi là kiểm tra dày lại ngay.
- Chuyển sang cửa sổ khác (ra khỏi game) thì dịch trực tiếp tạm nghỉ, không chụp màn hình.
- Vùng chọn lớn được gửi dạng JPEG thay vì PNG cho nhẹ đường truyền.

## Bộ nhớ dịch và sửa bản dịch

- Dịch ô vật phẩm bằng model miễn phí (Hy-MT3) hoặc Google: mỗi dòng được nhớ theo **mẫu** (số thay bằng #), vd.
  “Adds # to # Fire Damage”. Gặp lại dòng giống vậy — kể cả khác con số — bản dịch hiện ngay và giống hệt lần trước.
- **Dịch sai?** Bấm **✎** trên khung dịch → sửa dòng sai → **Lưu**. Từ đó mọi món đồ có dòng đó dùng bản của bạn;
  máy không bao giờ ghi đè bản bạn sửa. (Vùng quét / ô gõ chữ: ✎ sửa cả đoạn.)
- Menu khay → **Bộ nhớ dịch…**: xem, tìm, sửa (giữ dấu # ở chỗ số), xoá; **Xuất ra tệp…** để gửi người khác,
  **Nhập tệp…** để gộp tệp của người khác (dòng bạn đã sửa được giữ).
- Tuỳ chọn trong cửa sổ đó: *dòng mới nhờ Claude Haiku dịch rồi lưu* (~0,0001 USD/dòng, mỗi dòng chỉ tốn một lần,
  cần khóa API). Tắt thì Hy-MT3 dịch, miễn phí.

## Tự cập nhật

Khi mở app và khoảng 6 tiếng một lần, app xem có bản mới trên GitHub (github.com/patto220048/ScreenTransSpeed) không.
Có bản mới -> thông báo ở khay + mục **⬆ Cập nhật lên bản …** đầu menu; chọn *Cập nhật ngay* thì app tải, kiểm tra
mã SHA-256, cài ngầm rồi tự mở lại (thiết lập, khóa API, bộ nhớ dịch giữ nguyên). Bản phát hành có thể kèm bộ nhớ dịch
chung — app tự gộp vào hồ sơ game cùng tên. Tắt ở Thiết lập → Chung; kiểm tra ngay: menu khay → **Kiểm tra cập nhật**.

## Dữ liệu

Thiết lập, lịch sử, bộ nhớ bản dịch, nhật ký lỗi (`app.log`) nằm ở `Documents\DichManHinh`.

## Chạy từ mã nguồn (cho người phát triển)

Cần Python 3.11+ và chạy:

```
python -m pip install -r requirements.txt
```

## Thuật ngữ song ngữ
Mặc định, thuật ngữ game quan trọng giữ tiếng Anh kèm nghĩa tiếng Việt trong ngoặc ở lần xuất hiện đầu, ví dụ `Spirit (Linh lực): 30`, `+25% Cold Resistance (Kháng Băng)`. Câu thoại vẫn dịch trọn sang tiếng Việt; tên riêng giữ nguyên. Áp dụng cho mọi kiểu dịch bằng Claude (không áp dụng cho bộ dịch Google). Tắt/bật ở Thiết lập → Dịch. Nghĩa trong ngoặc lấy theo Bảng thuật ngữ của hồ sơ game nếu có.

## Model miễn phí (chạy trên máy)

Thiết lập → thẻ **Model miễn phí**: bấm **Tải** (có thanh tiến độ, bấm lại để Hủy), **Gỡ** để xoá khỏi máy, **Dùng** để chọn làm bộ dịch (bộ dịch chuyển sang “OCR Windows + model miễn phí trên máy”).

**Hy-MT3 chạy ngay trong app, không cần cài gì thêm**: bấm **Tải** (1,3 GB, từ Hugging Face) rồi **Dùng**. App có sẵn bộ chạy llama.cpp, chạy được trên card NVIDIA / AMD / Intel; máy không có card rời thì chạy bằng CPU (chậm hơn). Lần đầu dùng trên máy mới mất ~9 giây để chuẩn bị, các lần sau ~3 giây.

Các **Model AI** (Gemma, Qwen — đọc được ảnh, dịch được ô vật phẩm) thì cần cài **Ollama** trước (miễn phí, nút “Tải Ollama” trong thẻ) và nên có card đồ hoạ từ 4 GB bộ nhớ.

| Model | Dung lượng | Hợp với | Ô vật phẩm |
|---|---|---|---|
| **Hy-MT3 1.8B** *(đề xuất khi vừa chơi game — không cần Ollama)* | 1,3 GB, card ~1,6 GB | Dịch nhanh (~0,1–0,6 giây), giữ đúng thuật ngữ trong bảng thuật ngữ | Có — qua OCR Windows |
| Gemma 4 E4B / Qwen 3.5 | 3–6,5 GB | Card 6–8 GB | Có |
| **Gemma 4 12B** | 8 GB, card ~8 GB | Gần bằng Claude, làm được kiểu “Spirit (Linh lực)” | Có |

- Model AI được giữ trong card đồ hoạ một lúc sau lần dịch cuối (mặc định 10 phút, chỉnh trong thẻ), rồi tự gỡ để trả bộ nhớ cho game. Chuyển sang Claude cũng gỡ ngay.
- Đổi chỗ lưu model (ví dụ sang ổ D/F): nút **Đổi thư mục…**.
- Chọn model không đọc được ảnh (Hy-MT3) thì phím dịch ô vật phẩm vẫn miễn phí: OCR Windows tìm ô mô tả quanh con trỏ, đọc chữ rồi Hy-MT3 dịch (~1,5 giây). Tên vật phẩm (1–2 dòng đầu) giữ tiếng Anh. OCR đôi khi đọc sai vài chữ nhỏ; cần chính xác nhất thì chuyển sang Claude (Ctrl+Alt+S).

- **Chuyển nhanh Claude ↔ Miễn phí:** bấm `Ctrl` + `Alt` + `S` (đổi được trong Thiết lập → Phím tắt); phía trên màn hình hiện thông báo nhỏ cho biết đang dùng gì. Hoặc chuột phải biểu tượng app ở khay → **Bộ dịch** → chọn thẳng Claude hay từng model miễn phí đã tải.
