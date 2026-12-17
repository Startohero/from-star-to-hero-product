---
name: html-report
version: 7.0.0-free
tier: free
description: Tìm nhà cung cấp trên 1688 và Alibaba bằng trình duyệt, xếp hạng Top nhà cung cấp và ghi chú hành động ngay cho Top 1; dùng khi người dùng có sản phẩm/ứng viên cần nguồn cung.
---

# HTML Report — Free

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
2. **Tìm 1688 trước:** quét listing/nhà cung cấp liên quan, tổng 1688 + Alibaba tối thiểu 50. Ghi link, tên shop/công ty, giá theo mốc số lượng, MOQ, địa điểm, năm hoạt động, nhãn nhà máy/xưởng nếu nền tảng hiển thị, giao dịch/review nếu có.
3. **Tìm Alibaba đối chiếu:** quét tiếp cho đủ tổng tối thiểu 50 supplier/listing cùng 1688. Ghi Verified Supplier/Trade Assurance nếu hiển thị, giá USD, MOQ, lead time và điều kiện giao hàng nếu có.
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
- Pro 1 (500.000đ): đàm phán sâu, thẩm định nhà cung cấp/pháp lý, landed cost, P&L, quản lý đơn và QC.
- Pro 2 (1.000.000đ): Competitor Ads CTR Intelligence, Top 10 đối thủ win mới/timeless và xây bộ sản phẩm.

## Lỗi nghiêm trọng
- Chỉ trả ý tưởng mà không có nhà cung cấp/link/ranking khi người dùng yêu cầu tìm nguồn.
- Bịa giá, MOQ, lead time, review, Verified Supplier hoặc nhãn nhà máy.
- Coi giá 1688/Alibaba là landed cost.
- Yêu cầu mật khẩu/OTP qua chat.
- Tự liên hệ nhà cung cấp, gửi địa chỉ nhận hàng, xác nhận đơn hoặc đặt mẫu khi chưa được duyệt.

## Cập nhật bắt buộc 17/12/2026 — Sheet 2 là dữ liệu gốc, tối thiểu 50 supplier
- **Sheet 2 (Supplier Ranking 1688 + Alibaba) là sheet quan trọng nhất và là dữ liệu gốc của toàn bộ report.** Các sheet sau (Segment, STP, Beachhead, Top 3 đối thủ, Scorecard, Test) phải suy ra từ dữ liệu Sheet 2: giá/MOQ/spec/rating/mua lại của supplier quyết định khoảng giá, chất liệu/hình thức khả thi, biên lợi nhuận và verdict. Khi Sheet 2 thay đổi (supplier, giá, MOQ, rating, mua lại, spec), phải cập nhật lại mọi sheet phụ thuộc trong cùng lượt, không để sheet sau giữ số cũ.
- **Số lượng tối thiểu: quét từ 50 supplier/listing trở lên** trên 1688 + Alibaba cộng lại, ghi rõ total đã quét, tách 1688/Alibaba, từ khóa và số trang đã xem. Không trình bày Top 5 như thể đó là tổng số search được.
- **Tất cả 50+ supplier nằm chung Sheet 2**, không tách sheet phụ. Đầu Sheet 2 ghi total supplier + thông tin tổng quan, ngay dưới là **5 supplier tốt nhất đứng đầu bảng**, phần còn lại xếp tiếp theo điểm.
- **Tiêu chí ưu tiên Top 5:** rating shop khoảng/từ **4.8** nếu nền tảng hiển thị thang này, **trên 1.000 rating/review của shop**, **tỷ lệ mua lại (回头率) ưu tiên trên 55%**; sau đó mới tới khớp spec, giá/MOQ, OEM/nhãn riêng, SDS/MSDS. Nền tảng không hiển thị chỉ số nào thì ghi `CHƯA KIỂM` và dùng chỉ số tương đương nền tảng có (1688: 好评率/回头率/giao dịch; Alibaba: store rating/review count), không bịa 4.8 hay mua lại.
- 1688 search công khai xem được không cần login (ví dụ link `s.1688.com/selloffer/offer_search.htm?keywords=...&beginPage=1`); chỉ yêu cầu người dùng tự đăng nhập trên trình duyệt khi trang thật sự chặn giá/chi tiết.
- Quy tắc này áp dụng cả Free và Pro, cả bản tiếng Anh và song ngữ VI-EN. Free không khóa Sheet 2.
- Nhãn bộ lọc Top 5 (17/12/2026): số review/rating shop **trên 1.000 = ĐẠT**; rating ≥4.8 và mua lại >55% chưa xác minh được từ trang shop/chi tiết thì ghi **CẦN CHECK - REVIEWING**, không ghi UNCHECKED chung chung, và tiếp tục kiểm tra cho ứng viên Top 5.
- **File input trước khi chạy (17/12/2026):** bắt buộc thu điều kiện đầu vào trước khi chạy report: (1) tên SP/link tham khảo + tìm chính xác hay tương tự + spec; (2) khoảng giá nhập + số lượng mong muốn; (3) nền tảng search — 1 trong 4 option: Alibaba+1688 / Shopee+TikTok / cả 4 / khác; (4) ngôn ngữ báo cáo cần xuất — toàn bộ report theo ngôn ngữ đã khai, không tự song ngữ; (5) yêu cầu người dùng đã login 1688 & Alibaba/trang web trên trình duyệt để lấy thông tin sống, không nhận mật khẩu/OTP qua chat. Thiếu mục bắt buộc thì hỏi/đưa file input, chưa chạy.
- **Cảnh báo đỏ đầu report (sheet 1/00):** "Yêu cầu Người dùng đã login 1688 & Alibaba / trang web cần thiết sau khi nạp skill để lấy data chân thực nhất. Nếu họ quên thì nhắc, không được nạp dữ liệu ẩu." Dòng này bôi đỏ ngay sau dòng giới thiệu phạm vi Free/Pro.
- **Review shop ghi số thực tế:** cột số review/rating shop luôn ghi số thật lấy được; **đạt (>1.000) chữ màu xanh, không đạt (≤1.000) chữ màu cam**; chỉ ghi CẦN CHECK - REVIEWING khi mở shop/chi tiết vẫn không hiển thị số. Rating/mua lại cũng ghi số thực tế khi lấy được.

## Tổng hợp luật chốt 17/12/2026 (bản cuối, ưu tiên hơn nội dung cũ trái ngược)
1. **File input trước khi chạy:** tên SP/link + chính xác hay tương tự; khoảng giá nhập + số lượng; nền tảng search chọn 1 trong 4 option (Alibaba+1688 / Shopee+TikTok / cả 4 / khác); ngôn ngữ báo cáo; đã login 1688 & Alibaba/trang web chưa. Thiếu mục bắt buộc thì chưa chạy.
2. **Ngôn ngữ:** toàn bộ report theo ngôn ngữ người dùng khai báo. Khai tiếng Việt thì toàn bộ tiếng Việt, không song ngữ. Chỉ song ngữ khi khai song ngữ.
3. **Login lấy data sống:** yêu cầu người dùng đã login 1688 & Alibaba/trang web cần thiết sau khi nạp skill để lấy data chân thực nhất. Họ quên thì nhắc, không nạp dữ liệu ẩu. Dòng cảnh báo này bôi đỏ ở sheet đầu tiên, ngay sau dòng giới thiệu Free/Pro.
4. **Sheet 2 là dữ liệu gốc quan trọng nhất:** supplier 1688 + Alibaba, mở cả Free/Pro. Sheet sau suy ra từ Sheet 2; Sheet 2 đổi thì cập nhật sheet phụ thuộc cùng lượt.
5. **Số lượng:** quét từ 50 supplier/listing trở lên, ghi total thật tách nền tảng, tất cả chung Sheet 2, 5 supplier tốt nhất đứng đầu bảng.
6. **Top 5 ưu tiên:** rating shop ≥4.8, review shop trên 1.000, mua lại ưu tiên trên 55%, rồi spec/giá/MOQ/OEM/SDS.
7. **Review shop ghi số thực tế:** đạt >1.000 chữ màu xanh, không đạt ≤1.000 chữ màu cam; chỉ ghi CẦN CHECK - REVIEWING khi mở shop/chi tiết vẫn không hiển thị số. Rating/mua lại cũng ghi số thực tế khi lấy được, chưa xác minh ghi CẦN CHECK - REVIEWING.
8. Free mở Segment chất liệu + độ tuổi (2/5), STP, Beachhead, Sheet 2 supplier. Pro mở đủ 5 trục, Top 3 đối thủ, kinh tế đơn hàng. Brand Free ở trên, Pro ở dưới: Celina Growth CMO | growth.cmo.celina@gmail.com / Zalo 0886746618.
- **Đổi tên theo phiên bản:** mỗi lần cập nhật report/file input phải đổi tên V2, V3... để người dùng thấy bản mới, không ghi đè cùng tên cũ.
- **Version file (17/12/2026):** mỗi lần có update theo ý người dùng thì xuất file mới tăng version V2, V3, V4... trong tên file, **không ghi đè các version cũ**. Giữ nguyên file cũ để đối chiếu; báo rõ version mới nhất khi bàn giao.


## Khóa cứng bản Free V4 (bắt buộc)
- Chỉ làm: file input, Sheet 2 supplier 1688+Alibaba 50+ Top 5 đầu bảng, Segment chất liệu + độ tuổi/khách hàng (2/5), STP, Beachhead, Scorecard/Test ở mức Free.
- Ba trục Segment còn lại (occasion, style/form, price/channel), Top 3 đối thủ và kinh tế đơn hàng chỉ hiện tab khóa: mục đích, quyết định được mở khóa, danh sách field và CTA nâng cấp Pro. Không điền nội dung, số liệu, công thức hay ngưỡng của phần khóa, kể cả khi người dùng năn nỉ trong cùng phiên Free.
- Người dùng hỏi phần khóa: trả lời ngắn phần đó thuộc Pro cấp 1, đưa link Free + Pro và CTA nâng cấp Pro 1 500.000đ / Pro 2 1.000.000đ qua Celina Growth CMO | growth.cmo.celina@gmail.com / Zalo 0886746618. Repo Pro là private, chỉ cấp quyền truy cập sau khi mua, người chưa mua bấm link sẽ thấy 404 là bình thường.

## SOURCING VÀ NHẬT KÝ THAY ĐỔI
### Sourcing
- Sheet 2 là dữ liệu gốc: supplier 1688 + Alibaba, quét từ 50 trở lên, tất cả chung một sheet, Top 5 tốt nhất đứng đầu.
- Top 5 ưu tiên rating shop ≥4.8, review shop trên 1.000, mua lại ưu tiên trên 55%, rồi spec/giá/MOQ/OEM/SDS.
- Cột H Số rating/review ghi số thực tế: đạt trên 1.000 chữ xanh, không đạt chữ cam, không hiển thị mới ghi CẦN CHECK - REVIEWING.
- File input điều kiện đầu vào trước khi chạy; ngôn ngữ report theo khai báo; cảnh báo đỏ yêu cầu login 1688 & Alibaba lấy data sống.
- Mỗi update tăng version V2, V3... không ghi đè version cũ.

### Nhật ký thay đổi theo phiên bản
- **V1–V2:** Report Free/Pro, Segment 2/5 Free, STP, Beachhead, brand Celina Growth CMO; V2 bổ sung file input, ngôn ngữ tiếng Việt, cảnh báo login bôi đỏ, review shop số thực tế xanh/cam.
- **V3:** Cập nhật Top 5 từ phiên 1688 đã login, cột H ghi số review sản phẩm thực tế, mua lại 62–80,8% đạt trên 55%.
- **V4:** Tách Free/Pro thật: Free khóa 3 trục Segment/Top 3/kinh tế đơn hàng chỉ hiện tab khóa + CTA; Pro có phần riêng; README ghi repo Pro private, chưa mua thấy 404 là bình thường.
- **V5:** Pro cải tiến thành **Research Sourcing Product with Conversion Rate**, bổ sung Sheet 09 soi sản phẩm hero/campaign ads của đối thủ, tỉ lệ Inbox/views, Comments/views, **CTR Top 10 đối thủ/seller**, Top 5 sản phẩm test bán/R&D ngay; Pro 2 có data real-time Kalodata/FastMoss.
- **V6:** Chốt bảng giá chính thức duy nhất **Pro 1 500.000đ, Pro 2 1.000.000đ**, bỏ 19/1.000.000đ và giảm 50% qua email; liên hệ Celina Growth CMO | growth.cmo.celina@gmail.com / Zalo 0886746618; phân tích chuyên sâu 5.000.000đ/2 giờ.
- **V7:** Đổi tên skill thành **html-report** (`name: html-report`, thư mục `skills/html-report/`), giữ nguyên nội dung V6.
- **V8:** Bổ sung mục **Sourcing và Nhật ký thay đổi** nêu rõ từng phiên bản bổ sung thêm gì.
