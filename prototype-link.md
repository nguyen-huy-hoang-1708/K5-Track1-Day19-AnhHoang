# Prototype link — 3 micro-prototype A/B/C

Mỗi phương án là một trang riêng trong thư mục `prototype/`:

- [option-a.html](prototype/option-a.html): Option A, Nguyễn Huy Hoàng.
- `option-b.html`: Option B, Nguyễn Hoàng Trung.
- [option-c.html](prototype/option-c.html): Option C, Trương Anh Đức.

Cả 3 dùng chung màn hình bối cảnh, dữ liệu mẫu (3 nhóm chat, 47 tin chưa đọc hư cấu), nhiệm vụ và bộ giao diện chat. Chỉ bước tương tác ở màn hình chat là khác nhau. Quy ước chung để các trang khớp nhau: [prototype/yeu-cau-format-option.md](prototype/yeu-cau-format-option.md).

> ⚠️ **Trạng thái hiện tại:** `index.html` (bản gộp A/B/C cũ) đã được xóa. `option-a.html` **đã có** (Hoàng). `option-b.html` **chưa có**, đang chờ Trung dựng theo quy ước trên. Mã A/B cũ vẫn còn trong lịch sử git (commit `16f7885`, file `prototype/index.html`). Cho tới khi trang B có, nút chuyển sang B trong luồng luân phiên sẽ báo không tìm thấy trang.

> Link công khai qua GitHub Pages: **chỉ chạy sau khi repo được push lên GitHub và bật Pages** (Settings → Pages → Deploy from branch → `main` / root). Mở thử từng link ở cửa sổ ẩn danh trước khi nộp.

| Dùng cho | Link |
|---|---|
| Phiên test: mở **trang bất kỳ**, chọn "Người thử 1/2/3", rồi chạy lần lượt A, B, C theo thứ tự luân phiên. Các trang tự chuyển cho nhau | https://nguyen-huy-hoang-1708.github.io/K5-Track1-Day19-AnhHoang/prototype/option-c.html |
| Option A: Bộ lọc do user điều khiển | https://nguyen-huy-hoang-1708.github.io/K5-Track1-Day19-AnhHoang/prototype/option-a.html (ở màn hình bắt đầu, bấm "Chỉ thử Phương án A") |
| Option B: Bản tóm tắt nháp | https://nguyen-huy-hoang-1708.github.io/K5-Track1-Day19-AnhHoang/prototype/option-b.html *(chờ dựng)* |
| Option C: Trợ lý tự phát hiện, đề xuất | https://nguyen-huy-hoang-1708.github.io/K5-Track1-Day19-AnhHoang/prototype/option-c.html (ở màn hình bắt đầu, bấm "Chỉ thử Phương án C") |

**Luồng chạy cả 3 phương án:**

- Tester chỉ mở một link.
- Bấm "Xong" ở một phương án thì hiện màn hình chuyển tiếp. Bấm "Bắt đầu Phương án X →" để sang trang của phương án đó.
- Người thử, thứ tự, kết quả và nhật ký được mang theo trong đường dẫn (sau `#k5=`), nên chạy được cả trên GitHub Pages lẫn khi mở file trực tiếp.

**Chạy offline:** tải repo về, mở thẳng `prototype/option-c.html` (hoặc trang option bất kỳ) bằng trình duyệt. Không cần cài gì, không gọi API. Các trang phải nằm chung thư mục `prototype/`.

**Cho người điều phối:**

- Bấm **Ctrl/Cmd + Shift + G** (hoặc thêm `?ghichu=1`) để hiện cột ghi chú ẩn: annotation của option, nhật ký thao tác có mốc giây, và bảng đối chiếu đáp án G1–G7 / D1–D2 cho cả 3 cột A | B | C.
- Nút **↺ Làm lại từ đầu** đưa prototype về màn hình bắt đầu cho tester tiếp theo.
