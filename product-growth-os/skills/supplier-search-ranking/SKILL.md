---
name: supplier-search-ranking
version: 1.0.0
tier: free
description: Tìm nhà cung cấp trên 1688 và Alibaba bằng trình duyệt, xếp hạng Top nhà cung cấp và ghi chú hành động ngay cho Top 1; dùng khi người dùng có sản phẩm/ứng viên cần nguồn cung.
---

# Supplier Search & Ranking — Free

Bản Free tối thiểu phải trả lời được: **mua ở đâu, nhà cung cấp nào đáng liên hệ trước, vì sao, và còn thiếu dữ liệu gì**. Không dừng ở ý tưởng sản phẩm.

## Kích hoạt khi
- Người dùng có sản phẩm, ảnh, link Alibaba/1688 hoặc từ khóa cần tìm nguồn cung.
- Cần so sánh nhà cung cấp 1688 với Alibaba và xếp hạng để liên hệ/test mẫu.

## Đăng nhập trình duyệt
- Ưu tiên tìm công khai trước. Nếu 1688/Alibaba chặn xem giá, MOQ hoặc chi tiết nhà cung cấp sau đăng nhập, yêu cầu người dùng **tự đăng nhập trực tiếp trên trình duyệt** hoặc dùng đăng nhập đã lưu.
- Không yêu cầu người dùng gửi mật khẩu, OTP hay mã xác thực qua chat.
- Sau khi đăng nhập, tiếp tục đúng từ khóa/sản phẩm đang tìm; không bắt người dùng mô tả lại từ đầu.

## Input bắt buộc
- Tên sản phẩm/từ khóa tiếng Việt, tiếng Anh và tiếng Trung nếu tìm được.
- Ảnh/link mẫu, spec tối thiểu, số lượng dự kiến và thị trường đích.
- Giá bán mục tiêu nếu có; chưa có thì ghi `CHƯA KIỂM`, không tự đặt.

## Quy trình
1. **Chuẩn hoá từ khóa:** dịch tên sản phẩm sang tiếng Trung cho 1688 và tiếng Anh cho Alibaba; giữ 2–4 biến thể từ khóa sát spec.
2. **Tìm 1688 trước:** lấy tối thiểu 5 listing/nhà cung cấp liên quan nếu dữ liệu cho phép. Ghi link, tên shop/công ty, giá theo mốc số lượng, MOQ, địa điểm, năm hoạt động, nhãn nhà máy/xưởng nếu nền tảng hiển thị, giao dịch/review nếu có.
3. **Tìm Alibaba đối chiếu:** lấy tối thiểu 3 listing/nhà cung cấp liên quan nếu dữ liệu cho phép. Ghi Verified Supplier/Trade Assurance nếu hiển thị, giá USD, MOQ, lead time và điều kiện giao hàng nếu có.
4. **Loại trùng và loại không khớp spec:** cùng một nhà cung cấp đăng nhiều listing chỉ tính một lần trong ranking chính; listing sai chất liệu/quy cách/công dụng bị hạ hoặc loại, ghi lý do.
5. **Chấm Supplier Score 100:** giá/MOQ 30, khớp spec 25, độ tin cậy nhà cung cấp 20, tín hiệu giao dịch/review 15, khả năng liên hệ/lead time 10. Thiếu dữ liệu thì không cho điểm tối đa ở tiêu chí đó và ghi `CHƯA KIỂM`.
6. **Ranking Top 5:** xếp hạng, nêu điểm mạnh, rủi ro và dữ liệu còn thiếu của từng nhà cung cấp. Không gọi nhà cung cấp là xưởng gốc nếu nền tảng/bằng chứng chưa chứng minh.
7. **Ghi chú Top 1 để làm ngay:** ngay dưới bảng ranking, ghi rõ vì sao Top 1 đứng đầu, câu hỏi RFQ đầu tiên cần gửi, spec/giấy tờ cần xin, mốc số lượng cần báo giá và điều kiện khiến Top 1 bị loại. Không tự liên hệ/đặt hàng khi chưa được người dùng duyệt.

## Output bắt buộc
- Bảng ranking Top 5 gồm nền tảng, nhà cung cấp, link, giá, MOQ, lead time nếu có, Supplier Score, nhãn dữ liệu và rủi ro.
- Tách rõ số liệu 1688 và Alibaba; không quy đổi giá nếu chưa ghi tỷ giá/ngày quy đổi.
- **Top 1 Action Note:** việc làm ngay, RFQ mẫu ngắn, dữ liệu cần xác minh và cổng dừng trước khi mua mẫu.
- Danh sách dữ liệu còn thiếu và bước tiếp theo nhỏ nhất.

## Ranh giới Free / Pro
- Free: tìm nguồn, ranking Top 5, Top 1 Action Note và RFQ cơ bản.
- Pro cấp 1 (19 USD/tháng): đàm phán sâu, thẩm định nhà cung cấp/pháp lý, landed cost, P&L, quản lý đơn và QC.
- Pro cấp 2 (58 USD/tháng): Competitor Ads CTR Intelligence, Top 10 đối thủ win mới/timeless và xây bộ sản phẩm.

## Lỗi nghiêm trọng
- Chỉ trả ý tưởng mà không có nhà cung cấp/link/ranking khi người dùng yêu cầu tìm nguồn.
- Bịa giá, MOQ, lead time, review, Verified Supplier hoặc nhãn nhà máy.
- Coi giá 1688/Alibaba là landed cost.
- Yêu cầu mật khẩu/OTP qua chat.
- Tự liên hệ nhà cung cấp, gửi địa chỉ nhận hàng, xác nhận đơn hoặc đặt mẫu khi chưa được duyệt.
