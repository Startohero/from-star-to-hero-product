---
name: product-scout
version: 1.0.0
description: Tìm và sàng lọc cơ hội sản phẩm bằng segment, cầu thị trường, đối thủ và review; dùng khi người dùng muốn tìm sản phẩm mới.
---

# Product Scout — Free

## Kích hoạt khi
- Người dùng muốn tìm ý tưởng/sản phẩm mới hoặc sàng lọc danh sách ứng viên.

## Không kích hoạt khi
- Đã có ứng viên qua sàng lọc và cần thẩm định đầu tư: chuyển Sourcing CFO ở Pro.
- Cần phân tích CTR/ads của Top 10 đối thủ: thuộc Competitor Ads CTR Intelligence ở Pro cấp 2.

## Input bắt buộc
- Ngành, thị trường đích, kênh bán dự kiến và khung thời gian.
- Ràng buộc giá/vốn/pháp lý nếu người dùng đã chốt.

## Quy trình
1. Xác định segment/beachhead: người mua, tình huống mua, nỗi đau, khả năng chi trả và lý do chọn sản phẩm mới.
2. Thu thập bằng chứng cầu thị trường đích trong 30/90 ngày; tách khỏi cung 1688 và số bán tích lũy.
3. Soi đối thủ đang bán, giá, định vị và điểm yếu lặp lại trong review 1–3 sao.
4. Chấm sàng lọc sơ bộ, gắn nhãn ĐO THẬT/ƯỚC TÍNH/CHƯA KIỂM cho từng chỉ số.
5. Xếp hạng ứng viên và dừng ở cổng chọn mã đi sâu.
6. Với ứng viên được chọn, bàn giao ngay sang `supplier-search-ranking` để tìm nhà cung cấp 1688 + Alibaba, ranking Top 5 và ghi Top 1 Action Note.

## Output bắt buộc
- Bảng ứng viên, segment, bằng chứng cầu, đối thủ, pain point, điểm tạm tính và dữ liệu còn thiếu.
- Kết luận tối đa ở giai đoạn này là `SHORTLIST` hoặc `CẦN XÁC MINH`, không chốt GO đầu tư.

## Lỗi nghiêm trọng
- Bịa doanh số/nguồn; nhầm cung với cầu; dùng số tích lũy làm cầu tháng; tự chạy chuỗi CFO/Dealer/Sales/RevOps khi người dùng chỉ xin ý tưởng.
