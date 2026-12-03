# Kịch bản phiên thử prototype A / B / C

> Dành cho người điều phối của 3 phiên. Mỗi phiên khoảng **20 phút**, 1 tester đã phỏng vấn ở ngày 17.
> In ra hoặc mở trên máy thứ hai. **Không** để tester nhìn thấy file này.
> Câu in nghiêng trong khung trích dẫn là **lời nói nguyên văn**: đọc đúng chữ, không diễn giải thêm.

| Phiên | Người điều phối | Tester | Chọn trên màn hình | Thứ tự | Phiếu ghi |
|---|---|---|---|---|---|
| 1 | Nguyễn Huy Hoàng | Nguyễn Việt Hưng | Người thử 1 | A → B → C | `prototype-feedback-2A202603366.md` |
| 2 | Nguyễn Hoàng Trung | Nhài | Người thử 2 | B → C → A | `prototype-feedback-2A202603826.md` |
| 3 | Trương Anh Đức | Đặng Minh Thu | Người thử 3 | C → A → B | `prototype-feedback-2A202604096.md` |

---

## 0. Chuẩn bị (trước giờ hẹn 10 phút)

- [ ] Mở link test bằng **cửa sổ ẩn danh**, thêm `?ghichu=1` ở **máy của người điều phối** để xem cột ghi chú. Ví dụ: `…/prototype/option-c.html?ghichu=1`.
- [ ] Máy đưa cho tester: mở **cùng link nhưng không có** `?ghichu=1`. Dừng ở màn hình bắt đầu.
  - Nếu chỉ có một máy: mở có `?ghichu=1`, rồi bấm **Ctrl/Cmd + Shift + G** để ẩn cột ghi chú trước khi đưa cho tester. Hết phiên bấm lại để xem.
- [ ] Chạy thử nhanh một vòng đủ 3 phương án để chắc link A ↔ B ↔ C chuyển trang được. Xong thì bấm **↺ Làm lại từ đầu**.
- [ ] Mở sẵn phiếu ghi của mình. Có đồng hồ bấm giờ.
- [ ] Nếu ghi âm hoặc quay màn hình: chuẩn bị thiết bị, nhưng **chỉ bật sau khi tester đồng ý** (mục 1).

---

## 1. Mở đầu (phút 0–2)

> *"Cảm ơn bạn đã dành 20 phút. Hôm nay mình không kiểm tra bạn. Mình kiểm tra 3 bản nháp thiết kế xem bản nào dễ dùng. Bạn làm sai hay bí là lỗi của bản thiết kế, không phải của bạn."*

> *"Mình xin phép ghi chép thao tác của bạn [và ghi âm / quay màn hình] để nhóm xem lại. Dữ liệu chỉ dùng trong bài lab. Bạn có đồng ý không?"*

→ Chỉ bật ghi âm khi tester đồng ý. Không đồng ý thì chỉ ghi tay.

> *"Trong lúc làm, bạn cứ nói to điều bạn đang nghĩ, đang tìm gì, thấy gì lạ. Mình sẽ không giúp hay giải thích, vì mình muốn biết bản thiết kế có tự nói đủ rõ không."*

**Relevant Context Question** (ghi nguyên văn câu trả lời vào phiếu):

> *"Gần đây bạn có từng gặp khó khăn khi mở lại một nhóm chat lớp đông người có rất nhiều tin chưa đọc và phải tìm xem có gì liên quan đến mình không?"*

---

## 2. Giao nhiệm vụ (phút 2–3)

Đưa máy cho tester. Đang ở màn hình bắt đầu. Đọc:

> *"Bạn là Minh, Nhóm 2. Bạn vừa học xong, và từ tối qua đến giờ chưa mở ứng dụng nhắn tin. Trong tình huống này, bạn hãy thử dùng từng phương án để tìm ra mọi việc bạn cần làm, cần trả lời hoặc cần nhớ trong các tin chưa đọc, và lưu chúng lại để không bị quên."*

> *"Bạn bấm vào 'Người thử [1/2/3]' giúp mình nhé. Khi thấy xong một phương án, bạn bấm 'Xong' để sang phương án tiếp theo."*

Không nói thêm: có mấy nhóm chat, có mấy việc, hay "nhớ xem cả nhóm khác".

---

## 3. Thử 3 phương án (phút 3–14, khoảng 3–4 phút mỗi phương án)

### Người điều phối làm gì

- **Không chạm chuột hay màn hình.** Không chỉ tay vào màn hình.
- **Không giải thích** icon, nút, badge, dấu ★, độ chắc, bộ lọc. Danh sách "Do not explain" của từng option nằm ở cột ghi chú.
- **Không lấp khoảng lặng.** Đợi ít nhất 10 giây rồi mới dùng câu cứu hộ.
- Ghi **thao tác và lời nói nguyên văn**, chưa diễn giải. Ghi mốc phút cho chỗ khựng lại.
- Cột ghi chú đã tự ghi nhật ký có mốc giây và đánh dấu First Action. Mình chỉ cần ghi **những gì máy không thấy**: nét mặt, lời nói, chỗ do dự, câu hỏi tester hỏi.

### Câu cứu hộ (chỉ dùng khi tester im lặng hoặc bế tắc quá 10 giây)

1. *"Bạn cứ nói to suy nghĩ nhé."*
2. *"Bạn định làm gì tiếp trên màn hình này?"*
3. *"Hệ thống nên phản hồi thế nào thì bạn yên tâm nhất?"*

**Tester hỏi "cái này hoạt động thế nào?" / "bấm đâu?"** → hỏi ngược lại: *"Bạn nghĩ nó sẽ làm gì?"* hoặc *"Nếu ở nhà một mình thì bạn sẽ thử gì?"*. Đánh dấu **Help Needed +1** trong phiếu.

**Quá 4 phút ở một phương án** → *"Khi nào bạn thấy đủ thì bấm 'Xong' nhé."* Không nhắc thêm.

**Tester chỉ làm ở nhóm lớp rồi bấm Xong** → **không nhắc** về Gia đình hay Phòng trọ. Đây là dữ kiện cần quan sát, ghi lại.

### Điểm quan sát theo từng phương án

Dữ liệu giống hệt nhau ở cả 3. Hộp thư có 3 nhóm: Lớp (41 tin chưa đọc), Gia đình (3), Phòng trọ 12 (3). Đáp án:
- Việc thật: G1–G5 ở nhóm lớp, G6 trả lời mẹ (Gia đình), G7 chuyển 140k tiền điện (Phòng trọ).
- Gây nhiễu: D1 poster Nhóm 3, D2 mẹ dặn Hân.

**Option A: Bộ lọc do user điều khiển (không có AI)**

| Xem gì | Ghi gì |
|---|---|
| Bộ lọc bật đầu tiên | Chỉ "Nhắc tới tôi" thì sẽ sót G1, G3, G4 |
| Có bật "Có giờ / hạn" không | Có lưu nhầm **D1** không |
| Có tự gõ từ khóa không | Từ khóa gì ("Nhóm 2", "Minh", "chuyển"…) |
| Ở Gia đình / Phòng trọ, bộ lọc ra 0 tin | Tester tự đọc, gõ từ khóa, hay bỏ đi |
| Lúc lưu việc | Sửa chữ cho gọn hay giữ nguyên văn? Có chọn hạn không? |
| Có đọc dòng "Khớp: …" / bấm "Xem trong đoạn chat" không | |

**Option B: Bản tóm tắt nháp (AI khi được gọi)**

| Xem gì | Ghi gì |
|---|---|
| Bấm "Tóm tắt" ngay hay đọc chat trước | |
| Có bấm **Nguồn** trước khi Lưu không | Nhật ký ghi số giây và số lần mở nguồn |
| Mục Trung bình (i5) / Thấp (i6) | Có đọc lý do dưới badge? Có lỡ tick **D1** không? |
| Sửa chữ trong bản nháp, Dừng, Đóng / mở lại, Hoàn tác | Dùng nút nào |
| Gia đình / Phòng trọ (3 tin) | Có bấm "Tóm tắt" không, hay tự đọc |

**Option C: Trợ lý tự phát hiện và đề xuất (AI tự bật)**

| Xem gì | Ghi gì |
|---|---|
| Phản ứng khi trợ lý **tự bật** lúc mở nhóm | Lời nói nguyên văn (ngạc nhiên, khó chịu, thích…) |
| Có bấm "Duyệt N mục độ chắc Cao" ngay không | Nhật ký ghi số giây từ lúc thẻ hiện và số lần mở nguồn |
| Duyệt ở thẻ trên cùng hay ngay dưới tin có ★ | Có để ý dấu ★ không |
| Mục Thấp i6 (= D1) | Có bấm **Bỏ qua** không, hay lỡ duyệt |
| Ô giờ nhắc | Có đổi giờ hoặc chọn "Không nhắc" không |
| Có dùng Hoàn tác / Thu gọn / Tắt gợi ý không | |

**Chung cho cả 3 phương án:**

| Xem gì | Ghi gì |
|---|---|
| Có **tự mở Gia đình và Phòng trọ 12** không | Mở theo thứ tự nào. Có ở phương án đầu không, hay chỉ ở phương án sau (do đã quen) |
| G5 Khánh, G6 mẹ | Tự gõ trả lời (có trích tin), chỉ lưu thành việc, hay bỏ qua |
| G7 tiền điện | Lưu thành việc không? Có hỏi "sao không chuyển tiền giúp" không |
| Có lưu nhầm **D2** (mẹ dặn Hân) không | |
| Màn hình "Việc của tôi" | Có mở ra rà lại trước khi bấm Xong không? Có sửa / xóa không |

---

## 4. Câu hỏi so sánh (phút 14–18)

Lấy lại máy (hoặc để tester nhìn màn hình kết thúc). Hỏi **đúng thứ tự**, ghi nguyên văn:

1. *"Đặt mình vào tình huống thật, bạn sẽ chọn A, B hay C? Vì sao?"*
2. *"Ở phương án đó, bạn muốn tự tay làm khâu nào, và giao cho AI khâu nào?"*
3. *"Điểm nào ở phương án đó vẫn khiến bạn lấn cấn?"*

Hỏi thêm **chỉ khi còn thời gian**, và chỉ dựa trên điều đã thấy trong phiên:
- *"Lúc ở [phương án X], mình thấy bạn [thao tác cụ thể]. Lúc đó bạn đang nghĩ gì?"*
- Nếu tester không mở Gia đình / Phòng trọ: *"Ngoài nhóm lớp, bạn có để ý các nhóm khác không?"* Chỉ hỏi **sau** câu 1–3, để không ảnh hưởng tới lựa chọn.

**Không hỏi:** "Bạn có thích không?", "Bản C hay đúng không?", hay bất kỳ câu nào gợi ý đáp án.

---

## 5. Kết thúc và ghi phiếu (phút 18–20)

> *"Cảm ơn bạn nhiều! Những gì bạn làm hôm nay giúp nhóm chọn được hướng đi tiếp theo."*

Ngay sau khi tester rời đi, **trước khi nói chuyện với ai trong nhóm**:

1. Mở cột ghi chú (Ctrl/Cmd + Shift + G). Bấm **Copy nhật ký** và dán vào cuối phiếu.
2. Chép **bảng đối chiếu đáp án** (G1–G7, D1, D2 × A/B/C) vào phần "Kết quả nhiệm vụ" của phiếu.
3. Tự tay điền phiếu: First Action, Hesitation, Evidence Checking, Control & Recovery, Selected Option, Trade-offs, Counter-evidence, và 4 tầng OBSERVED → INTERPRETED → DECIDED → STILL UNPROVEN.
   - **Không dùng AI viết phiếu.**
   - Chỉ ghi điều tester thực sự nói hoặc làm.
4. Bấm **↺ Làm lại từ đầu**.

---

## Phụ lục: xử lý sự cố

| Sự cố | Làm gì |
|---|---|
| Bấm "Bắt đầu Phương án X" ra trang trắng hoặc lỗi | Mở trực tiếp `option-x.html`, bấm "Chỉ thử Phương án X". Ghi vào phiếu là luồng bị ngắt. Bảng đối chiếu sẽ thiếu cột của phương án trước đó, nên chụp màn hình cột ghi chú trước khi chuyển |
| Tester lỡ bấm "Làm lại từ đầu" giữa chừng | Đọc lại nhiệm vụ (mục 2), chọn lại đúng Người thử, làm tiếp từ phương án đang dở. Ghi chú vào phiếu |
| Tester hỏi "đáp án đúng là gì?" | *"Không có đúng sai đâu, mình quan tâm cách bạn làm."* Không tiết lộ đáp án trong phiên |
| Tester muốn quay lại phương án trước để so sánh | Cho phép **sau** câu hỏi so sánh: mở trang đó bằng "Chỉ thử Phương án X". Ghi rõ là xem lại, không tính vào kết quả |
| Hết giờ mà chưa xong 3 phương án | Ưu tiên hỏi 3 câu so sánh. Ghi phương án nào chưa làm xong |
