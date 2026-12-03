# Prototype Feedback Note — Trương Anh Đức (2A202604096)

> Người điều phối **tự tay** điền ngay sau phiên thử (phút 18–20). **Không dùng AI để viết.** Chỉ ghi điều tester thực sự nói hoặc làm. Có thể dán nhật ký thao tác từ cột ghi chú điều phối (Ctrl/Cmd + Shift + G → "Copy nhật ký") vào cuối file.

| | |
|---|---|
| Người điều phối | Trương Anh Đức — 2A202604096 |
| Tester / bối cảnh | Đặng Minh Thu (đã phỏng vấn ngày 17) · ‹bối cảnh: thời gian, địa điểm, thiết bị› |
| Thứ tự thử | C → A → B (Người thử 3) |
| Câu trả lời Relevant Context Question | Mình có gặp và gặp thường xuyên luôn |

## Quan sát hành vi (fact-first)

| Tiêu điểm | Ghi chép |
|---|---|
| First Action: tester bấm vào đâu, nhìn vào đâu đầu tiên? | B và C: nhìn vào đoạn hội thoại trong các box trước, xong mới để ý đến việc AI tóm tắt, nút bấm AI tóm tắt. A: để ý đến các tag trước. |
| Hesitation: chỗ nào lúng túng hoặc hiểu lầm? | Dừng chuột, cau mày vì chưa hiểu thao tác Duyệt, Tự trả lời và Bỏ qua. Có nút "Việc của tôi", lúc đầu chưa biết nút đó ở đâu. Không hiểu sai hay nhầm lẫn A, B, C. |
| Evidence Checking: có mở Nguồn, có đọc badge độ chắc / cảnh báo không? | Có kiểm tra độ chắc chắn của các tóm tắt. Cố gắng bấm vào tất cả các nút của các tin tóm tắt. |
| Control & Recovery: dùng nút nào khi kết quả chưa ưng ý? | Khi check list "Việc của tôi": ở C có kiểm tra và nhận thấy thời gian đặt hạn chỉ được chọn cố định, không nhập liệu được; ở B đã có thao tác đó, và B còn đổi được tên các task trong list "Việc của tôi". |
| Selected Option | Option B |
| Trade-offs: sẵn sàng hy sinh điều gì để chọn phương án này? | Chọn B, muốn có thêm chức năng tag của phương án A, nhưng phải sửa là các tag phải phù hợp với mỗi đoạn hội thoại khác nhau. |
| Counter-evidence: phát hiện nào đi ngược kỳ vọng của nhóm? | C là phương án trợ lý tự đọc và tự đề xuất, nhưng lại là nơi Thu hỏi điều phối nhiều nhất (4 lần, so với A: 1, B: 0) và là phương án duy nhất Thu không tự mở Gia đình / Phòng trọ 12. Tự động hơn không làm Thu đỡ lúng túng hơn. ‹nháp AI — Đức rà lại, sửa hoặc xóa› |

## Kết quả nhiệm vụ (từ bảng đối chiếu đáp án)

| | A | B | C |
|---|---|---|---|
| Số mục thật xử lý được (G1–G7; G5, G6 tính cả "đã tự trả lời") | 7/7 | 7/7 | 7/7 |
| Có tự mở Gia đình / Phòng trọ 12? | Có | Có | Không |
| Lưu nhầm D1 (poster Nhóm 3)? | Không | Không | Không |
| Lưu nhầm D2 (mẹ dặn Hân)? | Không | Không | Không |
| Số lần hỏi người điều phối (Help Needed) | 1 | 0 | 4 |

## 4 tầng tư duy

1. **OBSERVED** (nguyên văn / thao tác): Hỏi: nếu trong tin nhắn có "ngày mai", "ngày kia" thì AI có hiểu không. ‹Đức bổ sung câu nguyên văn nếu có ghi âm›
2. **INTERPRETED** (nhóm suy đoán): Thu chọn B có thể vì B để Thu tự chỉnh kết quả (gõ hạn, đổi tên việc), còn C chỉ cho chọn giờ có sẵn. Câu hỏi "ngày mai, ngày kia" cho thấy Thu chưa tin AI đọc đúng thời hạn, nên muốn tự sửa được. Ở C, nhãn Duyệt / Tự trả lời / Bỏ qua chưa tự giải thích, có thể là lý do Thu hỏi 4 lần và dừng lại ở nhóm Lớp, không mở tiếp nhóm khác. Muốn tag của A "phù hợp với từng đoạn hội thoại" gợi ý bộ lọc cố định của A không khớp với nhóm Gia đình / Phòng trọ. ‹nháp AI — Đức rà lại, sửa hoặc xóa›
3. **DECIDED — Next Change** (đề xuất từ phiên này): Cho sửa trực tiếp hạn (gõ tự do) và tên việc ngay trong "Việc của tôi" (đã có ở B, chưa có ở C). Chờ đối chiếu với 2 phiên còn lại trước khi nhóm chốt một Next Change duy nhất. ‹nháp AI — Đức rà lại, sửa hoặc xóa›
4. **STILL UNPROVEN:** AI có hiểu đúng hạn tương đối ("ngày mai", "ngày kia") trong tin nhắn thật không: canned output không kiểm được điều này. Tag theo ngữ cảnh từng nhóm (gợi ý của Thu) có giúp hơn bộ lọc cố định của A không: chưa có bản nào để thử. Một phiên với một tester chưa đủ để kết luận B tốt hơn C. ‹nháp AI — Đức rà lại, sửa hoặc xóa›

## Nhật ký thao tác (dán từ prototype, tùy chọn)

```
```
