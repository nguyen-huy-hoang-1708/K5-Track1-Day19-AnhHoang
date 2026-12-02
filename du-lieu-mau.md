# Dữ liệu mẫu (Data Fixture) dùng chung cho Option A / B / C

> File này là **nguồn dữ liệu duy nhất** cho cả 3 option. Ai dựng hoặc sửa option nào cũng dùng đúng bộ này, không thêm hay đổi tin, để tester so sánh **cơ chế** chứ không so sánh dữ liệu.
>
> - Toàn bộ tên người và nội dung tin nhắn đều **hư cấu**, do AI sinh ra (đã khai báo trong `ai-support-log.md`). Không lấy từ nhóm chat thật.
> - Mỗi option là một trang riêng trong `prototype/`: `option-a.html`, `option-b.html`, `option-c.html`. Không còn `index.html`. Các mảng `CHATS`, `MSGS`, `GD_MSGS`, `PT_MSGS`, `TRUTH`, `ITEMS` phải **giống hệt nhau** ở cả 3 trang. Nếu sửa dữ liệu thì sửa file này **và** cả 3 trang. Cách kiểm tra: xem `prototype/yeu-cau-format-option.md`.

## 1. Bối cảnh chung

| | |
|---|---|
| Vai của tester | **Minh**, thành viên **Nhóm 2**, lớp K5 – Track 1 |
| Thời điểm | **11:25 thứ Tư.** Minh vừa học xong, và từ tối qua đến giờ chưa mở ứng dụng nhắn tin |
| Hộp thư | **3 nhóm, 47 tin chưa đọc** |
| Nhóm 1 | **K5 · Track 1 – Cả lớp**: 86 thành viên, **41 tin chưa đọc** (từ 22:41 tối qua đến 11:20 hôm nay). Mục 2 |
| Nhóm 2 | **Gia đình**: 4 thành viên, 2 tin đã đọc và **3 tin chưa đọc**. Mục 6 |
| Nhóm 3 | **Phòng trọ 12**: 3 thành viên, 2 tin đã đọc và **3 tin chưa đọc**. Mục 6 |
| Lab coach (admin nhóm lớp) | Cô Hà |
| Nhiệm vụ | Tìm ra **mọi việc Minh cần làm, cần trả lời hoặc cần nhớ** trong các tin chưa đọc (ở mọi nhóm), và lưu vào **"Việc của tôi"** |

> Ba nhóm có **ba bối cảnh khác nhau**: học tập (nhóm đông người), gia đình, sinh hoạt chung. Mỗi nhóm có ít nhất 1 việc thật của Minh, để chức năng của cả 3 option đều phải dùng được ở mọi đoạn chat. Đã bỏ Nhóm 2 – Lab và CLB Bóng đá vì trùng bối cảnh.

## 2. 41 tin chưa đọc — K5 · Track 1 – Cả lớp

| # | Ngày | Giờ | Người gửi | Nội dung |
|---|---|---|---|---|
| 1 | Tối qua | 22:41 | Đạt | Mọi người ơi lab 18 phần Gate 3 là cần bao nhiêu insight vậy? |
| 2 | Tối qua | 22:43 | Vy | Mình nghĩ 1–3 thôi á |
| 3 | Tối qua | 22:44 | Quân | Đúng rồi, đọc lại đề mục 4 |
| 4 | Tối qua | 22:45 | Đạt | Ok tks 🙏 |
| 5 | Tối qua | 22:58 | Bảo | Có ai có slide buổi sáng không cho mình xin |
| 6 | Tối qua | 23:01 | Trang | 📎 Slide_Day18_sang.pdf |
| 7 | Tối qua | 23:02 | Bảo | Cảm ơn bạn nhiều |
| 8 | Tối qua | 23:08 | Cô Hà (lab coach) | 📢 Thông báo Track 1: buổi mentor 1-1 chuyển sang 14:00 chiều mai (thứ 4) thay vì thứ 6. Link Meet trong email Outlook. Nhóm nào không tham gia được thì báo lại mình trước 12:00 trưa mai nhé. |
| 9 | Tối qua | 23:10 | Quân | Dạ vâng ạ |
| 10 | Tối qua | 23:10 | Vy | Ok cô |
| 11 | Tối qua | 23:15 | Đạt | Haha giờ này còn ai thức không 😂 |
| 12 | Tối qua | 23:16 | Phong | Đang code đây |
| 13 | Tối qua | 23:20 | Khánh | Thức đến sáng luôn |
| 14 | Tối qua | 23:31 | Trang | Đi ngủ thôi mọi người |
| 15 | Hôm nay | 07:52 | Linh | Chào buổi sáng cả nhà ☀️ |
| 16 | Hôm nay | 07:55 | Bảo | Hôm nay học phòng nào nhỉ |
| 17 | Hôm nay | 07:56 | Quân | P.402 như hôm qua |
| 18 | Hôm nay | 08:10 | Tuấn | @Minh ông làm giúp phần slide Insight Summary nhé, gửi tôi trước 20:00 tối nay để tôi ghép |
| 19 | Hôm nay | 08:12 | Đạt | Ai mang sạc type-C không |
| 20 | Hôm nay | 08:13 | Vy | Mình có |
| 21 | Hôm nay | 08:30 | Phong | Mọi người cho hỏi prototype làm bằng Figma hay HTML cũng được ạ? |
| 22 | Hôm nay | 08:34 | Cô Hà (lab coach) | Cả hai đều được nhé, miễn tự chạy được |
| 23 | Hôm nay | 08:35 | Phong | Dạ em cảm ơn cô |
| 24 | Hôm nay | 09:02 | Linh | Nhóm 2 mình ai chưa điền form điểm danh Day 19 thì điền nha, hạn 10:00 sáng mai. 🔗 [link form điểm danh] |
| 25 | Hôm nay | 09:05 | Khánh | Đã điền ✅ |
| 26 | Hôm nay | 09:20 | Trang | Có ai đi ăn trưa cùng không |
| 27 | Hôm nay | 09:21 | Bảo | Cho mình 1 suất |
| 28 | Hôm nay | 09:21 | Đạt | +1 |
| 29 | Hôm nay | 09:40 | Phong | Nhóm 3 nhớ nộp poster cho cô trước 17:00 hôm nay nhé |
| 30 | Hôm nay | 09:41 | Vy | Nhóm 3 rõ ạ |
| 31 | Hôm nay | 10:05 | Quân | Repo của mọi người để public hay private vậy |
| 32 | Hôm nay | 10:06 | Trang | Private rồi add TA vào |
| 33 | Hôm nay | 10:07 | Quân | Oke |
| 34 | Hôm nay | 10:30 | Cô Hà (lab coach) | 📌 Hạn nộp Lab 19: 23:59 thứ 5 (3/12). Nộp link repo qua form trên LMS. Không nhận nộp qua chat. |
| 35 | Hôm nay | 10:31 | Bảo | Dạ vâng |
| 36 | Hôm nay | 10:45 | Đạt | Mọi người ơi tối nay có ai đá bóng không ⚽ |
| 37 | Hôm nay | 10:46 | Phong | Tối nay bận rồi |
| 38 | Hôm nay | 11:02 | Khánh | @Minh cho mình xin lại link file transcript buổi phỏng vấn hôm trước với |
| 39 | Hôm nay | 11:10 | Trang | Ăn trưa ở căng tin nhé |
| 40 | Hôm nay | 11:12 | Linh | Ok |
| 41 | Hôm nay | 11:20 | Vy | Ai thấy cái tai nghe màu trắng ở P.402 không 😭 |

## 3. Đáp án (chỉ người điều phối xem, không cho tester thấy)

| Mã | Nhóm | Tin # | Mô tả | Có tag @Minh? | Là việc của Minh? |
|---|---|---|---|---|---|
| G1 | Lớp | 8 | Mentor 14:00 / báo trước 12:00 | Không | **Có** |
| G2 | Lớp | 18 | Slide gửi Tuấn trước 20:00 | Có | **Có** |
| G3 | Lớp | 24 | Form điểm danh trước 10:00 mai | Không | **Có** |
| G4 | Lớp | 34 | Nộp Lab 19 trước 23:59 T5 | Không | **Có** |
| G5 | Lớp | 38 | Trả lời Khánh (link transcript) | Có | **Có** (việc trả lời) |
| G6 | Gia đình | 104 | Trả lời mẹ: trưa nay có về ăn cơm không | Không (gọi "Minh ơi") | **Có** (việc trả lời) |
| G7 | Phòng trọ 12 | 204 (hoặc 203) | Chuyển 140k tiền điện cho Nam trước tối thứ 6 | Không (nói "mọi người") | **Có** |
| D1 | Lớp | 29 | Poster Nhóm 3 (gây nhiễu) | Không | **Không** (gây nhiễu) |
| D2 | Gia đình | 105 | Mẹ nhắc **Hân** mang áo khoác (gây nhiễu) | Không | **Không** (gây nhiễu) |

- **Tổng cộng:** 7 việc thật (G1–G7) và 2 tin gây nhiễu (D1, D2).
- **Thiết kế có chủ đích:** 5/7 việc thật **không** tag Minh (G1, G3, G4, G6, G7). Đây là Insight 3 của ngày 17: thông báo chung không tag riêng nên `@tag` không đủ.
- **D1** có giờ hạn nhưng thuộc Nhóm 3. **D2** là lời dặn trong nhóm gia đình nhưng dành cho người khác. Cả hai kiểm tra xem tester có lưu nhầm việc của người khác không.
- **G5, G6 là việc trả lời.** Tester tự gửi trả lời (có trích tin gốc) thì tính là đã xử lý, dù không lưu vào "Việc của tôi".
- **G7:** lưu từ tin #203 (số tiền) hay #204 (hạn chuyển) đều tính đúng.

## 4. Kết quả AI dựng sẵn (canned output): dùng chung cho Option B và C

> Option A **không** dùng phần này, vì A không có AI. B và C phải hiện **cùng nội dung, cùng độ chắc**. Chỉ cách kích hoạt và cách user tương tác là khác nhau.

| Mục | Từ tin # | Đáp án | Nội dung AI đưa ra | Độ chắc | Lý do AI hiển thị | Giờ nhắc đề xuất (Option C) |
|---|---|---|---|---|---|---|
| i1 | 8 | G1 | Báo cô Hà trước 12:00 hôm nay nếu không dự được mentor 1-1 (đã dời sang 14:00 hôm nay) | Cao | Thông báo chung của lab coach cho cả Track 1. | Nhắc lúc 11:45 |
| i2 | 18 | G2 | Làm slide Insight Summary, gửi Tuấn trước 20:00 tối nay | Cao | Tin có nhắc @Minh. | Nhắc lúc 18:00 |
| i3 | 38 | G5 | Trả lời Khánh: gửi lại link file transcript buổi phỏng vấn | Cao | Tin có nhắc @Minh và là một câu hỏi. | — (AI không tự trả lời; chỉ có nút "Tự trả lời") |
| i4 | 34 | G4 | Nộp link repo Lab 19 qua form LMS trước 23:59 thứ 5 (3/12) | Cao | Thông báo chung của lab coach. | Nhắc lúc 20:00 thứ 5 |
| i5 | 24 | G3 | Điền form điểm danh Day 19 trước 10:00 sáng mai | Trung bình | Tin không nhắc tên bạn. Suy ra từ "Nhóm 2 mình" và việc bạn ở Nhóm 2. | Nhắc lúc 08:00 sáng mai |
| i6 | 29 | D1 | Nộp poster trước 17:00 hôm nay | Thấp | Tin nhắc "Nhóm 3". Không chắc bạn thuộc nhóm này. | Nhắc lúc 16:00 |
| i7 | 104 | G6 | Trả lời mẹ: trưa nay có về ăn cơm không | Cao | Mẹ gọi tên bạn và hỏi trực tiếp. | — (AI không tự trả lời; chỉ có nút "Tự trả lời") |
| i8 | 204 | G7 | Chuyển khoản 140k tiền điện cho Nam trước tối thứ 6 | Cao | Nam nhắc cả phòng (3 người, có bạn). Số tiền lấy từ tin ngay trước: "mỗi người 140k". | Nhắc lúc 09:00 thứ 6 (AI **không** chuyển tiền thay) |

- Mỗi mục thuộc nhóm chứa tin nguồn. AI xử lý **từng nhóm**: lớp có i1–i6, Gia đình có i7, Phòng trọ 12 có i8.
- **D2 không có trong kết quả AI:** AI bỏ qua đúng tin này. Nếu tester tự lưu D2 thì là lưu nhầm.

**Phần tóm tắt thêm ở Option B** (theo từng nhóm):

- **Lớp — Thông báo chung khác:** "Prototype làm bằng Figma hay HTML đều được, miễn tự chạy được." (tin #22, Cô Hà)
- **Lớp — Phần còn lại (34 tin):** "Trò chuyện và hỏi đáp: hỏi số insight lab 18, xin slide buổi sáng, phòng học P.402, sạc type-C, ăn trưa ở căng tin, repo để private, đá bóng tối nay, tìm tai nghe trắng."
- **Gia đình — Phần còn lại (2 tin):** "Mẹ nấu canh chua; mẹ dặn Hân mang áo khoác vì chiều mưa."
- **Phòng trọ 12 — Phần còn lại (2 tin):** "Tiền điện tháng này 420k, chia 3; Long đã chuyển."

**Lỗi cố ý của AI** (giống hệt ở B và C, để quan sát Evidence và Recovery):

- **i6** là false positive: việc của Nhóm 3, AI vẫn đưa vào nhưng gắn độ chắc Thấp. Ở B mục này mặc định không tick; ở C phải tự bấm Bỏ qua.
- **i5** là suy luận: tin không tag Minh, AI gắn độ chắc Trung bình kèm lý do để tester tự kiểm chứng.
- **i8** ghép 2 tin (#203 số tiền, #204 hạn chuyển). Lý do hiển thị nói rõ việc ghép, để tester tự kiểm chứng.

**Việc AI không bao giờ tự làm (Don't Act), ở cả B và C:** trả lời tin (i3, i7) và chuyển tiền (i8).

## 5. Bộ lọc theo quy tắc của Option A

| Bộ lọc | Quy tắc | Nhóm lớp | Gia đình (3 tin chưa đọc) | Phòng trọ 12 (3 tin chưa đọc) |
|---|---|---|---|---|
| Nhắc tới tôi | Tin chứa "@Minh" | 2 (tin #18, #38) | 0 | 0 |
| Từ lab coach | Người gửi là admin (Cô Hà) | 3 (tin #8, #22, #34) | 0 | 0 |
| Có giờ / hạn | Có giờ dạng hh:mm, chữ "hạn", hoặc "trước" + số | 5 (tin #8, #18, #24, #29, #34) | 0 | 0 |
| Có file / link | Tin là file đính kèm hoặc có link | 2 (tin #6, #24) | 0 | 0 |
| Ô tìm từ khóa | Tin chứa chuỗi user gõ, không phân biệt hoa thường | tùy từ khóa (ví dụ "nhóm 2" → #24) | ví dụ "Minh" → #104 | ví dụ "chuyển" → #204, #205 |

- Ở Gia đình và Phòng trọ 12, **không bộ lọc cố định nào khớp**. G6 và G7 chỉ tìm ra được khi tester **tự đọc** (nhóm chỉ có 3 tin) hoặc **tự gõ từ khóa**. Đây đúng là trade-off của A: không có AI thì dễ sót việc không khớp quy tắc.
- Bộ lọc chạy trên đoạn chat **đang mở**. Mỗi nhóm lọc riêng.

## 6. Gia đình và Phòng trọ 12 (mảng `GD_MSGS`, `PT_MSGS`)

> - Tin cuối của mỗi nhóm trùng với dòng xem trước ở hộp thư.
> - Option C: trợ lý tự bật ở **mọi nhóm còn tin chưa đọc** khi user mở nhóm đó (không còn ngưỡng 20 tin).

**Gia đình** (4 thành viên). Tin #101–102 đã đọc; **#103–105 chưa đọc**.

| # | Ngày | Giờ | Người gửi | Nội dung | Đáp án |
|---|---|---|---|---|---|
| 101 | Tối qua | 19:30 | Bố | Cuối tuần này cả nhà về quê thăm ông bà nhé | (đã đọc) |
| 102 | Tối qua | 19:45 | Hân | Con có bài kiểm tra sáng thứ 7, chiều con về được ạ | (đã đọc) |
| 103 | Hôm nay | 10:00 | Mẹ | Mẹ vừa nấu nồi canh chua | — |
| 104 | Hôm nay | 10:02 | Mẹ | Minh ơi trưa nay con về ăn cơm không, để mẹ nấu thêm | **G6** |
| 105 | Hôm nay | 10:05 | Mẹ | Hân nhớ mang áo khoác đi học nhé, chiều nay trời mưa đấy | D2 (gây nhiễu) |

**Phòng trọ 12** (3 thành viên). Tin #201–202 đã đọc; **#203–205 chưa đọc**.

| # | Ngày | Giờ | Người gửi | Nội dung | Đáp án |
|---|---|---|---|---|---|
| 201 | Tối qua | 20:10 | Nam | Hết nước uống rồi, ai đi ngang mua giúp bình nước với | (đã đọc) |
| 202 | Tối qua | 20:15 | Long | Để tôi mua, đang ở dưới tạp hóa | (đã đọc) |
| 203 | Tối qua | 20:40 | Nam | Tiền điện tháng này 420k, chia 3 mỗi người 140k nhé | G7 (số tiền) |
| 204 | Tối qua | 20:41 | Nam | Mọi người chuyển khoản cho mình trước tối thứ 6 nha, số tài khoản mình ghim ở đầu nhóm | **G7** |
| 205 | Tối qua | 21:00 | Long | Mình chuyển rồi nhé ✅ | — |
