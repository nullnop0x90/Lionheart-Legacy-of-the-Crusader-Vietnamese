# Việt hóa Lionheart: Legacy of the Crusader

![Game](https://img.shields.io/badge/Game-Lionheart%3A%20Legacy%20of%20the%20Crusader-8B0000)
![Ngôn ngữ](https://img.shields.io/badge/Ng%C3%B4n%20ng%E1%BB%AF-Ti%E1%BA%BFng%20Vi%E1%BB%87t-DA251D)
![Dịch bằng](https://img.shields.io/badge/D%E1%BB%8Bch%20b%E1%BA%B1ng-Claude%20Code-D97757)
![Câu văn bản](https://img.shields.io/badge/Văn%20bản-14%2C296%20d%C3%B2ng-informational)
![Nền tảng](https://img.shields.io/badge/N%E1%BB%81n%20t%E1%BA%A3ng-Steam-1b2838)

![Screenshot](screenshot.png)

Bản dịch tiếng Việt hoàn chỉnh cho **Lionheart: Legacy of the Crusader** — tựa RPG hành động lấy bối cảnh giả tưởng thời Phục Hưng ở Tây Ban Nha (~1490s), với Tòa án Dị giáo, Hiệp sĩ Dòng Đền và phép thuật.

> **Toàn bộ 14.296 dòng thoại và văn bản trong game đã được dịch sang tiếng Việt.**

---

## ✨ Về bản dịch

Bản dịch được thực hiện bằng **Claude Code** (AI của Anthropic) và trải qua **nhiều vòng review** để đảm bảo chất lượng, tập trung vào:

- **Văn phong** — giọng văn trang trọng, cổ kính phù hợp với bối cảnh Phục Hưng & Tòa án Dị giáo cho phần dẫn truyện và hội thoại NPC; ngôn ngữ hiện đại, gọn cho giao diện/menu.
- **Ngữ điệu & sắc thái** — bám sát ý nghĩa bản gốc tiếng Anh, giữ chất châm biếm, bi tráng, hài hước đúng như nguyên tác.
- **Xưng hô theo từng nhân vật** — đại từ (ta/ngươi/ngài/con/ông...) được chọn và giữ **nhất quán** theo vai vế, thân phận và mối quan hệ của từng nhân vật trong mỗi cuộc thoại.
- **Nhất quán thuật ngữ** — hệ thống chỉ số, kỹ năng, phe phái, địa danh được dịch đồng bộ toàn game; giữ nguyên tiếng Anh các danh từ riêng (tên người, tên phe), Việt hóa tên quốc gia quen thuộc (Tây Ban Nha, Anh, Pháp).
- **Giữ nguyên mã kỹ thuật** — mọi placeholder của engine (`%i`, `%s`, `[Damage]`, `<Player Name>`...) được bảo toàn tuyệt đối để game hiển thị & chạy đúng.

> ⚠️ Đây là bản dịch bằng AI có review kỹ, chất lượng khá tốt và ổn định, nhưng không thể tránh khỏi một vài chỗ chưa hoàn hảo. Nếu bạn phát hiện lỗi, rất hoan nghênh góp ý qua mục [Issues](../../issues).

---

## 📥 Hướng dẫn cài đặt (bản Steam)

Cơ chế: game khi đặt ngôn ngữ **tiếng Pháp** sẽ nạp nội dung từ file `local.txt`. Bản dịch này được dựng dựa trên cấu trúc file tiếng Pháp, nên ta chỉ cần **thay file tiếng Pháp bằng file tiếng Việt** là game sẽ hiển thị tiếng Việt.

### Bước 1 — Chuyển ngôn ngữ game sang tiếng Pháp
Trong Steam: chuột phải vào **Lionheart** → **Properties (Thuộc tính)** → tab **Language (Ngôn ngữ)** → chọn **French (Tiếng Pháp)**.

### Bước 2 — Mở thư mục cài game
Chuột phải vào **Lionheart** → **Manage (Quản lý)** → **Browse local files (Duyệt tệp cục bộ)**.
Đây là thư mục chứa file **`Lionheart.exe`**.

### Bước 3 — Chép file dịch vào
Copy file **`localVI.txt`** (tải ở mục [Releases](../../releases) hoặc trong repo này) vào **cùng thư mục** với `Lionheart.exe`.

### Bước 4 — Thay thế file gốc
Trong thư mục đó:
1. **Sao lưu** file `local.txt` gốc (khuyên đổi tên thành `local.txt.bak` để có thể khôi phục — hoặc xóa nếu bạn chắc chắn).
2. Đổi tên **`localVI.txt`** → **`local.txt`**.

### Bước 5 — Chơi 🎮
Khởi động game và tận hưởng bản tiếng Việt!

---

## ♻️ Khôi phục về bản gốc

Muốn quay lại tiếng Pháp/tiếng Anh gốc:
- Xóa `local.txt` (bản tiếng Việt) và đổi tên `local.txt.bak` trở lại thành `local.txt`;
- **Hoặc** để Steam tự sửa: **Properties → Installed Files → Verify integrity of game files** (Kiểm tra tính toàn vẹn tệp game) để tải lại file gốc.

---

## ⚠️ Lưu ý

- **Luôn sao lưu** `local.txt` gốc trước khi thay — để có thể khôi phục bất cứ lúc nào.
- File `localVI.txt` dùng mã hóa **UTF-16LE (có BOM)** đúng chuẩn của game — vui lòng **không** mở rồi lưu lại bằng trình soạn thảo khác (dễ làm hỏng mã hóa/ký tự).
- **Font hiển thị:** nếu font mặc định của game không hiện đủ dấu tiếng Việt, một số ký tự có thể bị thiếu/sai — đây là giới hạn của font trong game, không phải lỗi bản dịch.
- Bản dịch dựa trên **bản tiếng Anh** làm gốc chuẩn (bản tiếng Pháp chỉ dùng để đối chiếu nghĩa).

---

## 📊 Thống kê

| Hạng mục | Giá trị |
|---|---|
| Tổng số dòng văn bản | **14.296** |
| Độ phủ dịch | 100% |
| Định dạng file | UTF-16LE (BOM), giữ nguyên cấu trúc gốc |
| Công cụ dịch | Claude Code (AI) |
| Quy trình | Dịch → review nhiều vòng (văn phong, ngữ điệu, xưng hô) → sửa → nghiệm thu |

---

## 🙏 Đóng góp

- **Game gốc:** *Lionheart: Legacy of the Crusader* — Reflexive Entertainment / Black Isle Studios.
- **Bản dịch tiếng Việt:** thực hiện bởi cộng đồng, với sự hỗ trợ chủ yếu là của **Claude Code** =)).

> Đây là bản dịch phi lợi nhuận do người hâm mộ thực hiện, nhằm phục vụ cộng đồng game thủ Việt. Mọi bản quyền game thuộc về chủ sở hữu hợp pháp. Vui lòng sở hữu bản game hợp pháp trước khi sử dụng bản dịch này.

---

<p align="center"><i>Chúc bạn có những giờ phút phiêu lưu thú vị ở Barcelona thời Dị giáo! ⚔️</i></p>
