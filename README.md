# Screen Trans Speed

App dịch màn hình cho Windows: quét một vùng chữ trên màn hình, rê chuột lên ô vật phẩm trong game, gõ chữ để dịch nhanh, hoặc **dịch giọng nói đang phát trên máy thành phụ đề** — gần như tức thì.

Dịch bằng **Claude** (chính xác nhất, tốn phí theo khóa API của bạn), **Google** (miễn phí), hoặc **model chạy ngay trên máy** (miễn phí, không cần mạng khi dịch).

> Phiên bản hiện tại: **1.4.2** · Windows 10/11 64-bit · [Tải bản mới nhất](https://github.com/patto220048/ScreenTransSpeed/releases/latest) · Hướng dẫn đầy đủ: [HUONG_DAN.md](HUONG_DAN.md)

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

Gõ từ/câu rồi Enter là dịch, không cần quét chuột. Chọn **Từ** / **sang** (Việt, Anh, Nhật, Hàn, Trung giản thể & phồn thể, Pháp, Đức, Tây Ban Nha, Nga, Thái), `F2` đảo chiều, **Tự chép** để dán ngay vào khung chat game bằng `Ctrl+V`. Ô kéo đi được, co giãn được, ghim được; khung dịch đi theo ô.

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

### 5. Model miễn phí chạy trên máy

**Thiết lập → Model miễn phí**: tải Hy-MT3 (dịch chữ), các model AI qua Ollama (đọc được ảnh), và **bộ nghe Whisper** cho dịch giọng nói. Tải chạy nền, tải tiếp được khi bị ngắt, mọi tệp được kiểm tra mã SHA-256.

![Thiết lập → Model miễn phí](docs/images/settings_models.png)

Lần đầu mở app, có hộp đề nghị tải sẵn (không bắt buộc, app tự đánh dấu theo cấu hình máy và chỗ trống trên ổ):

![Tải sẵn lần đầu](docs/images/first_run.png)

### 6. Khác

- **Hồ sơ game** (thuật ngữ song ngữ, từ giữ nguyên) — áp dụng cho cả dịch chữ và dịch giọng nói.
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

## Chạy từ mã nguồn (cho người phát triển)

Cần Python 3.13 và các gói trong mã (PySide6, numpy, anthropic, winrt, PyAudioWPatch). Chạy `pythonw main.py`. Bộ thu âm theo app `audiotap.exe` dựng từ `audiotap.cs` bằng trình biên dịch C# có sẵn của Windows:

```powershell
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /nologo /optimize /out:audiotap.exe audiotap.cs
```

Đóng gói: `dong_goi/DichManHinh.spec` (PyInstaller) → `dong_goi/setup.iss` (Inno Setup) → `dong_goi/phat_hanh.py` (đưa lên GitHub Releases).

> **Quy ước:** mỗi lần ra bản mới, ghi chi tiết đã làm gì, cập nhật gì vào mục **Lịch sử cập nhật** ở trên (mới nhất ở trên cùng).
