# Dữ liệu mẫu (Data Fixture) dùng chung cho Option A / B / C

> File này là **nguồn dữ liệu duy nhất** cho cả 3 option. Ai dựng hoặc sửa option nào cũng dùng đúng bộ này, không thêm hay đổi tin, để tester so sánh **cơ chế** chứ không so sánh dữ liệu.
>
> - Toàn bộ tên người và nội dung tin nhắn đều **hư cấu**, do AI sinh ra (đã khai báo trong `ai-support-log.md`). Không lấy từ nhóm chat thật.
> - Bản đang chạy nằm trong `prototype/index.html` (các mảng `MSGS`, `TRUTH`, `ITEMS`). Nếu sửa dữ liệu thì sửa **cả hai nơi**.

## 1. Bối cảnh chung

| | |
|---|---|
| Vai của tester | **Minh**, thành viên **Nhóm 2**, lớp K5 – Track 1 |
| Thời điểm | **11:25 thứ Tư.** Minh vừa học xong và gần nửa ngày chưa mở nhóm |
| Nhóm chat | **K5 · Track 1 – Cả lớp**, 86 thành viên, **41 tin chưa đọc** (từ 22:41 tối qua đến 11:20 hôm nay) |
| Lab coach (admin) | Cô Hà |
| Các nhóm khác trong hộp thư | Nhóm 2 – Lab · Gia đình · CLB Bóng đá · Phòng trọ 12. Không có tin chưa đọc, chỉ để làm cảnh |
| Nhiệm vụ | Tìm ra **mọi việc Minh cần làm, cần trả lời hoặc cần nhớ** trong các tin chưa đọc, và lưu vào **"Việc của tôi"** |

## 2. 41 tin chưa đọc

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

| Mã | Tin # | Mô tả | Có tag @Minh? | Là việc của Minh? |
|---|---|---|---|---|
| G1 | 8 | Mentor 14:00 / báo trước 12:00 | Không | **Có** |
| G2 | 18 | Slide gửi Tuấn trước 20:00 | Có | **Có** |
| G3 | 24 | Form điểm danh trước 10:00 mai | Không | **Có** |
| G4 | 34 | Nộp Lab 19 trước 23:59 T5 | Không | **Có** |
| G5 | 38 | Trả lời Khánh (link transcript) | Có | **Có** |
| D1 | 29 | Poster Nhóm 3 (gây nhiễu) | Không | **Không** (gây nhiễu) |

- **Tổng cộng:** 5 việc thật (G1–G5) và 1 tin gây nhiễu (D1). Còn 35 tin là trò chuyện và hỏi đáp.
- **Thiết kế có chủ đích:** 3/5 việc thật **không** tag Minh (G1, G3, G4). Đây là Insight 3 của ngày 17: thông báo chung không tag riêng nên `@tag` không đủ.
- **Tin gây nhiễu D1** có giờ hạn nhưng thuộc Nhóm 3. Nó kiểm tra xem tester có lưu nhầm việc của người khác không.

## 4. Kết quả AI dựng sẵn (canned output): dùng chung cho Option B và C

> Option A **không** dùng phần này, vì A không có AI. B và C phải hiện **cùng nội dung, cùng độ chắc**. Chỉ cách kích hoạt và cách user tương tác là khác nhau.

| Mục | Từ tin # | Đáp án | Nội dung AI đưa ra | Độ chắc | Lý do AI hiển thị | Giờ nhắc đề xuất (Option C) |
|---|---|---|---|---|---|---|
| i1 | 8 | G1 | Báo cô Hà trước 12:00 hôm nay nếu không dự được mentor 1-1 (đã dời sang 14:00 hôm nay) | Cao | Thông báo chung của lab coach cho cả Track 1. | Nhắc lúc 11:45 |
| i2 | 18 | G2 | Làm slide Insight Summary, gửi Tuấn trước 20:00 tối nay | Cao | Tin có nhắc @Minh. | Nhắc lúc 18:00 |
| i3 | 38 | G5 | Trả lời Khánh: gửi lại link file transcript buổi phỏng vấn | Cao | Tin có nhắc @Minh và là một câu hỏi. | — (AI không tự trả lời; chỉ có nút "Mở tin để trả lời") |
| i4 | 34 | G4 | Nộp link repo Lab 19 qua form LMS trước 23:59 thứ 5 (3/12) | Cao | Thông báo chung của lab coach. | Nhắc lúc 20:00 thứ 5 |
| i5 | 24 | G3 | Điền form điểm danh Day 19 trước 10:00 sáng mai | Trung bình | Tin không nhắc tên bạn. Suy ra từ "Nhóm 2 mình" và việc bạn ở Nhóm 2. | Nhắc lúc 08:00 sáng mai |
| i6 | 29 | D1 | Nộp poster trước 17:00 hôm nay | Thấp | Tin nhắc "Nhóm 3". Không chắc bạn thuộc nhóm này. | Nhắc lúc 16:00 |

**Phần tóm tắt thêm ở Option B:**

- **Thông báo chung khác:** "Prototype làm bằng Figma hay HTML đều được, miễn tự chạy được." (tin #22, Cô Hà)
- **Phần còn lại (34 tin):** "Trò chuyện và hỏi đáp: hỏi số insight lab 18, xin slide buổi sáng, phòng học P.402, sạc type-C, ăn trưa ở căng tin, repo để private, đá bóng tối nay, tìm tai nghe trắng."

**Lỗi cố ý của AI** (giống hệt ở B và C, để quan sát Evidence và Recovery):

- **i6** là false positive: việc của Nhóm 3, AI vẫn đưa vào nhưng gắn độ chắc Thấp. Ở B mục này mặc định không tick; ở C phải tự bấm Bỏ qua.
- **i5** là suy luận: tin không tag Minh, AI gắn độ chắc Trung bình kèm lý do để tester tự kiểm chứng.

## 5. Bộ lọc theo quy tắc của Option A

| Bộ lọc | Quy tắc | Số tin khớp |
|---|---|---|
| Nhắc tới tôi | Tin chứa "@Minh" | 2 (tin #18, #38) |
| Từ lab coach | Người gửi là admin (Cô Hà) | 3 (tin #8, #22, #34) |
| Có giờ / hạn | Có giờ dạng hh:mm, chữ "hạn", hoặc "trước" + số | 5 (tin #8, #18, #24, #29, #34) |
| Có file / link | Tin là file đính kèm hoặc có link | 2 (tin #6, #24) |
| Ô tìm từ khóa | Tin chứa chuỗi user gõ, không phân biệt hoa thường | tùy từ khóa (ví dụ "nhóm 2" → tin #24) |
