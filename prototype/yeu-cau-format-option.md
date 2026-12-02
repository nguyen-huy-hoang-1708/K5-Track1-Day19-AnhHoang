# Yêu cầu: dựng Option A và B theo format của Option C

> Gửi Hoàng (Option A) và Trung (Option B). Mẫu để làm theo là [option-c.html](option-c.html) của Đức. Dữ liệu chuẩn: [du-lieu-mau.md](../du-lieu-mau.md).
>
> **Đã thay đổi:**
> - `index.html` đã bị xóa. Mã A/B cũ vẫn còn trong git: `git show 16f7885:prototype/index.html`.
> - Mỗi option giờ là **một trang tự chứa**.
> - Hộp thư có **3 nhóm** (Lớp, Gia đình, Phòng trọ 12), tổng **47 tin chưa đọc**, **7 việc thật** (G1–G7) và **2 tin gây nhiễu** (D1, D2).
> - Giao diện chat **giống ứng dụng nhắn tin thật**.
> - Chức năng của mỗi option phải **dùng được ở cả 3 nhóm**.

## 1. Kết quả cần có

| File | Ai làm | Ghi chú |
|---|---|---|
| `prototype/option-a.html` | Hoàng | Lấy cơ chế A cũ (bộ lọc, ô từ khóa, "＋ Việc của tôi", "Khớp: …", "Xem trong đoạn chat"), áp cho từng nhóm |
| `prototype/option-b.html` | Trung | Lấy cơ chế B cũ (nút "Tóm tắt", Dừng, bản nháp sửa được, tick, Nguồn, Lưu), áp cho từng nhóm |
| `prototype/option-c.html` | Đức | Đã xong |

Không có trang chung. **Trang nào cũng là điểm bắt đầu được**: màn hình bắt đầu có nút chọn "Người thử 1/2/3", và các trang tự chuyển cho nhau theo thứ tự luân phiên.

## 2. Luật 70/30: phần bắt buộc giống hệt C

Cách làm nhanh nhất: **sao `option-c.html` thành `option-a.html` / `option-b.html`, rồi chỉ thay phần riêng của C** (mục 3).

Giữ nguyên văn, không sửa chữ, không đổi màu:

- [ ] **Toàn bộ CSS**, trừ khối "riêng Option C" ở cuối. Bỏ khối đó và thêm khối riêng của mình, có ghi chú.
- [ ] **Dữ liệu:** `MSGS`, `GD_MSGS`, `PT_MSGS`, `CHATS`, `TRUTH`, `ITEMS`, `CONF`, `ORDERS`, `OPT_NAME`, giống hệt từng ký tự. Option A không dùng `ITEMS` nhưng vẫn giữ, để kiểm tra chéo bằng lệnh ở mục 5.
- [ ] **Màn hình bắt đầu** `startScreen()`: cùng đoạn Tình huống / Nhiệm vụ, 3 nút Người thử, nút "Chỉ thử Phương án X". Chỉ đổi chữ C thành A hoặc B.
- [ ] **Màn hình giữa và cuối:** `betweenScreen()`, `endScreen()`.
- [ ] **Thanh nhiệm vụ** `renderTaskbar()`: `Phương án X · i/n`, nút "↺ Làm lại từ đầu", cùng câu nhiệm vụ.
- [ ] **Khung điện thoại:** `statusBar()` (11:25, 📶 4G 🔋 76%).
- [ ] **Hộp thư** `inboxScreen()`:
  - ô tìm kiếm trang trí, các tab "Tất cả · Chưa đọc · Nhóm";
  - 3 nhóm, chữ đậm và badge đỏ khi còn chưa đọc. Mở nhóm thì đánh dấu đã đọc (`S.read[k]`);
  - dòng xem trước lấy từ tin cuối, hoặc tin user vừa gửi;
  - chip `🤖 n đề xuất` là riêng của C, A/B bỏ đi.
- [ ] **Bong bóng chat** `bubbles()`:
  - avatar chữ cái theo màu tên, tên người gửi ở tin đầu mỗi lượt, nhãn "Lab coach";
  - giờ trong bong bóng, thẻ file PDF, @Minh tô màu, chữ link gạch chân;
  - nhãn ngày, nhãn "▼ n tin chưa đọc", tin của mình bên phải màu xanh.
  - Phần ★ và `cStrip` là của C. Thay bằng phần của mình, ví dụ dòng "Khớp: …" của A.
- [ ] **Ô soạn tin** `composer()`:
  - user tự gõ và gửi được ở mọi nhóm (Enter = Gửi);
  - có khung trích dẫn khi trả lời một tin cụ thể;
  - tin gửi lưu vào `S.c.sent` (đổi tên tùy ý) với dạng `{n, chat, replyTo, text, t:'11:26'}`.
  - Lý do: G5, G6 là việc trả lời, nên option nào cũng phải cho user tự trả lời.
- [ ] **"Việc của tôi"** `todoScreen()`: Sửa, Xóa, Xem tin gốc (mở đúng nhóm và tô sáng tin), Hoàn tác, "Xong Phương án X →".
- [ ] **Cột ghi chú điều phối** `renderFac()`:
  - giữ nguyên bảng đối chiếu G1–G7 / D1–D2 với **3 cột A | B | C**;
  - giữ logic `alt` (G7 tính cả tin #203) và `reply` (gửi trả lời có trích dẫn tin #38 / #104 thì tính "✅ đã tự trả lời");
  - đổi `NOTES_C` thành annotation của mình (Expect / Watch for / Do not explain).
- [ ] **Định dạng nhật ký:** `[X +Ns] hành động`. Thao tác đầu tiên gắn `← FIRST ACTION`. Thao tác riêng bắt đầu bằng `A:` / `B:`. Có ghi tên nhóm khi thao tác trong một nhóm.

## 3. Phần riêng (30%): áp cho từng nhóm

Mỗi option phải chạy được ở **cả 3 nhóm**, không chỉ nhóm lớp.

**Option A (Hoàng):**
- Thanh bộ lọc và ô từ khóa nằm trong **mỗi đoạn chat**, và chỉ lọc tin của nhóm đang mở. Bộ lọc riêng cho từng nhóm, hoặc dùng chung, tùy Hoàng chọn rồi ghi vào annotation.
- Số tin khớp ở mỗi nhóm đã tính sẵn trong `du-lieu-mau.md` mục 5. Ở Gia đình và Phòng trọ, **không bộ lọc cố định nào khớp**, nên G6, G7 chỉ tìm được khi tự đọc hoặc tự gõ từ khóa. Giữ nguyên như vậy, đây là trade-off của A. Đừng thêm quy tắc mới để "cứu" A.
- "＋ Việc của tôi" và ô Hạn dùng được ở mọi nhóm.

**Option B (Trung):**
- Nút "✨ Tóm tắt n tin chưa đọc" nằm trong **mỗi đoạn chat**, với n = số tin chưa đọc của nhóm (41 / 3 / 3).
- Bản nháp của mỗi nhóm chỉ gồm các mục `ITEMS` có tin nguồn thuộc nhóm đó (lớp: i1–i6, Gia đình: i7, Phòng trọ: i8), cộng phần "Thông báo chung khác" và "Phần còn lại" của nhóm (`du-lieu-mau.md` mục 4).
- Mục độ chắc Thấp (i6) mặc định không tick, như cũ.
- Mục trả lời (i3, i7): B **không** tự gửi. Lưu thành việc thì được; trả lời thì user tự gõ trong ô soạn tin.
- Mục chuyển tiền (i8): B **không** chuyển tiền. Chỉ lưu thành việc.

**Chung cho A và B:** không thêm hay đổi dữ liệu. Không làm trang của mình "xịn" hơn hẳn hai trang kia (dấu hiệu cảnh báo ở Cổng 4).

## 4. Giao thức chuyển trang (chép nguyên từ C)

Dữ liệu phiên đi kèm đường dẫn, sau `#k5=` (JSON, `encodeURIComponent`). Không dùng `sessionStorage`, vì khi mở bằng `file://` một số trình duyệt chặn.

```js
{ tester: 2,                         // số người thử 1|2|3
  order: ['B','C','A'],              // thứ tự luân phiên (ORDERS)
  idx: 1,                            // vị trí phương án sắp chạy trong order
  results: { B:[8,18,104] },         // id tin gốc của các việc đã lưu, theo phương án
  replied: { B:[38,'chat:gd'] },     // id tin đã trả lời có trích dẫn; 'chat:<k>' = có nhắn trong nhóm k nhưng không trích dẫn
  log: ['Người thử 2: B → C → A', '…'] }
```

Chép nguyên các hàm `pageOf`, `handoffData`, `goTo`, `readHandoff` và phần **KHỞI ĐỘNG** cuối file:

1. **Mở trang**, có `#k5=` và `order[idx]` đúng là option của trang → chạy ngay trong luồng luân phiên (`S.rotation = true`). Không có thì hiện màn hình bắt đầu.
2. **Bấm "Người thử n"** → nếu `order[0]` là option của trang thì chạy luôn; nếu không thì `goTo(order[0])`.
3. **Bấm "Xong":**
   - ghi `results.X` và `replied.X`, rồi `idx++`;
   - còn phương án tiếp theo → màn hình chuyển tiếp, nút "Bắt đầu Phương án Y →" gọi `goTo(Y)`;
   - hết → màn hình kết thúc, nhật ký ghi `— HẾT 3 PHƯƠNG ÁN —`.
4. **Bấm "Làm lại từ đầu"** → về màn hình bắt đầu của chính trang đó.
5. **Giữ `?ghichu=1`** mỗi lần chuyển trang (`goTo` đã làm sẵn).

## 5. Kiểm tra trước khi push

- [ ] Dữ liệu 3 trang giống hệt nhau. Chạy lệnh này trong thư mục `prototype/`, mọi dòng phải ra `OK`:
  ```bash
  node -e "const fs=require('fs');const g=(f,n)=>{const s=fs.readFileSync(f,'utf8').replace(/\r/g,'');const i=s.indexOf('const '+n+' = [');return s.slice(i,s.indexOf('];',i)+2)};for(const n of ['MSGS','GD_MSGS','PT_MSGS','CHATS','TRUTH','ITEMS'])for(const f of ['option-a.html','option-b.html'])console.log(n,f,g(f,n)===g('option-c.html',n)?'OK':'KHÁC')"
  ```
- [ ] Từ **mỗi** trang, chạy đủ Người thử 1, 2, 3 tới màn hình "Bạn đã thử xong cả 3 phương án".
  - Bảng đối chiếu có đủ 3 cột A | B | C.
  - Nhật ký liền mạch qua các trang.
- [ ] Ở trang của mình, cả 3 nhóm đều: mở được, hết badge chưa đọc sau khi mở, dùng được chức năng của option, gửi tin và trả lời có trích dẫn được.
- [ ] "Xem tin gốc" từ "Việc của tôi" mở đúng nhóm và tô sáng đúng tin.
- [ ] Thử cả hai cách mở: GitHub Pages (cửa sổ ẩn danh) và mở thẳng file trên máy.
- [ ] Ghi một dòng vào `ai-support-log.md` nếu có dùng AI để dựng.
