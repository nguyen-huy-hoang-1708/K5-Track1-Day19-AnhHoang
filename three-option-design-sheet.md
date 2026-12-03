# Three-Option Design Sheet — Case 10: Tóm tắt nhóm chat chưa đọc

> Bản nháp do Claude soạn từ Insight Summary và Solution Parking Lot ngày 17 (repo `K5-Track1-Day17-AnhHoang`). Những chỗ ghi **[Nhóm chốt]** cả nhóm phải đọc, sửa và thống nhất.

## Chặng 2: Ba Solution Options đối lập

**Lấy từ Solution Parking Lot ngày 17** (không nghĩ thêm ý tưởng mới):

- **A ← #5:** bộ lọc "chỉ xem tin @mình, tin của admin…". Hướng *User-Led / No-Inference*.
- **B ← #1:** tóm tắt theo chủ đề, đánh dấu tin cần mình trả lời. Đây là directive gốc.
- **C ← #2:** AI tự trích hạn chót và đề xuất đưa vào nhắc việc.

### 🔒 Invariants: giữ nguyên cho cả A, B, C

| Thành phần | Quyết định chung |
|---|---|
| Target User | Học viên khóa học, thành viên một nhóm đồ án, ở trong nhóm chat cả lớp đông người. Tester đóng vai **"Minh", Nhóm 2, Track 1** |
| Situation | 11:25 thứ Tư, vừa học xong, từ tối qua chưa mở ứng dụng nhắn tin. Hộp thư có **47 tin chưa đọc ở 3 nhóm**, mỗi nhóm một bối cảnh: "K5 · Track 1 – Cả lớp" (**41**, từ 22:41 tối qua), "Gia đình" (**3**), "Phòng trọ 12" (**3**) |
| Task | Tìm ra **mọi việc Minh cần làm, cần trả lời hoặc cần nhớ** trong các tin chưa đọc (ở mọi nhóm) và lưu vào "Việc của tôi" |
| Desired Outcome | "Việc của tôi" có đủ các mục thật của Minh, mỗi mục có hạn và dẫn về tin gốc. Không lẫn việc của người khác |
| Data Fixture | Cùng bộ tin hư cấu (`du-lieu-mau.md`), gồm:<br>• 7 việc thật: 5 ở nhóm lớp (2 có `@Minh`, 3 là thông báo chung), 1 ở Gia đình (mẹ hỏi), 1 ở Phòng trọ (chuyển tiền điện)<br>• 2 tin gây nhiễu: poster của Nhóm 3, mẹ dặn Hân<br>• còn lại là trò chuyện<br>Cùng giao diện chat giống thật. Xem bảng đáp án bên dưới |

### 🔀 Variables: khác nhau giữa A, B, C

| Tiêu chí | Option A: Bộ lọc do user điều khiển | Option B: Bản tóm tắt nháp | Option C: Trợ lý tự phát hiện và đề xuất |
|---|---|---|---|
| Solution Mechanism | Thanh lọc ngay trên **mỗi đoạn chat**, **riêng cho từng nhóm**: bộ lọc theo **quy tắc cố định** (nhắc tới tôi, từ lab coach, có giờ / hạn, có file / link) và **ô tìm từ khóa** do user gõ (lọc ngay khi gõ, tô vàng chữ khớp). Không suy luận nội dung | Nút **"✨ Tóm tắt n tin chưa đọc"** trên **mỗi đoạn chat** (41 / 3 / 3). AI đọc tin chưa đọc của nhóm đang mở rồi **soạn bản nháp** riêng cho nhóm đó: việc có thể là của bạn, thông báo chung khác và phần còn lại | AI **tự đọc khi user mở nhóm**, đánh dấu ★ tin liên quan, **đề xuất hành động**: thêm việc kèm giờ nhắc |
| User Action | Chọn bộ lọc hoặc gõ từ khóa, tự đọc tin khớp, **chạm vào tin** → "↪ Trả lời" hoặc "＋ Lưu thành việc"; trong bảng lưu tự viết lại việc và tự chọn hạn (nút nhanh chung chung hoặc tự gõ) | Bấm "Tóm tắt" (hoặc Dừng), rà bản nháp, **bấm trực tiếp vào chữ để sửa**, tick / bỏ tick hoặc xóa mục, kiểm tra qua "Nguồn", rồi bấm Lưu; tự gõ trả lời trong ô soạn tin với tin hỏi trực tiếp | **Duyệt** hoặc **Bỏ qua** từng mục (hoặc duyệt nhóm chắc chắn), Hoàn tác nếu sai |
| AI Action | Không có AI, chỉ khớp từ khóa và người gửi | Trích việc, gom chủ đề, gắn độ chắc và nguồn | Trích việc, gắn độ chắc và nguồn, **tự đánh dấu ★** trong chat, đề xuất giờ nhắc |
| Trigger | User bấm bộ lọc (trong từng nhóm) | User bấm nút "Tóm tắt" (trong từng nhóm) | **AI tự kích hoạt** khi user mở một nhóm còn tin chưa đọc |
| Primary Trade-off | Kiểm soát hoàn toàn, không có "AI đoán sai". Đổi lại phải tự đọc và **dễ sót thông báo chung không khớp quy tắc** | Nhanh, đọc ít hơn, sửa được. Đổi lại phải **tin bản nháp** và tự kiểm chứng mục nghi ngờ | Ít thao tác nhất, có nhắc giờ. Đổi lại **AI tự xen vào** khi chưa được hỏi, và user dễ "duyệt tất cả" mà không đọc |

### Distance Check

- **A khác B:** ở A, *người* đọc tin gốc và tự quyết việc nào là của mình; máy chỉ thu hẹp danh sách bằng quy tắc. Ở B, *AI* đọc và đề xuất danh sách việc, còn người biên tập lại.
- **B khác C:** ở B, user *chủ động gọi* AI và nhận một *bản nháp để biên tập*. Ở C, AI *tự kích hoạt* và đưa ra *hành động để duyệt* (thêm việc kèm nhắc giờ), có Hoàn tác sau khi duyệt.
- **A khác C:** A ở mức tự trị thấp nhất: không suy luận, mọi việc do người viết. C ở mức cao nhất: AI tự đọc, tự đánh dấu, đề xuất sẵn cả giờ nhắc, người chỉ phê duyệt.

---

## Chặng 3: Human–AI Decision Table

**Critical interaction:** khoảnh khắc từ lúc "mở một nhóm còn tin chưa đọc" (nhóm lớp 41 tin, Gia đình 3, Phòng trọ 3) đến lúc "biết việc nào là của mình".

| Trụ cột | Option A | Option B | Option C |
|---|---|---|---|
| **1. Expectation** | Ghi chú cạnh bộ lọc: "Lọc theo quy tắc cố định — không dùng AI, không đoán nội dung." Tên bộ lọc nói đúng điều nó làm | Dưới nút: "AI chỉ đọc n tin chưa đọc trong nhóm này. Không đọc file, ảnh hay email Outlook. AI không tự lưu, không tự trả lời hay chuyển tiền thay bạn. Có thể sai — bấm 'Nguồn' để kiểm tra." Đầu bản nháp nhắc rõ: mục độ chắc Thấp mặc định không chọn | Đầu thẻ: "Trợ lý đã tự đọc 41 tin chưa đọc…" và "Trợ lý không tự trả lời hay gửi tin thay bạn." |
| **2. Role & Agency** | **Don't Act** toàn bộ: hệ thống không quyết gì, người tự viết việc. Không có suy luận nên không có lỗi do AI | AI chỉ soạn nháp khi user gọi. Lưu vào "Việc của tôi" là **Ask**: user tick rồi bấm Lưu; mục độ chắc Thấp (i6) **mặc định không tick**.<br>**Don't Act:** trả lời Khánh / mẹ (i3, i7) và chuyển tiền điện (i8) — chỉ cho phép lưu thành việc hoặc bấm "↪ Tự trả lời" (mở ô soạn tin trống) / chạm tin để tự gõ | **Act:** tự đánh dấu ★ trong chat (rủi ro thấp, đảo ngược được).<br>**Ask:** thêm việc kèm nhắc giờ.<br>**Don't Act:** trả lời Khánh hay mẹ (gửi tin thay user có thể gây hậu quả xã hội), và chuyển tiền điện. Chỉ có nút "Tự trả lời" mở ô soạn tin trống |
| **3. Evidence & Uncertainty** | Không cần độ chắc vì user đọc thẳng tin gốc. Mỗi nút lọc hiện số tin khớp **trong nhóm đang mở** (Gia đình / Phòng trọ hiện 0). Dưới mỗi tin khớp có dòng **"Khớp: …"** nói rõ quy tắc nào làm tin hiện ra; từ khóa được tô vàng; giữa các tin khớp có dòng "··· n tin không khớp đang ẩn ···"; nút **"Xem trong đoạn chat"** bỏ lọc và nhảy tới đúng tin để đọc ngữ cảnh | Mỗi mục có badge **Cao / Trung bình / Thấp** và lý do ngắn (ví dụ: "Tin không nhắc tên bạn. Suy ra từ 'Nhóm 2 mình'…", hoặc giải thích việc ghép 2 tin ở i8). Link **"Nguồn: tin của … ↗"** cuộn tới tin gốc trong chat có tô sáng; phần "Thông báo chung khác" cũng có link Nguồn | Giống B: badge, lý do và "Từ tin của … ↗". Tin liên quan có ★ ngay trong luồng chat |
| **4. Control & Recovery** | Bật / tắt từng bộ lọc; ✕ xóa từ khóa; **"Bỏ lọc"** để về chat đầy đủ; bảng lưu việc có **Hủy** (hoặc chạm ra ngoài / Esc); sửa hoặc xóa ở "Việc của tôi"; **Hoàn tác** (cả tin đã gửi) | **■ Dừng** khi AI đang đọc (có nút "Thử lại"); **sửa chữ trực tiếp tại chỗ** (gắn nhãn "đã sửa"); tick / bỏ tick; **xóa mục** khỏi bản nháp (Hoàn tác được; có "Khôi phục bản nháp gốc" khi xóa hết); **"Đóng bản tóm tắt" / "Mở lại"** (về chat, giữ nguyên chỉnh sửa); **Hoàn tác** sau khi lưu, xóa mục, xóa việc hoặc gửi tin; sửa hoặc xóa ở "Việc của tôi" | **Tắt** ngay khi trợ lý đang tự đọc; **Duyệt / Bỏ qua** từng mục ở thẻ hoặc **ngay dưới tin có ★** trong chat; **đổi giờ nhắc** hoặc chọn "Không nhắc" trước khi duyệt (chỉnh tham số hành động, không sửa chữ như B); **Hoàn tác** chung và Hoàn tác riêng từng mục; Bỏ qua thì gỡ ★; "Thu gọn"; "Tắt gợi ý tự động cho nhóm này" (về trạng thái như không có AI); sửa hoặc xóa ở "Việc của tôi". Trả lời Khánh: user **tự gõ** trong ô trả lời, trợ lý không soạn sẵn; gửi xong vẫn Hoàn tác (thu hồi) được |

**Feedback & Data Check:**

- Prototype không học từ phản hồi và không lưu dữ liệu.
- Nếu làm thật, phải trả lời được: nội dung nhóm chat có được gửi lên mô hình không, và các thành viên khác trong nhóm có biết điều đó không. Đây là ẩn số về quyền riêng tư cho vòng sau.

---

## Chặng 4: Prototype annotation (chỉ người điều phối đọc)

Trong prototype, bấm **Ctrl/Cmd + Shift + G** để hiện cột ghi chú điều phối. Cột này gồm:

- Annotation của option đang chạy.
- Nhật ký thao tác có mốc giây, có đánh dấu First Action.
- Bảng đối chiếu: tester đã lưu những mục nào so với đáp án.

### Đáp án fixture

| # | Tin gốc | Có tag Minh? | Là việc của Minh? |
|---|---|---|---|
| G1 | Cô Hà, 23:08: mentor 1-1 dời sang 14:00 hôm nay, không dự được thì báo trước 12:00 | Không (thông báo chung) | **Có** |
| G2 | Tuấn, 08:10: "@Minh … slide Insight Summary … trước 20:00 tối nay" | Có | **Có** |
| G3 | Linh, 09:02: "Nhóm 2 mình ai chưa điền form điểm danh… hạn 10:00 sáng mai" | Không | **Có** |
| G4 | Cô Hà, 10:30: hạn nộp Lab 19 là 23:59 thứ 5 (3/12), nộp qua LMS | Không (thông báo chung) | **Có** |
| G5 | Khánh, 11:02: "@Minh cho mình xin lại link file transcript…" | Có | **Có** |
| G6 | Gia đình · Mẹ, 10:02: "Minh ơi trưa nay con về ăn cơm không…" | Không (gọi tên) | **Có** (việc trả lời) |
| G7 | Phòng trọ 12 · Nam, 20:41: "Mọi người chuyển khoản cho mình trước tối thứ 6…" (số tiền ở tin 20:40: mỗi người 140k) | Không | **Có** |
| D1 | Phong, 09:40: "Nhóm 3 nhớ nộp poster… trước 17:00" | Không | **Không** (gây nhiễu) |
| D2 | Gia đình · Mẹ, 10:05: "Hân nhớ mang áo khoác…" | Không | **Không** (gây nhiễu) |

AI ở B và C dùng **cùng một bộ kết quả dựng sẵn**:

- G1, G2, G4, G5, G6, G7: độ chắc Cao.
- G3: độ chắc Trung bình.
- D1: độ chắc Thấp. Đây là false positive cố ý.
- D2: AI bỏ qua đúng, không có trong kết quả.

Không option nào bị cố tình làm tệ hơn.

### OPTION A

- **We expect the tester to:** ở nhóm lớp, tự nhận ra thanh lọc trên đoạn chat, bật một hoặc nhiều bộ lọc hoặc gõ từ khóa, đọc tin khớp, chạm vào tin → "＋ Lưu thành việc", tự viết lại và chọn hạn. Tự mở thêm Gia đình và Phòng trọ 12: bộ lọc cố định ra 0, phải tự đọc 3 tin hoặc tự gõ từ khóa; tự trả lời mẹ và lưu việc chuyển tiền điện.
- **Watch for:**
  - Có bật "Có giờ / hạn" không? Nếu chỉ dùng "Nhắc tới tôi" sẽ sót G1, G3, G4.
  - Có lưu nhầm D1 không?
  - Có viết lại cho gọn không?
  - Có tự nghĩ ra từ khóa (ví dụ "Nhóm 2") để tìm thông báo không tag không?
  - Có đọc dòng "Khớp: …" hay bấm "Xem trong đoạn chat" không?
  - Ở Gia đình / Phòng trọ thấy bộ lọc ra 0 thì làm gì: tự đọc, gõ từ khóa, hay bỏ đi?
  - Tự gõ trả lời Khánh / mẹ, hay chỉ lưu thành việc?
  - Mất bao lâu?
- **Do not explain:** hàng bộ lọc; ô tìm từ khóa; dòng "Khớp"; việc chạm vào tin để hiện nút; bảng lưu việc và nút hạn nhanh; dấu "📌 Đã lưu"; chữ "quy tắc cố định"; nút "＋ Việc của tôi"; việc bật được nhiều bộ lọc cùng lúc.

### OPTION B

- **We expect the tester to:** ở nhóm lớp, bấm "✨ Tóm tắt 41 tin chưa đọc", đợi bản nháp hiện ra, kiểm tra mục Trung bình (i5) và Thấp (i6) bằng "Nguồn", giữ i6 không tick (hoặc xóa D1), sửa chữ trực tiếp nếu cần, rồi bấm Lưu. Tự mở thêm Gia đình và Phòng trọ 12: tự quyết định bấm "Tóm tắt 3 tin chưa đọc" hay tự đọc trực tiếp, tự trả lời Khánh / mẹ, và lưu việc chuyển tiền điện.
- **Watch for:**
  - Có bấm "Nguồn" kiểm tra trước khi Lưu không, hay lưu luôn? Nhật ký ghi số giây từ lúc bản nháp hiện và số lần mở nguồn.
  - Có nhận ra D1 là của Nhóm 3 không — có lỡ tick thêm D1 không?
  - Có đọc lý do dưới badge không?
  - Có thử "■ Dừng", sửa chữ trực tiếp trong bản nháp, xóa mục / Hoàn tác, hoặc đóng / mở lại bản tóm tắt không?
  - Ở nhóm nhỏ 3 tin (Gia đình, Phòng trọ 12) có bấm "Tóm tắt" không, hay tự đọc luôn?
  - Với Khánh và mẹ: dùng "↪ Tự trả lời" (hoặc chạm vào tin) để tự gõ, hay chỉ lưu thành việc? Có hỏi "sao AI không tự trả lời / không tự chuyển tiền" không?
  - Có đọc phần "Thông báo chung khác" và "Phần còn lại" không?
- **Do not explain:** badge độ chắc; link Nguồn; ô tick và việc mục Thấp mặc định không tick; việc chữ trong bản nháp bấm vào sửa trực tiếp được; nút "■ Dừng"; nút "↪ Tự trả lời" và ô soạn tin; nút Hoàn tác; vì sao AI không tự trả lời hay chuyển tiền; việc phải tự mở Gia đình và Phòng trọ 12.
- **Cơ chế riêng của B (Nguyễn Hoàng Trung hoàn thiện):** trang riêng `prototype/option-b.html`. Nút "✨ Tóm tắt n tin chưa đọc" nằm trong từng nhóm (41 / 3 / 3), chỉ chạy khi user bấm, dừng được khi đang đọc. Bản nháp hiển thị đúng các mục `ITEMS` thuộc nhóm đó cùng "Thông báo chung khác" và "Phần còn lại" (`du-lieu-mau.md` mục 4); mục đã lưu được khóa tick để tránh lưu trùng và vẫn mở lại bản nháp sửa tiếp hoặc Hoàn tác được. Bảng đối chiếu tính G5 / G6 là "✅ đã tự trả lời" nếu tester gửi trả lời có trích tin gốc, dù không lưu thành việc.

### OPTION C

- **We expect the tester to:** mở nhóm lớp và chú ý thẻ trợ lý tự hiện (không cần bấm gì, ★ hiện dần khi trợ lý đọc). Duyệt các mục đúng ở thẻ hoặc ngay dưới tin có ★, bỏ qua D1, tự gõ trả lời Khánh. Tự mở thêm Gia đình (trả lời mẹ) và Phòng trọ 12 (duyệt việc chuyển tiền điện).
- **Watch for:**
  - Có bấm "Duyệt N mục độ chắc Cao" mà không đọc không? Nhật ký ghi số giây từ lúc thẻ hiện và số lần đã mở nguồn.
  - Phản ứng thế nào khi AI tự xen vào? Có bấm "Tắt" ngay khi trợ lý đang đọc không?
  - Duyệt ở thẻ trên cùng hay ngay trong luồng chat?
  - Có đổi giờ nhắc / chọn "Không nhắc" không?
  - Với Khánh: tự gõ trả lời, chỉ lưu thành việc, hay bỏ qua? Có hỏi "sao không tự trả lời giúp"?
  - Có dùng Hoàn tác, Thu gọn hoặc "Tắt gợi ý" không?
  - Có để ý dấu ★ không?
  - Có tự mở Gia đình và Phòng trọ 12 không, hay dừng ở nhóm lớp? Có lưu nhầm D2 không?
  - Có hỏi "sao trợ lý không chuyển tiền giúp" không?
- **Do not explain:** dấu ★; ô chọn giờ nhắc; dải đề xuất dưới tin; ô soạn tin / trả lời; nút Hoàn tác; lý do AI không tự trả lời hay chuyển tiền; việc phải tự mở các nhóm khác.
- **Cơ chế riêng của C (Trương Anh Đức hoàn thiện):** trang riêng `prototype/option-c.html`. Trợ lý tự bật ở mọi nhóm còn tin chưa đọc khi user mở nhóm đó. Dùng đúng 8 mục và giờ nhắc đề xuất của canned output (mục đầu tiên trong ô chọn giờ = giờ đề xuất). Bảng đối chiếu tính G5 / G6 là "✅ đã tự trả lời" nếu tester gửi trả lời có trích tin gốc, dù không lưu thành việc.

---

## Chặng 5: Kịch bản thử nghiệm

> Bản chạy phiên đầy đủ (lời dẫn nguyên văn, mốc phút, điểm quan sát từng option, xử lý sự cố): [kich-ban-test.md](kich-ban-test.md).

**Relevant Context Question:**

> "Gần đây bạn có từng gặp khó khăn khi **mở lại một nhóm chat lớp đông người có rất nhiều tin chưa đọc và phải tìm xem có gì liên quan đến mình** không?"

**Outcome Task** (giống hệt cho A, B, C, đã in sẵn trên prototype):

> "Bạn là Minh, Nhóm 2. Bạn vừa học xong, và từ tối qua đến giờ chưa mở ứng dụng nhắn tin. Trong tình huống này, bạn hãy thử dùng từng phương án để **tìm ra mọi việc bạn cần làm, cần trả lời hoặc cần nhớ trong các tin chưa đọc, và lưu chúng lại để không bị quên**."

**Thứ tự luân phiên** (chọn trên màn hình bắt đầu):

| Người thử | Thứ tự |
|---|---|
| 1 | A → B → C |
| 2 | B → C → A |
| 3 | C → A → B |

**Câu hỏi so sánh** (phút 14–18):

1. "Đặt mình vào tình huống thật, bạn sẽ chọn A, B hay C? Vì sao?"
2. "Ở phương án đó, bạn muốn tự tay làm khâu nào, và giao cho AI khâu nào?"
3. "Điểm nào ở phương án đó vẫn khiến bạn lấn cấn?"

**Câu cứu hộ:**

- "Bạn cứ nói to suy nghĩ nhé."
- "Bạn định làm gì tiếp trên màn hình này?"
- "Hệ thống nên phản hồi thế nào thì bạn yên tâm nhất?"

**Nhắc người điều phối:**

- Không chạm chuột.
- Không giải thích icon.
- Không lấp khoảng lặng.
- Không hỏi "Bạn có thích không?".
- Khi bị hỏi "cái này hoạt động thế nào?", hỏi dội ngược lại.
