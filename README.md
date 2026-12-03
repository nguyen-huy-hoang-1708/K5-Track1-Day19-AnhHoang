# K5 · Track 1 · Lab ngày 19 — Nhóm AnhHoang

> Three Prototypes, One Next Change. Thành viên: xem [TEAM.md](TEAM.md). Ngày 17: repo `K5-Track1-Day17-AnhHoang`.

| File | Nội dung |
|---|---|
| [three-option-design-sheet.md](three-option-design-sheet.md) | Comparison Contract, Distance Check, Human–AI Decision Table, annotation, kịch bản test |
| [kich-ban-test.md](kich-ban-test.md) | Kịch bản phiên thử cho người điều phối: lời dẫn nguyên văn, mốc thời gian, điểm quan sát A/B/C, xử lý sự cố |
| [prototype-link.md](prototype-link.md) | Link vào 3 micro-prototype A/B/C |
| [du-lieu-mau.md](du-lieu-mau.md) | Dữ liệu mẫu dùng chung cho A/B/C: 3 nhóm chat, 47 tin chưa đọc hư cấu, đáp án, canned AI output |
| `prototype-feedback-<MHV>.md` | Phiếu ghi phiên thử, mỗi người điều phối một file |
| [group-feedback-synthesis.md](group-feedback-synthesis.md) | Tổng hợp 3 phiên, Next Change, Still Unproven |
| [ai-support-log.md](ai-support-log.md) | Nhật ký dùng AI của cả nhóm |

---

## 1. Case

**Case mở: Tóm tắt nhóm chat chưa đọc**, giữ nguyên từ ngày 17.

- **Solution directive gốc:** nút "Tóm tắt" cho nhóm chat có nhiều tin chưa đọc.
- **Ngày 17:** nhóm đi ngược về pain và phỏng vấn 3 học viên:
  - Nguyễn Việt Hưng, do Hoàng phỏng vấn.
  - Nhài, do Trung phỏng vấn.
  - Đặng Minh Thu, do Đức phỏng vấn.
- **Ngày 19:** đưa 3 cách chia việc Người–AI cho chính 3 người đó thử.

## 2. Hypothesis Problem

**Insight làm điểm tựa (từ ngày 17):**

- **Insight 1:** đọc và sàng lọc tốn 10–15 phút mỗi phiên; khi quá nhiều tin, user bỏ không đọc.
- **Insight 3:** tin cần hành động thường là *thông báo chung* không tag riêng, nên `@tag` không đủ.

**Hypothesis Problem [Nhóm chốt]:**

> Khi **quay lại nhóm chat khóa học trên Zalo sau vài giờ không xem và thấy hàng chục đến hàng trăm tin chưa đọc** *(Situation)*, **học viên trong nhóm học tập đông người** *(User)* gặp khó khi **lọc ra những tin thực sự yêu cầu mình làm gì đó — việc được giao, câu hỏi cho mình, lịch và hạn** *(Job)*, bởi vì **các tin đó thường là thông báo chung không tag riêng và bị trộn lẫn với hỏi đáp, trò chuyện** *(Barrier)*, dẫn đến **mất 10–15 phút mỗi lần đọc kỹ để sàng lọc, hoặc bỏ không đọc và có lúc lỡ việc, lỡ lịch** *(Consequence)*.

**Bằng chứng từ ngày 17** (trích nguyên văn từ Insight Summary):

- Nhài: *"em nhận ra nó bằng cách phải đọc kỹ những cái tin nhắn đấy và em nghĩ là những cái đấy khiến em khá mất thời gian khi phải sàng lọc như thế"* (02:16)
- Hưng: *"15 phút trong cái phiên đó để mình tìm kiếm lại những cái thông tin mà mình đã bỏ lỡ"* (01:42)
- Thu: *"900 mấy tin nhắn / Thì mình cũng không dám đọc / Tại vì / Mở ra / Mình cũng chả hiểu gì"* (05:14–05:18)

**Ẩn số buổi thử muốn trả lời:** khi có một lớp lọc hoặc tóm tắt, user có **tin kết quả mà không kéo lên đọc lại toàn bộ** không? Họ có **phát hiện được** khi kết quả sai hoặc thiếu không?

**Chưa chứng minh và hôm nay cũng không chứng minh được:** ngày 17 chưa chứng minh được rằng việc bỏ sót có hậu quả là do tin bị lẫn trong chat. Pain A vẫn đang "chưa rõ".

## 3. Three Solution Options

Ba option dùng chung một phần cố định:

- **Người dùng:** "Minh", Nhóm 2.
- **Tình huống:** 11:25, hộp thư có 47 tin chưa đọc ở 3 nhóm: nhóm lớp (41), Gia đình (3), Phòng trọ 12 (3).
- **Nhiệm vụ:** tìm và lưu mọi việc của mình vào "Việc của tôi".
- **Dữ liệu mẫu:** cùng một bộ fixture hư cấu.

Chi tiết từng option ở [three-option-design-sheet.md](three-option-design-sheet.md).

| Option | Cơ chế | Mức tự trị của AI | Prototype |
|---|---|---|---|
| **A: Bộ lọc do user điều khiển** (Parking Lot #5) | User bật bộ lọc theo quy tắc cố định (nhắc tới tôi, từ lab coach, có giờ / hạn), tự đọc tin khớp rồi tự viết việc. Không có AI | Thấp: User-Led / No-Inference | [Option A](https://nguyen-huy-hoang-1708.github.io/K5-Track1-Day19-AnhHoang/prototype/option-a.html) |
| **B: Bản tóm tắt nháp** (Parking Lot #1) | User bấm "Tóm tắt". AI soạn nháp danh sách việc kèm độ chắc và link nguồn. User sửa, tick, bỏ tick, rồi Lưu | Trung bình: Co-creation | [Option B](https://nguyen-huy-hoang-1708.github.io/K5-Track1-Day19-AnhHoang/prototype/option-b.html) |
| **C: Trợ lý tự phát hiện và đề xuất** (Parking Lot #2) | AI tự đọc khi mở nhóm, đánh dấu ★ các tin liên quan, đề xuất thêm việc kèm giờ nhắc. User Duyệt, Bỏ qua hoặc Hoàn tác. AI không tự trả lời thay user | Cao: AI-initiated with review | [Option C](https://nguyen-huy-hoang-1708.github.io/K5-Track1-Day19-AnhHoang/prototype/option-c.html) |

Link chạy cả 3 option theo thứ tự luân phiên: [prototype-link.md](prototype-link.md).

## 4. Đóng góp của từng thành viên

> Mỗi người **tự viết** đoạn của mình. Đề cấm dùng AI viết thay phần này. Mỗi đoạn nêu:
> - option mình phụ trách;
> - phần mình đóng góp vào Human–AI Decision Table;
> - việc mình hỗ trợ đồng đội;
> - phiên thử mình điều phối.

**Nguyễn Huy Hoàng — 2A202603366**

- **Option phụ trách:** Option A — Lọc & lưu việc thủ công không dùng AI (prototype/option-a.html), dựng theo chuẩn giao diện chung 70/30 dùng cho cả 3 nhóm chat (K5 · Track 1 – Cả lớp, Gia đình, Phòng trọ 12), làm mốc đối chứng (baseline) cho hai phương án dùng AI.

- **Đóng góp vào Human–AI Decision Table:** cột Option A trong three-option-design-sheet.md (baseline người dùng tự kiểm soát hoàn toàn: Expectation rõ ràng không có AI can thiệp, Agency 100% do người dùng chủ động lọc và lưu việc từ tin gốc, Evidence gắn trực tiếp với nguyên văn tin nhắn, Control & Recovery qua bộ lọc nhanh và bảng "Lưu thành việc" cho phép chỉnh hạn linh hoạt).

- **Hỗ trợ đồng đội:** phối hợp đồng bộ dữ liệu mẫu 3 nhóm chat, giao thức chuyển trang #k5= và kiểm tra khớp với trang của Đức (C) và Trung (B) để cả nhóm chạy thử nghiệm liền mạch 3 phương án.

- **Phiên thử đã điều phối:** phiên Người thử 1 với Nguyễn Việt Hưng tại lớp, thứ tự A → B → C, ghi nhận hành vi từ video màn hình và phỏng vấn so sánh vào prototype-feedback-2A202603366.md (phát hiện Hưng chọn C vì tiện nhưng lại bỏ sót 2 việc G3, G4 và không nhận ra, trong khi B đạt đủ 7/7).

**Trương Anh Đức — 2A202604096**

- **Option phụ trách:** Option C — *Trợ lý tự phát hiện và đề xuất* ([prototype/option-c.html](prototype/option-c.html)). Trợ lý tự đọc tin chưa đọc khi mở nhóm, đánh ★ dưới tin có việc, mình Duyệt / Bỏ qua từng mục hoặc duyệt cả nhóm, chọn giờ nhắc, tự gõ trả lời; chạy được ở cả 3 nhóm chat.
- **Đóng góp vào Human–AI Decision Table:** cột Option C trong [three-option-design-sheet.md](three-option-design-sheet.md). *Expectation:* đầu thẻ nói rõ trợ lý đã đọc bao nhiêu tin và không tự trả lời hay gửi tin thay mình. *Agency:* Act = đánh dấu và đề xuất; Ask = mình duyệt từng mục; Don't Act = không tự trả lời mẹ / Khánh, không tự chuyển tiền phòng. *Evidence:* ★ ngay dưới tin gốc, link Nguồn, độ chắc. *Control & Recovery:* nút Tắt trợ lý, Hoàn tác từng mục, đổi giờ nhắc hoặc "Không nhắc".
- **Hỗ trợ đồng đội:** mở rộng dữ liệu mẫu từ 1 thành 3 nhóm chat khác bối cảnh (Lớp, Gia đình, Phòng trọ 12), thêm G6, G7, D2 vào đáp án và i7, i8 vào canned output; viết [prototype/yeu-cau-format-option.md](prototype/yeu-cau-format-option.md) (phần giao diện chung, dữ liệu chung, giao thức chuyển trang `#k5=`, lệnh đối chiếu dữ liệu) để Hoàng và Trung dựng A, B cùng format; viết [kich-ban-test.md](kich-ban-test.md) cho 3 người điều phối.
- **Phiên thử đã điều phối:** phiên Người thử 3 với **Đặng Minh Thu**, thứ tự `C → A → B`, ghi ở [prototype-feedback-2A202604096.md](prototype-feedback-2A202604096.md). Thu chọn B; ở C (phương án của mình) Thu hỏi 4 lần vì chưa hiểu Duyệt / Tự trả lời / Bỏ qua và không mở 2 nhóm phụ. Đây là bằng chứng ngược với kỳ vọng của mình về C.

**Nguyễn Hoàng Trung — 2A202603826**

- **Option phụ trách:** Option B — *Bản tóm tắt nháp (Co-creation, mức tự trị trung bình)* ([prototype/option-b.html](prototype/option-b.html)), dựng theo đúng quy ước 70/30 dùng chung với Option A và C, áp dụng cho cả 3 nhóm chat (Lớp 41 tin, Gia đình 3 tin, Phòng trọ 12 có 3 tin).
- **Đóng góp vào Human–AI Decision Table & Design Sheet:** hoàn thiện 4 trụ cột thiết kế và prototype annotation của Option B trong [three-option-design-sheet.md](three-option-design-sheet.md): làm rõ ranh giới *Expectation* (phạm vi đọc từng nhóm, không đọc file/ảnh/email), *Agency & Don't Act* (mục độ chắc Thấp mặc định không tick; AI không tự trả lời `i3`/`i7` và không tự chuyển tiền `i8`, chỉ cho phép lưu việc hoặc tự gõ qua nút *"↪ Tự trả lời"*), *Evidence* (badge độ chắc + lý do + link *"Nguồn ↗"* kèm nút *"↑ Về bản tóm tắt nháp"*), và *Control & Recovery* (*■ Dừng*, sửa chữ tại chỗ, xóa mục / Hoàn tác, đóng-mở lại không mất chỉnh sửa, khóa mục đã lưu tránh trùng).
- **Hỗ trợ đồng đội:** đồng bộ giao thức chuyển trang `#k5=` và đối chiếu kiểm tra khớp 100% cả 6 mảng dữ liệu chung (`MSGS`, `GD_MSGS`, `PT_MSGS`, `CHATS`, `TRUTH`, `ITEMS`) với trang của Hoàng (A) và Đức (C), cập nhật [prototype-link.md](prototype-link.md) để luồng luân phiên 3 phương án chạy thông suốt.
- **Phiên thử đã điều phối:** điều phối phiên Người thử 2 với **Nhài** theo thứ tự `B → C → A`, ghi nhận dữ kiện quan sát vào [prototype-feedback-2A202603826.md](prototype-feedback-2A202603826.md).

## 5. Dữ liệu kiểm thử & Bài học

> Điền **sau** 3 phiên test thật. Chỉ tóm từ các phiếu ghi, không thêm điều tester không nói hoặc không làm.

| Phiên | Người điều phối | Tester (đã phỏng vấn ngày 17) | Thứ tự | Phiếu ghi | Dữ kiện quan sát chính |
|---|---|---|---|---|---|
| 1 | Nguyễn Huy Hoàng | Nguyễn Việt Hưng | A → B → C | [prototype-feedback-2A202603366.md](prototype-feedback-2A202603366.md) | Chọn C vì "tiện", nhưng C là lượt xử lý ít mục nhất (5/7, sót G3, G4 mà không nhận ra). Kết quả: A 6/7 (≈ 3 phút, không dùng bộ lọc ở nhóm lớp), B 7/7 (≈ 40 giây), C 5/7 (≈ 45 giây). Không mở Nguồn ở B và C |
| 2 | Nguyễn Hoàng Trung | Nhài | B → C → A | [prototype-feedback-2A202603826.md](prototype-feedback-2A202603826.md) | B: 3/7 (lưu G1, G2, G5; tự bỏ tick G3, G4; 0 lần mở Nguồn). C: 3/7 (duyệt G1, G2, G4; bỏ qua G3, sót G5; 0 lần mở Nguồn; hỏi điểm khác giữa B & C). A: mở đủ 3 nhóm, bật đủ 4 bộ lọc ra 8/41 tin nhưng lưu 0/7. Không lưu nhầm D1/D2. Chọn **"B hoặc C"** vì thấy B và C giống nhau, không chọn A vì sợ sót tin bạn nhắc không tag; nói *"hoàn toàn tin tưởng AI"* ở khâu tóm tắt/trích xuất. |
| 3 | Trương Anh Đức | Đặng Minh Thu | C → A → B | [prototype-feedback-2A202604096.md](prototype-feedback-2A202604096.md) | Chọn B. Chưa hiểu Duyệt / Tự trả lời / Bỏ qua (dừng chuột, cau mày); ở C hạn chỉ chọn cố định, B sửa được hạn và tên task; hỏi AI có hiểu "ngày mai, ngày kia" không |

**Bảng tổng hợp 3 phiên:** chép từ [group-feedback-synthesis.md](group-feedback-synthesis.md).

| Nội dung | Hưng | Nhài | Thu | Pattern / đối lập |
|---|---|---|---|---|
| First Action | A: mở nhóm lớp rồi cuộn đọc tay, không bật bộ lọc | B: mở nhóm lớp (41 tin), lướt nhanh cuối chat rồi bấm *"✨ Tóm tắt"* (*"em lười đọc"*) | B/C: đọc hội thoại trước rồi mới để ý nút AI tóm tắt; A: để ý tag trước | **3/3** đều lướt/đọc hội thoại trước rồi mới dùng công cụ lọc hoặc AI |
| Major Breakdown | C: không duyệt đề xuất G3, G4 mà không nhận ra (*"chưa có vấn đề gì lắm"*) | Không phân biệt được B vs C (hỏi *"điểm khác nhau là gì?"*); bỏ quên Gia đình / Phòng trọ ở B & C; 0 lần mở Nguồn → sót G3; ở A lọc ra 8 tin nhưng lưu 0/7 | Chưa hiểu Duyệt / Tự trả lời / Bỏ qua (hỏi 4 lần ở C); lúc đầu chưa thấy *"Việc của tôi"*; riêng C không mở 2 nhóm phụ | **C gây nhiều trục trặc nhất (3/3)**; **2/3** (Hưng, Nhài) không mở Nguồn → sót việc thật; bộ lọc cố định của **A** ra 0 tin ở nhóm ngoài lớp |
| Control Taken | A: tự đổi hạn (gõ `"10g30"`); C: *"Tự trả lời"* mẹ (G6); B: giữ không tick D1 | B: bỏ tick (`i5`, `i4`) trước khi Lưu (không sửa chữ). C: Duyệt từng mục + Bỏ qua (`i5`, `i6`) + Duyệt mục Cao. A: bật cả 4 bộ lọc | C: hạn chỉ chọn cố định; B: sửa được hạn và tên task trong *"Việc của tôi"* | Hưng & Nhài ít sửa tay, còn Thu coi trọng quyền tự chỉnh hạn/tên việc ở **B**. Cả 3 đều tránh được D1/D2 |
| Selected Option | C | B hoặc C *(không chọn A)* | B | **0/3 chọn A thuần túy; 3/3 nghiêng về B/C**; B cho kết quả ổn định nhất (Hưng 7/7, Thu 7/7 & 0 hỏi) |
| Key Trade-off | Giao AI phân loại & gợi ý giờ nhắc, mình *"chỉ cần lướt thêm 1 lần nữa"* | Giao AI tóm tắt/đề xuất để tránh sót tin không tag như A; tin AI hoàn toàn ở khâu trích xuất | Chọn B vì sửa được hạn/tên việc; muốn thêm tag của A nhưng phải hợp từng đoạn hội thoại | Đánh đổi giữa **tốc độ/nhắc giờ (C)** và **quyền sửa + ít hiểu nhầm (B)** |

- **Next Change (duy nhất):** Chọn **Option B** (user chủ động bấm Tóm tắt, sửa được tên việc và hạn tự do) làm nền tảng duy nhất, và bổ sung **trích đoạn ngắn của tin gốc kèm chỉ báo mục chưa xử lý / nhóm chưa đọc khác ngay trên thẻ bản nháp** để giảm bỏ sót mà không buộc user bấm link *"Nguồn ↗"*. *(Bản tổng hợp từ 3 phiếu — cả nhóm rà lại khi chốt nộp.)*
- **Dữ kiện dẫn tới quyết định:** Hưng đạt 7/7 ở B (~40s) nhưng chỉ 5/7 ở C (sót G3, G4 không nhận ra, 0 lần mở Nguồn — `prototype-feedback-2A202603366.md`); Nhài không phân biệt được B vs C, 0 lần mở Nguồn và bỏ quên 2 nhóm phụ ở B/C (`prototype-feedback-2A202603826.md`); Thu chọn B (7/7, 0 hỏi) vì sửa được tên việc & hạn, còn ở C hỏi 4 lần và không mở 2 nhóm phụ (`prototype-feedback-2A202604096.md`).
- **Still Unproven:** AI thật có hiểu đúng hạn tương đối (*"ngày mai", "ngày kia"*) trên nhóm chat hàng trăm tin thực tế không; đặt sẵn trích đoạn tin gốc trên thẻ có đủ khiến user (vốn tin AI như Hưng, Nhài) phát hiện lỗi khi có hậu quả thật không; và ảnh hưởng của hiệu ứng thứ tự thử trên cỡ mẫu 3 người.

## 6. AI Support Log

Chi tiết ở [ai-support-log.md](ai-support-log.md).

**Nguyễn Huy Hoàng dùng Claude (Anthropic) để:**

- nháp Hypothesis Problem;
- nháp bảng 3 option và Decision Table;
- sinh 41 tin nhắn hư cấu và kết quả AI dựng sẵn (canned output);
- viết mã prototype HTML;
- soạn kịch bản test;
- dựng khung trống cho các phiếu ghi;
- xem lại video phiên thử với Hưng (bóc băng, đọc khung hình) và điền phần quan sát trong phiếu ghi của Hoàng.

**AI không viết:** Next Change, phần đóng góp cá nhân. AI không bịa quan sát hay quote: mọi quan sát và quote đều lấy từ video, có mốc thời gian.

**Phần nhóm đã tự sửa hoặc bác bỏ:**

- **Hoàng:**
  - Tự dựng trang `prototype/option-a.html` làm baseline thủ công không dùng AI, lược bỏ các nút hỗ trợ AI để giữ đúng vai trò đối chứng với B và C, đồng thời đối chiếu lại toàn bộ dữ liệu mẫu 3 nhóm chat và giao thức chuyển trang `#k5=` với trang của Đức và Trung.
  - Tự xem lại toàn bộ video màn hình `videotest.mp4` để đếm tay số mục xử lý được (G1–G7), ước lượng thời gian từng lượt và sửa lại các lỗi nhận dạng trong bản bóc băng tự động từ `videohoi.mp4` trước khi đưa vào quote.
  - Không dùng nguyên bản nháp diễn giải của AI mà tự đối chiếu hành vi thực tế của Hưng (chọn C vì tiện nhưng bỏ sót G3, G4 và không nhận ra) để tự quyết định hướng sửa đổi trong phần *DECIDED — Next Change*.
- **Đức:**
  - Bác bỏ cách để cả 3 option chung một file `index.html` mà AI dựng ban đầu: tách C thành trang riêng, sau đó xóa hẳn `index.html` để mỗi người tự dựng trang của mình.
  - Bác bỏ hộp thư nhiều nhóm trùng bối cảnh: chỉ giữ 3 nhóm khác nhau (Lớp, Gia đình, Phòng trọ 12).
  - Tự quyết thêm tin chưa đọc có việc thật vào 2 nhóm phụ, để kiểm tra tester có tự mở nhóm khác không.
  - Tự điền số liệu phiên Thu (G1–G7, số lần hỏi, câu trả lời Relevant Context Question); AI không điền các ô này.
- ‹Hoàng, Trung bổ sung›

**Đức và Trung:**
- **Trương Anh Đức:** dùng Claude (Anthropic) để hoàn thiện và tách Option C thành trang độc lập, bổ sung 2 nhóm chat (Gia đình, Phòng trọ 12), viết quy ước format chung, kịch bản test chép quan sát phiên Thu vào phiếu/synthesis.
- **Nguyễn Hoàng Trung:** dùng Antigravity / Gemini (Google) để dựng lại `prototype/option-b.html` theo format 70/30 chung, cập nhật mục Option B trong `three-option-design-sheet.md` và `prototype-link.md`, soạn kịch bản điều phối thứ tự `B → C → A`, bóc tách lời nói/thao tác từ video phỏng vấn thật `Interview_Nhai.MOV` vào phiếu feedback và xử lý gộp bảng tổng hợp sau khi merge (chi tiết dòng #10–#11 trong [ai-support-log.md](ai-support-log.md)). Trung trực tiếp rà soát lại đối chiếu với video gốc.
