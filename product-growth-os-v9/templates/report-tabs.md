# Report Tabs — Excel + Browser

Every Free report ships in two matching forms:
1. One Excel workbook.
2. One browser report with clickable tabs fixed at the top.

Same tab order, same content, same verdicts in both forms.

| Tab | Status in Free | What the reader gets |
|---|---|---|
| 00 Unlock | Open | Map of open/locked tabs, what each locked tab decides, Pro cấp 1 $19/month and Pro cấp 2 $58/month CTA |
| 01 Segment — Material | OPEN 1/5 | Full material/construction table with observed price, competition, margin, evidence, verdict |
| 02 Segment — Age/Customer | OPEN 2/5 | Full age/customer table with need, accepted price, buyer/user/payer, entry assessment |
| 03 Segment — Occasion | LOCKED 3/5 | Purpose, decision unlocked, field list, upgrade CTA. No hidden Pro content |
| 04 Segment — Style/Form | LOCKED 4/5 | Purpose, decision unlocked, field list, upgrade CTA. No hidden Pro content |
| 05 Segment — Price/Channel | LOCKED 5/5 | Purpose, decision unlocked, field list, upgrade CTA. No hidden Pro content |
| 06 STP | Open | Segmentation conclusion, targeting score, positioning sentence, advantage filter |
| 07 Beachhead | Open | Pin 1, pain, willingness to pay, winnable share, opponent, battlefield, weapon, referral path |
| 08 Segment Recommend | Open, provisional where locked | Recommended Pin 1, adjacent model, copy / do-not-copy, cheapest next proof |
| 09 Scorecard | Open | 100-point score with VERIFIED / ESTIMATED / UNCHECKED labels |
| 10 Test & Kill Criteria | Open | 3 test rounds, KPI, budget gate, kill criteria, next decision date |

Rules:
- Segment tabs come first. Product picks never come before Segment.
- Locked tabs never contain Pro thresholds, formulas, or filled analysis hidden in cells, comments, or page source.
- Any verdict depending on a locked axis is labelled PROVISIONAL.
- Customer-final reports contain no meta paragraphs about how the report was made.

## Cập nhật bắt buộc 17/12/2026 — Sheet 2 supplier là dữ liệu gốc
- Thứ tự report: 00 Unlock → 01 Product Evidence → **02 Supplier Ranking 1688 + Alibaba** → Segment → STP/Beachhead → Top 3 → Scorecard/Test. Sheet 2 mở ở cả Free và Pro, không khóa.
- Sheet 2 là dữ liệu quan trọng nhất; mọi sheet sau suy ra từ Sheet 2. Sheet 2 đổi thì cập nhật lại các sheet phụ thuộc cùng lượt.
- Sheet 2 chứa **từ 50 supplier/listing trở lên** đã quét (ghi total, tách 1688/Alibaba), tất cả chung một sheet, **5 supplier tốt nhất đứng đầu bảng**.
- Top 5 ưu tiên: rating shop khoảng/từ 4.8, trên 1.000 rating/review shop, mua lại ưu tiên trên 55%, rồi khớp spec/giá/MOQ/OEM/SDS. Thiếu chỉ số ghi UNCHECKED/CHƯA KIỂM, không bịa.
- Nhãn bộ lọc: review shop >1.000 = ĐẠT; rating ≥4.8 / mua lại >55% chưa xác minh ghi CẦN CHECK - REVIEWING.

## Tổng hợp luật chốt 17/12/2026
- File input điều kiện đầu vào trước khi chạy; ngôn ngữ report theo khai báo của người dùng (khai tiếng Việt = toàn bộ tiếng Việt).
- Sheet đầu bôi đỏ cảnh báo login 1688 & Alibaba/trang web để lấy data chân thực nhất; quên thì nhắc, không nạp dữ liệu ẩu.
- Sheet 2 supplier 1688+Alibaba là dữ liệu gốc, tối thiểu 50 supplier chung một sheet, Top 5 đầu bảng, mở cả Free/Pro.
- Review shop ghi số thực tế: >1.000 đạt chữ xanh, ≤1.000 không đạt chữ cam, không hiển thị mới ghi CẦN CHECK - REVIEWING.
- **Version file (17/12/2026):** mỗi lần có update theo ý người dùng thì xuất file mới tăng version V2, V3, V4... trong tên file, **không ghi đè các version cũ**. Giữ nguyên file cũ để đối chiếu; báo rõ version mới nhất khi bàn giao.
