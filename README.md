# Michelangelus VN

**Khi nét chữ Phục Hưng Vatican mang dấu tiếng Việt.**  
**Bringing Vietnamese diacritics to a Vatican Renaissance typeface.**

*Việt hóa và tinh chỉnh glyph bởi **trungtypo**.*

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-trungtypo-ff5e5b?style=flat&logo=kofi&logoColor=white)](https://ko-fi.com/trungtypo)
[![VietQR Donate](https://img.shields.io/badge/VietQR-Donate-005a3c?style=flat)](assets/vietqr.png)

[Tiếng Việt](#tiếng-việt) · [English](#english)

---

![Michelangelus VN — Chào nguyên xuân](assets/Michelangelus-VN-poster-color.png)

*Poster giới thiệu Michelangelus VN với bài thơ "Chào nguyên xuân" của Bùi Giáng.*

---

> [!TIP]
> **[Tải trọn bộ Michelangelus VN tại Google Drive](https://drive.google.com/drive/folders/1hE8nc5wfGN0kCS44mlHzgg6-QP9CjUdz?usp=sharing)** — gồm đủ 4 kiểu chữ `.ttf` và bản `.cpfont` cho máy đọc sách.

---

## Tiếng Việt

**Michelangelus** là bộ chữ serif được Microsoft Design và Studiogusto thực hiện theo đơn đặt hàng của Fabbrica di San Pietro nhân dịp Năm Thánh Vatican 2025. Lấy cảm hứng từ tinh thần Phục Hưng Ý, bộ chữ có dáng nét thanh mảnh, trang nhã và rất hợp để đọc những trang văn thơ dài.

Tiếc là bản gốc chưa hỗ trợ đầy đủ tiếng Việt. **Michelangelus VN** ra đời từ mong muốn đơn giản: giữ trọn vẻ cổ điển ấy, nhưng viết lên được trọn vẹn câu chữ tiếng Việt một cách tự nhiên nhất — từ màn hình máy tính cho đến những trang sách trên máy đọc e-ink.

### Chăm chút trong từng dấu chữ

- **Đủ 146 ký tự tiếng Việt Unicode:** Hỗ trợ trọn vẹn chữ hoa và chữ thường cho mọi tổ hợp dấu.
- **Dấu 2 tầng hài hòa:** Những ký tự khó như `ấ, ầ, ẩ, ẫ, ậ`, `ắ, ằ, ẳ, ẵ, ặ`, `ế, ề, ể, ễ, ệ`, `ố, ồ, ổ, ỗ, ộ` được cân lại tỉ lệ quang học, đặt vát nương theo dáng mũ và dấu trăng để không nặng mắt hay đụng trần ascender.
- **Râu móc `Ơ / Ư` đúng chất Phục Hưng:** Uốn cong mềm mại với đầu giọt lệ, hòa vào tổng thể serif cổ điển của bản gốc.
- **Sửa lỗi `Đ / đ`:** Bản gốc vô tình gán nhầm dấu caron (`Dcaron / dcaron`), nên đã được thay bằng nét gạch ngang thân chuẩn mực.
- **Tham chiếu từ nguồn mở:** Hệ thống dấu được phát triển dựa trên dáng dấu serif của **EB Garamond** (SIL Open Font License).

![Xem trước bảng chữ Michelangelus VN Regular](assets/preview-Regular.png)

*Bảng chữ cái tiếng Việt trên kiểu chữ Michelangelus VN Regular.*

---

![Michelangelus VN — Poster đen trắng](assets/Michelangelus-VN-poster-BW.png)

*Phiên bản đen trắng — bộ ảnh trong thư mục `assets/` còn có sẵn hình nền e-ink 16 cấp độ xám từ tác phẩm "Chào nguyên xuân".*

---

## English

**Michelangelus** is a serif typeface created by Studiogusto and Microsoft Design for Fabbrica di San Pietro to commemorate the Vatican Jubilee 2025. Rooted in Italian Renaissance letterforms, it carries a quiet, refined elegance that feels right at home in long-form reading and poetry.

Because the original release lacked proper Vietnamese support, **Michelangelus VN** was built with a simple goal: preserve that classic Renaissance character while letting Vietnamese read cleanly and naturally—whether on a desktop screen or an e-ink reader.

### Craft & Typographic Details

- **Full 146 Vietnamese Unicode glyphs:** Complete uppercase and lowercase diacritical coverage.
- **Balanced stacked diacritics:** Complex combinations (`ấ, ầ, ẩ, ẫ, ậ`, `ắ, ằ, ẳ, ẵ, ặ`, `ế, ề, ể, ễ, ệ`, `ố, ồ, ổ, ỗ, ộ`) are optically scaled and angled along the circumflex and breve curves to avoid visual crowding or ascender collisions.
- **Renaissance `Ơ / Ư` horns:** Soft curves finished with teardrop terminals that echo the original serif aesthetic.
- **Fixed `Đ / đ`:** Corrected the upstream issue where `Đ / đ` carried caron marks instead of proper crossbars.
- **Open-source diacritic reference:** Accent contours are adapted from **EB Garamond** (SIL Open Font License).

---

## Lưu ý Bản quyền / Copyright Notice

> [!WARNING]
> **Bản quyền font gốc thuộc Microsoft Corporation và Fabbrica di San Pietro (Tòa thánh Vatican), thiết kế bởi Studiogusto.**  
> Giấy phép gốc ([Michelangelus Fonts EULA](Michelangelus%20Fonts%20EULA.rtf)) nghiêm cấm phân phối lại file font nhị phân và không cho phép sử dụng thương mại.

Repository này **không lưu trữ trực tiếp** các file font nhị phân (`.ttf`, `.cpfont`) trong mã nguồn. Đây là dự án phi thương mại phục vụ mục đích nghiên cứu typography, học tập cá nhân và thưởng thức văn học tiếng Việt. Mã nguồn [`vietnamese_builder.py`](vietnamese_builder.py) và mã băm kiểm tra tính toàn vẹn ([`SHA256SUMS.txt`](SHA256SUMS.txt)) vẫn được giữ công khai cho những ai quan tâm.

*The original typeface belongs to Microsoft Corporation and Fabbrica di San Pietro, designed by Studiogusto. This repository does not host binary font files and is shared purely as a non-commercial typographic study and personal reading project.*

---

## Ủng hộ tác giả / Sponsor

Nếu bạn thích Michelangelus VN và muốn tiếp thêm động lực cho các dự án Việt hóa tiếp theo:

<a href="https://ko-fi.com/trungtypo" target="_blank"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Buy Me a Coffee at ko-fi.com" height="34"></a>
<a href="assets/vietqr.png"><img src="https://img.shields.io/badge/VietQR-Donate-005a3c?style=for-the-badge" alt="VietQR" height="34"></a>

<details>
<summary>☕ <b>Quét mã VietQR</b></summary>
<br>

<img src="assets/vietqr.png" alt="VietQR" width="250" />
</details>

---

## Ghi công / Credits

- **Font gốc / Original Typeface:** **Michelangelus** — thiết kế bởi **Studiogusto**, đặt hàng bởi **Fabbrica di San Pietro**, giới thiệu bởi **Microsoft Design**.
- **Dấu tham chiếu / Reference Diacritics:** **EB Garamond** — **Georg Duffner** & **Octavio Pardo** ([SIL Open Font License](http://scripts.sil.org/OFL)).
- **Việt hóa & Tinh chỉnh / Vietnamese Adaptation:** **trungtypo**.
