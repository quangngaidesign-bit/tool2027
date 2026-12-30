# Tool2027

Kho phát hành bản cập nhật cho **Tool cài phần mềm và sửa lỗi 2027** (Võ Đình Din).

Tải bản mới nhất ở mục [Releases](../../releases/latest). Tool tự kiểm tra và cập nhật khi mở.

## Cách phát hành bản mới
1. Đưa exe mới vào `ban-phat-hanh/Tool2027-X.Y.Z.exe`.
2. Sửa `version.json`: `version`, `url`, `sha256` (SHA-256 của exe), `notes`, `mandatory`.
3. Tool đọc `https://raw.githubusercontent.com/quangngaidesign-bit/tool2027/main/version.json` mỗi lần mở.
