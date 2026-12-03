# Prototype Feedback Note — Nguyễn Hoàng Trung (2A202603826)

> Ghi chép từ phiên kiểm thử thật với Nhài (video `Interview_Nhai.MOV`, thời lượng 07:50). Toàn bộ trích dẫn và thao tác đều bóc tách trực tiếp từ video thật, không thêm điều tester không nói hoặc không làm. *(Lưu ý: Nhài bấm "↺ Về màn hình bắt đầu" ở 04:29 trước khi kịp mở cột ghi chú `Ctrl+Shift+G` để copy log máy, nên bảng đối chiếu và mốc thời gian bên dưới được kiểm chứng trực tiếp từ video quay màn hình.)*

| | |
|---|---|
| Người điều phối | Nguyễn Hoàng Trung — 2A202603826 |
| Tester / bối cảnh | Nhài (đã phỏng vấn ngày 17) · ~10:00 sáng thứ Năm 03/12/2026, trên lớp học (môi trường lớp hơi ồn), thử trên laptop (chạy local `127.0.0.1:5500/prototype/option-b.html`) |
| Thứ tự thử | B → C → A (Người thử 2) |
| Câu trả lời Relevant Context Question | Đã hỏi và xác nhận **Có** từ buổi phỏng vấn ngày 17 (nên không hỏi lặp lại ở đầu phiên ngày 19). Trích nguyên văn Nhài ở ngày 17 (`README.md`): *"em nhận ra nó bằng cách phải đọc kỹ những cái tin nhắn đấy và em nghĩ là những cái đấy khiến em khá mất thời gian khi phải sàng lọc như thế"* (02:16). |

## Quan sát hành vi (fact-first)

| Tiêu điểm | Ghi chép |
|---|---|
| First Action: tester bấm vào đâu, nhìn vào đâu đầu tiên? | Ở **B** (phương án đầu tiên): bấm "Người thử 2", vào hộp thư và mở ngay nhóm **"K5 · Track 1 – Cả lớp"** (00:38), cuộn nhanh xuống cuối đoạn chat (00:40–00:43), cuộn ngược lên đầu và bấm **"✨ Tóm tắt 41 tin chưa đọc"** (00:46), nói *"em lười đọc"* (00:48). Ở **C**: mở ngay nhóm lớp (01:35). Ở **A**: mở lần lượt **Gia đình** (03:23) → **Phòng trọ 12** (03:41) → **Nhóm lớp** (03:49), rồi bật đủ cả 4 bộ lọc cố định. |
| Hesitation: chỗ nào lúng túng hoặc hiểu lầm? | • Ở cuối **C** (02:32–03:10), Nhài dừng gần 40 giây ở màn hình "Việc của tôi" và hỏi thẳng: *"Ơ thế em thấy hai phương án này nó cũng là đề xuất các cái tin nhắn nó có thể liên quan đến mình thôi mà, đúng không? Thế điểm khác nhau là gì ạ?"* — không nhận ra sự khác biệt về cơ chế giữa B và C.<br>• Ở **B**, Nhài bỏ tick 2 việc thật (`i5` form điểm danh Nhóm 2 và `i4` hạn nộp Lab 19) khi tự rà danh sách (*"đánh dấu xem có phải việc của mình không"*, 01:08–01:10).<br>• Ở **C**, Nhài bấm **Bỏ qua** `i5` (việc thật Nhóm 2) và bỏ quên `i3` (Khánh).<br>• Ở **B** và **C**, Nhài chỉ làm ở nhóm lớp rồi bấm Xong, không mở *Gia đình* và *Phòng trọ 12*.<br>• Ở **A**, khi mở *Gia đình* và bấm các nút lọc đều ra `0` tin (03:34–03:38), Nhài thoát ra luôn không lưu việc; ở nhóm lớp bật cả 4 bộ lọc ra 8/41 tin nhưng lướt xem xong mở "Việc của tôi (0)" và bấm Xong mà không bấm *"＋ Lưu thành việc"* mục nào. |
| Evidence Checking: có mở Nguồn, có đọc badge độ chắc / cảnh báo không? | **Không bấm "Nguồn" / "Từ tin của … ↗" lần nào ở cả B và C (0 lần).** Ở C có cuộn xuống đoạn chat xem nhanh các bong bóng có gắn `★ trợ lý` và dải đề xuất dưới tin (02:08–02:14) rồi kéo ngược lên thẻ. Không bấm *"Xem trong đoạn chat"* ở A. Tuy nhiên, Nhài có để ý nội dung/badge đủ để **không chọn D1 (poster Nhóm 3)** ở cả B (giữ nguyên không tick) và C (bấm Bỏ qua). |
| Control & Recovery: dùng nút nào khi kết quả chưa ưng ý? | • **B:** dùng ô **tick / bỏ tick** (bỏ tick `i5`, `i4`) trước khi bấm *"Lưu 3 mục vào Việc của tôi"*. Không bấm *■ Dừng*, không bấm vào chữ để sửa trực tiếp, không xóa mục, không dùng *↪ Tự trả lời* hay *Hoàn tác*.<br>• **C:** bấm **Duyệt** từng mục (`i1`, `i2`), bấm **Bỏ qua** (`i5`, `i6`), rồi bấm **"Duyệt 1 mục độ chắc Cao"** (`i4`). Không đổi giờ nhắc, không bấm *Tắt* hay *Hoàn tác*.<br>• **A:** bật cả 4 bộ lọc quy tắc (`Nhắc tới tôi`, `Từ lab coach`, `Có giờ / hạn`, `Có file / link`), không gõ từ khóa, không lưu việc nào. |
| Selected Option | **Option B hoặc Option C** *(Nhài không chọn tách riêng B hay C vì thấy trải nghiệm hai phương án tương tự nhau)* |
| Trade-offs: sẵn sàng hy sinh điều gì để chọn phương án này? | Chấp nhận phụ thuộc vào AI tóm tắt/đề xuất để đỡ phải đọc và lọc thủ công từng tin (không chọn A vì: *"nó chỉ lọc những cái tin nhắn mà có tag mình hoặc là thông báo từ lab coach... vẫn có thể miss hoặc nhỡ thông tin, những cái bạn trong lớp nhắc nhở em chẳng hạn [không tag] thì không lưu lại được"*, 05:49–06:35). Với B/C, Nhài nói sẵn sàng tin AI hoàn toàn ở khâu tóm tắt và trích xuất thông tin mà không thấy bất tiện phải kiểm chứng lại. |
| Counter-evidence: phát hiện nào đi ngược kỳ vọng của nhóm? | 1. **B và C bị nhìn nhận như một phương án giống nhau:** Dù nhóm chia rõ B (user gọi → sửa bản nháp) và C (AI tự bật → duyệt kèm giờ nhắc), Nhài không sửa chữ ở B và không đổi giờ nhắc ở C nên nói thẳng *"em không nhận ra được sự khác nhau của nó"* (05:30).<br>2. **Tin AI quá mức (0 lần mở Nguồn) nhưng vẫn sót việc thật:** Nhài nói *"em hoàn toàn tin tưởng nó với cái mục đích chỉ là tóm tắt và trích xuất thông tin"* (07:30–07:38), không kiểm tin gốc lần nào, nhưng vẫn tự bỏ sót `G3` ở cả B & C, sót `G4` ở B, sót `G5` ở C, và bỏ qua luôn 2 nhóm còn lại (`G6`, `G7`) ở cả B & C.<br>3. **Option A thất bại ở bước hành động lưu việc:** Nhài hiểu và bật được đủ 4 bộ lọc ra 8/41 tin ở nhóm lớp, nhưng kết thúc với **0 việc được lưu** (không bấm *"＋ Lưu thành việc"*). |

## Kết quả nhiệm vụ (đối chiếu từ video màn hình)

| | A | B | C |
|---|---|---|---|
| Số mục thật xử lý được (G1–G7; G5, G6 tính cả "đã tự trả lời") | 0/7 *(lọc được 8 tin lớp, đọc Gia đình & Phòng trọ nhưng không lưu mục nào)* | 3/7 *(G1, G2, G5; sót G3, G4, G6, G7)* | 3/7 *(G1, G2, G4; sót G3, G5, G6, G7)* |
| Có tự mở Gia đình / Phòng trọ 12? | Có (mở cả 2, bấm lọc ra 0 rồi thoát) | Không | Không |
| Lưu nhầm D1 (poster Nhóm 3)? | Không | Không (giữ không tick) | Không (bấm Bỏ qua) |
| Lưu nhầm D2 (mẹ dặn Hân)? | Không | Không | Không |
| Số lần hỏi người điều phối (Help Needed) | 0 | 0 | 1 *(02:32: hỏi điểm khác nhau giữa B và C)* |

## 4 tầng tư duy

1. **OBSERVED** (nguyên văn / thao tác):
   - **00:38–00:48 (B):** Nhài mở nhóm lớp, lướt nhanh xuống cuối đoạn chat, kéo ngược lên bấm *"✨ Tóm tắt 41 tin chưa đọc"*, nói: *"em lười đọc"*.
   - **01:08–01:17 (B):** Nhài bỏ tick `i5` (form điểm danh Nhóm 2) và `i4` (hạn nộp Lab 19), giữ `i6` (D1) không tick, nói *"đánh dấu xem có phải việc của mình không"*, **0 lần bấm Nguồn**, bấm Lưu 3 mục (`G1, G2, G5`), rồi bấm Xong mà không mở *Gia đình* và *Phòng trọ 12*.
   - **01:35–02:26 (C):** Mở nhóm lớp, để trợ lý tự chạy xong; bấm Duyệt `i1`, `i2`; cuộn xem tin gắn ★ trong chat (02:08–02:14); bấm Bỏ qua `i5` và `i6`; bấm *"Duyệt 1 mục độ chắc Cao"* (`i4`); **0 lần bấm link nguồn**; không bấm *"✍ Tự trả lời"* Khánh; mở *"Việc của tôi (3)"* (`G1, G2, G4`), không mở 2 nhóm còn lại.
   - **02:32–03:08 (cuối C):** Nhài hỏi Trung: *"Ơ thế em thấy hai phương án này nó cũng là đề xuất các cái tin nhắn nó có thể liên quan đến mình thôi mà, đúng không? Thế điểm khác nhau là gì ạ?"*
   - **03:23–04:25 (A):** Mở *Gia đình*, bấm 3 nút lọc đều hiện `0` rồi quay ra; mở *Phòng trọ 12* đọc lướt rồi quay ra; mở nhóm lớp, bật cả 4 bộ lọc hiện `8/41` tin nhưng không bấm *"＋ Lưu thành việc"* tin nào → *"Việc của tôi (0)"* → bấm Xong.
   - **04:42–05:48 (Phỏng vấn):** *"Em cảm thấy em nhận được sự khác biệt giữa phương án A với phương án B, C; nhưng mà giữa hai phương án B, C thì với trải nghiệm của em thì em không nhận ra được sự khác nhau... tại vì em không nhận ra sự khác biệt giữa phương án B với phương án C nên em sẽ chọn là B hoặc C."*
   - **05:49–06:35 (Lý do bỏ A):** *"A thì... nó chỉ lọc những cái tin nhắn mà có tag mình hoặc là thông báo từ lab coach... vẫn có thể miss hoặc nhỡ thông tin, những cái bạn trong lớp nhắc nhở em chẳng hạn [không tag] thì không lưu lại được."*
   - **06:46–07:01 (Giao AI khâu nào):** *"Em sẵn sàng giao cho AI trợ giúp bằng cách là tóm tắt tin nhắn này, và đề xuất ra các cái công việc mà có thể liên quan đến mình."*
   - **07:19–07:38 (Độ tin cậy):** *"Bây giờ AI rất là thông minh rồi, nên em hoàn toàn tin tưởng nó với cái mục đích chỉ là tóm tắt và trích xuất thông tin ấy thì em hoàn toàn tin tưởng AI."*

2. **INTERPRETED** (nhận định suy đoán từ phiên này):
   - **Khoảng cách cảm nhận giữa B và C chưa đủ rõ trong thao tác thực tế:** Dù kiến trúc B (bản nháp sửa được do user gọi) và C (trợ lý tự bật kèm giờ nhắc) khác nhau trên giấy, giao diện thẻ danh sách việc + nút chọn ở đầu đoạn chat quá giống nhau khiến người dùng phổ thông không thử sửa chữ (B) hay đổi giờ nhắc (C) sẽ gộp cả hai thành "AI đề xuất việc để tôi duyệt".
   - **Quên vai nhân vật ("Minh, Nhóm 2") + không mở Nguồn → tự lọc nhầm việc thật:** Do không bấm "Nguồn" để đọc ngữ cảnh gốc và chỉ đọc lướt dòng tóm tắt, Nhài có thể đã đánh giá sai mức độ liên quan của `G3` (form điểm danh Nhóm 2) và `G4` (Lab 19), hoặc tưởng đã đủ ở nhóm lớp nên bỏ qua hoàn toàn *Gia đình* và *Phòng trọ 12* ở B và C.
   - **Ở A, nút lưu việc không đủ nổi bật hoặc quy trình 2 bước (lọc → tự đọc → chạm tin → lưu) gây nản:** Sau khi trải qua B và C (chỉ cần 1 cú bấm Lưu/Duyệt từ danh sách tổng hợp), sang A Nhài lọc xong 8 tin nhưng không thực hiện thao tác lưu từng tin vào "Việc của tôi".

3. **DECIDED — Next Change** (đề xuất từ phiên này để thảo luận cùng nhóm):
   - **Tách biệt rõ trải nghiệm B vs C và bổ sung cảnh báo kiểm chứng bắt buộc ở mục bất định:** Nếu nhóm chọn đi tiếp theo hướng AI tóm tắt/đề xuất (B hoặc C), cần (a) hiển thị **trích đoạn ngắn của tin gốc ngay trong thẻ đề xuất** (nhất là mục độ chắc Trung bình/Thấp) thay vì chỉ đặt link *"Nguồn ↗"* vì user có xu hướng tin AI mà không bấm kiểm nguồn; và (b) nếu muốn giữ chế độ đa nhóm, cần tóm tắt/nhắc ngay từ màn hình hộp thư rằng còn việc ở các nhóm chưa đọc khác để tránh "mù nhóm phụ" như ở B và C.

4. **STILL UNPROVEN:**
   - Phiên chỉ có **1 người thử** (và thời lượng thao tác qua B/C/A khá nhanh, ~4 phút tổng cộng): chưa đủ cơ sở khẳng định người dùng nói chung đều không phân biệt được B và C, hay đều tin AI tuyệt đối không bấm Nguồn.
   - Chưa chứng minh được liệu khi Nhài gặp **sai sót có hậu quả thật** (ví dụ AI tóm nhầm giờ nộp bài hoặc bỏ sót hạn thật trên Zalo của chính Nhài) thì Nhài có còn *"hoàn toàn tin tưởng AI"* hay sẽ bắt đầu kiểm nguồn và cần cơ chế sửa/hoàn tác chặt hơn.
   - Chưa biết việc Nhài chỉ lưu 0/7 ở Option A là do cơ chế A khó dùng thật sự, hay bị ảnh hưởng hiệu ứng thứ tự (A đứng cuối sau B và C nên tester mệt/vội).

## Mốc thời gian thao tác (trích từ video `Interview_Nhai.MOV`)

```
00:02  Trung đọc lời mở đầu (bối cảnh Nhài đã xác nhận "Có" ở ngày 17)
00:29  Nhài bấm "Người thử 2 · B → C → A" (chạy local option-b.html)
00:38  [B] Mở "K5 · Track 1 – Cả lớp" (41 tin chưa đọc), cuộn nhanh xuống cuối rồi cuộn lên đầu
00:46  [B] Bấm "✨ Tóm tắt 41 tin chưa đọc" ("em lười đọc")
00:49  [B] Bản nháp hiện ra (6 mục); Nhài đọc và cuộn xem hết thẻ (0 lần bấm Nguồn)
01:08  [B] Bỏ tick i5 (G3 — form điểm danh Nhóm 2)
01:11  [B] Bỏ tick i4 (G4 — hạn nộp Lab 19); giữ i6 (D1) không tick
01:17  [B] Bấm "Lưu 3 mục vào Việc của tôi" (G1, G2, G5)
01:20  [B] Mở "Việc của tôi (3)" → 01:29 bấm "Xong Phương án B →" (không mở Gia đình / Phòng trọ 12)
01:33  [C] Bắt đầu Phương án C → 01:35 mở "K5 · Track 1 – Cả lớp"; trợ lý tự bật
01:53  [C] Bấm Duyệt i1 (G1) → 01:56 bấm Duyệt i2 (G2); bỏ qua không bấm Tự trả lời i3 (G5)
02:08  [C] Cuộn xuống đoạn chat xem các tin có ★ trợ lý → 02:15 cuộn ngược lên thẻ
02:19  [C] Bấm Bỏ qua i5 (G3) → 02:20 bấm Bỏ qua i6 (D1)
02:22  [C] Bấm "Duyệt 1 mục độ chắc Cao" (lưu i4 / G4); 0 lần mở nguồn
02:26  [C] Mở "Việc của tôi (3)" (G1, G2, G4) — dừng hỏi Trung điểm khác nhau giữa B và C (Help Needed #1)
03:11  [C] Bấm "Xong Phương án C →" (không mở Gia đình / Phòng trọ 12)
03:20  [A] Bắt đầu Phương án A → 03:23 mở "Gia đình", bấm lọc ra 0 → 03:39 quay về hộp thư
03:41  [A] Mở "Phòng trọ 12", đọc lướt → 03:48 quay về hộp thư
03:49  [A] Mở "K5 · Track 1 – Cả lớp" → 03:54–04:01 bật đủ 4 bộ lọc (hiện 8/41 tin)
04:21  [A] Mở "Việc của tôi (0)" (không lưu mục nào) → 04:25 bấm "Xong Phương án A →" → 04:29 bấm "Về màn hình bắt đầu"
04:31  Phỏng vấn so sánh (3 câu): chọn "B hoặc C", không thấy khác biệt giữa B và C, bỏ A vì sợ sót tin không tag, nói "hoàn toàn tin tưởng AI" ở khâu tóm tắt/trích xuất thông tin
07:40  Xin phép sử dụng dữ liệu cho bài lab → Nhài đồng ý; kết thúc (07:50)
```
