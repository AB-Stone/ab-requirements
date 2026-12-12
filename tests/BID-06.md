# BID-06 · Áp giá doanh thu cho đơn hàng — Kịch bản kiểm thử

> Nguồn: `spec/BID-06.html`. Mọi kịch bản dưới đây suy ra từ một mục cụ thể của đặc tả, ghi ở cột **Nguồn**:
> `TS` = bảng *Tham số* · `CN-n` = dòng *Chức năng trên màn hình* · `BR-nn` = *Quy tắc nghiệp vụ* · `VAL-n` = dòng *Kiểm tra dữ liệu & thông điệp* · `KQ-n` = gạch đầu dòng *Kết quả mong đợi*.
>
> Màn hình này trước mang mã ORD-06; theo YC-01 nó chuyển sang nhóm Đấu thầu vì áp giá doanh thu là quyết định giá bán của **P. Đấu thầu**, P. TQT chỉ đọc. Số liệu ví dụ lấy từ mockup *Bán hàng › Áp giá đơn hàng* của đặc tả (đơn `DH-2026-155`).
>
> Ràng buộc thiết kế lớn nhất của màn hình nằm ở ghi chú yêu cầu gốc: luồng áp giá **chạy song song** và không được chặn sản xuất, cấp hàng. Nhóm B kiểm điều đó bằng kịch bản chứ không chỉ đọc quy tắc.

## A · Luồng giao diện

| Mã | Tiền đề | Thao tác | Kết quả kỳ vọng | Nguồn |
|---|---|---|---|---|
| UAT-BID06-1 | Có đơn hàng đã duyệt chưa áp giá | Mở màn hình áp giá doanh thu | Có đủ các khối của mockup: bộ lọc đơn chưa có giá, bảng áp giá theo dòng, ô lý do lệch giá, khối tổng hợp đơn hàng, khối trạng thái luồng tác nghiệp | Mockup UI · CN-1…5 |
| UAT-BID06-2 | 14 đơn đã duyệt chưa áp giá; trong hệ thống còn đơn nháp và đơn bị từ chối | Bật bộ lọc **chưa có giá** | Hiện đúng 14 đơn; đơn nháp, đơn chờ duyệt và đơn bị từ chối không có mặt — đây là hàng chờ việc riêng của P. Đấu thầu, không phải hàng chờ sản xuất | CN-1 · KQ-1 |
| UAT-BID06-3 | Mở bảng áp giá đơn `DH-2026-155` | Xem cột **Đơn giá áp** | Mỗi dòng nạp sẵn đơn giá BOQ hợp đồng của hạng mục tương ứng — dòng "Đá granite đen 600×600×20" là 2.280.000 | CN-2 · BR-03 · TS · `revenue_price` |
| UAT-BID06-4 | Dòng "Viên bo góc R120", đơn giá BOQ 4.100.000 | Nhập 3.750.000 rồi rời ô | Cột **Lệch** tính tại chỗ ra −8,5%; doanh thu dòng cập nhật thành 525.000.000 theo khối lượng 140 | CN-2 · TS · `revenue_amount` |
| UAT-BID06-5 | Tiếp UAT-BID06-4 | Xem ô lý do lệch giá | Ô bật lên và thành bắt buộc, kèm thông điệp "Đơn giá lệch {x}% so với BOQ hợp đồng. Nhập lý do — nội dung này hiện trên màn hình duyệt." | CN-3 · VAL-1 |
| UAT-BID06-6 | Còn dòng lệch quá 5% mà ô lý do vẫn trống | Bấm **Trình duyệt giá** | Bị chặn cho tới khi nhập lý do | CN-3/-4 · BR-04 |
| UAT-BID06-7 | Bảng áp giá đã nhập đủ hai dòng | Xem khối tổng hợp đơn hàng | Hiện doanh thu trước VAT 3.033.000.000, VAT 8% 242.640.000 — giá trị doanh thu hiển thị cả trước và sau VAT | TS · `revenue_amount` |
| UAT-BID06-8 | Đơn đã cấp hàng một phần | Xem ô giá vốn ước tính | Có ghi nguồn của con số ngay bên cạnh, để người duyệt biết đang so với giá xuất kho thực tế hay giá vốn dự toán | BR-06 · TS · `est_cost` |
| UAT-BID06-9 | Đăng nhập bằng tài khoản nhân viên P. TQT | Mở bảng áp giá | Không thấy cột **Biên**, không thấy giá vốn và biên lợi nhuận trong khối tổng hợp | BR-05 · TS · `order_margin` · KQ-5 |
| UAT-BID06-10 | Đơn `DH-2026-155` đang sản xuất, cấp hàng 62% | Xem khối trạng thái luồng tác nghiệp | Hiển thị mốc duyệt đơn, nhà máy, tỷ lệ cấp hàng **chỉ để tham chiếu**; không có nút nào tác động ngược vào luồng tác nghiệp | CN-5 |
| UAT-BID06-11 | Bảng áp giá vừa được Ban lãnh đạo duyệt | Mở danh sách đơn hàng, rồi mở chi tiết đơn | Đơn mang nhãn "đã có giá doanh thu" ở cả hai chỗ | TS · `has_price` · KQ-3 |
| UAT-BID06-12 | Đăng nhập bằng tài khoản P. TQT, đơn đã có bảng áp giá | Bấm nhãn "đã có giá doanh thu" trên danh sách đơn | Bảng áp giá mở ở chế độ chỉ đọc: mọi ô khoá, không có nút **Lưu**, không có nút **Trình duyệt giá** | BR-08 · CN-4 |

## B · Chức năng & nghiệp vụ

| Mã | Tiền đề | Thao tác | Kết quả kỳ vọng | Nguồn |
|---|---|---|---|---|
| UAT-BID06-13 | Một đơn ở Nháp, một đơn Chờ duyệt, một đơn bị từ chối, một đơn đã huỷ | Mở hàng chờ áp giá | Không đơn nào trong bốn đơn xuất hiện — chỉ đơn đã duyệt mới áp giá được | BR-01 · TS · `order_id` |
| UAT-BID06-14 | Đơn đã huỷ sau khi duyệt | Mở bảng áp giá của đơn đó bằng liên kết trực tiếp | "Đơn {mã} đã huỷ ngày {ngày}, không cần áp giá." | VAL-4 · BR-01 |
| UAT-BID06-15 | Đơn có một dòng là đầu việc phát sinh, không có trong BOQ hợp đồng | Mở bảng áp giá, xem dòng đó | Đơn giá để trống chứ không gợi ý bừa; "Hạng mục {mã} không có trong BOQ hợp đồng. Chọn căn cứ áp giá: theo phụ lục, giá nội bộ, hoặc khác." — phải chọn `price_basis` khác rồi mới nhập giá | BR-03 · VAL-2 · TS · `price_basis` |
| UAT-BID06-16 | Một dòng là hàng cấp không thu tiền | Nhập đơn giá 0 và lưu | "Đơn giá bằng 0 sẽ ghi nhận doanh thu bằng 0 cho dòng này. Xác nhận nếu là hàng cấp không thu tiền." — xác nhận thì lưu được, đây là cảnh báo không phải chặn | VAL-3 |
| UAT-BID06-17 | Dòng lệch −8,5% đã có lý do "Viên bo góc thực tế cắt từ tấm dư, thống nhất với CĐT giảm giá theo biên bản 12/07" | Trình duyệt giá, rồi mở màn hình duyệt của Ban lãnh đạo | Lý do lệch giá hiển thị nổi bật trên màn hình duyệt, nguyên văn người áp giá đã nhập | BR-04 · KQ-4 |
| UAT-BID06-18 | Đơn `DH-2026-155` đang cấp hàng đợt 2/3 | Áp giá, trình duyệt, Ban lãnh đạo duyệt giá | Trạng thái sản xuất và cấp hàng không đổi; đợt 3 vẫn lập được bình thường | BR-02 · KQ-2 |
| UAT-BID06-19 | Đơn đã duyệt nhưng chưa áp giá (`has_price` = tắt) | Chạy tiếp luồng tác nghiệp: lập đợt cấp hàng, cấp hàng, lập hồ sơ thanh toán | Không bước nào bị chặn — nhãn `has_price` là dữ liệu một chiều, luồng tác nghiệp hiển thị nó nhưng không dùng làm điều kiện | BR-02 |
| UAT-BID06-20 | Bảng áp giá đã trình | Xem chuỗi duyệt | Đúng **một cấp** — Ban lãnh đạo; duyệt xong `has_price` bật | CN-4 · TS · `has_price` |
| UAT-BID06-21 | Đơn vừa được duyệt giá | Mở báo cáo lãi lỗ của dự án | Doanh thu của đơn đã vào sổ; tổng doanh thu các đơn đã duyệt giá khớp với số liệu doanh thu dự án | BR-07 · KQ-6 |
| UAT-BID06-22 | Dự án có đơn hàng nhưng chưa đơn nào áp giá | Mở báo cáo lãi lỗ dự án (RPT-03) | Doanh thu bằng 0 kèm cảnh báo "chưa áp giá đơn hàng"; không trình bày phần lỗ đó như số thật | BR-07 |
| UAT-BID06-23 | Một đơn đã cấp hàng, một đơn chưa cấp | Xem giá vốn ước tính của từng đơn | Đơn đã cấp lấy theo giá xuất kho thực tế; đơn chưa cấp lấy giá vốn dự toán từ BID-03 | BR-06 · TS · `est_cost` |
| UAT-BID06-24 | Vừa bấm **Trình duyệt giá** | Kiểm tra thông báo Ban lãnh đạo nhận được | Thông báo nêu rõ đơn hàng nào, dự án nào, hạng mục nào — cùng chuẩn với thông báo trình đơn ở ORD-03 | KQ-7 |
| UAT-BID06-25 | Đăng nhập bằng tài khoản P. Đấu thầu | Sửa đơn giá một dòng và lưu | Lưu được — bảng áp giá do P. Đấu thầu lập và sửa; chủ sở hữu thao tác khai ở PL-B | BR-08 |
| UAT-BID06-26 | Đăng nhập bằng tài khoản P. TQT (người lập đơn hàng) | Mở danh sách đơn, tìm đơn của mình | Thấy được đơn nào đã có giá để biết hồ sơ đã khép hay chưa, và mở sang bảng áp giá ở chế độ chỉ đọc — đọc được nhưng không ghi được | BR-08 · KQ-3 |
| UAT-BID06-27 | Người dùng không thuộc Ban lãnh đạo, P. Kế toán, P. TQT hay P. Đấu thầu | Mở màn hình áp giá | Không truy cập được | Quyền truy cập (PL-B) |

## C · Tải xuống, đơn vị tính, dòng thêm, import theo dòng (sheet 12.12.2026)

Quy tắc "Tải xuống và Import Excel theo từng dòng", "Bảng áp giá là Bảng chi tiết của Đơn hàng", "ĐVT áp giá — đơn vị tính của đơn giá", "Dòng thêm", "Đếm trạng thái áp giá" của đặc tả — PL-C Q-1042 … Q-1047. Mã trong cột **Nguồn** dạng `BID06-n` là mã kịch bản trong mục *Kịch bản kiểm thử* của `BID-06.html`.

| Mã | Tiền đề | Thao tác | Kết quả kỳ vọng | Nguồn |
|---|---|---|---|---|
| UAT-BID06-28 | AFP 01 dự án HL_0006 đã gửi, có dòng nhóm A / I và dòng a, b; dòng 3 đã lưu ĐVT áp giá m2, đơn giá 1.200.000, ghi chú "giá HĐ"; dưới dòng 3 có dòng thêm "Vát cạnh" đã lưu | Mở bảng áp giá AFP 01, bấm **Tải xuống** | Tệp `Ap-gia-AFP01-HL_0006.xlsx`, sheet `AP_GIA`: ô MÃ HĐ = HL_0006, tiêu đề "BẢNG CHI TIẾT VÀ GIÁ TRỊ ĐƠN HÀNG - SỐ: 01"; mỗi dòng áp giá một dòng đúng thứ tự, không có các đầu mục (dòng nhóm A / I), Hạng mục / Chủng loại đá / Bề mặt ghi ra từng dòng; bốn cột ĐVT áp giá, KL áp giá, Đơn giá, Doanh thu; dòng 3 có m2, 1.200.000, "giá HĐ", cột Mã dòng (ẩn) có mã; Vát cạnh ngay sau dòng 3, Mã dòng trống; dòng TỔNG GIÁ TRỊ ĐƠN HÀNG = SUM, bằng tổng doanh thu nội bộ trên màn hình | BID06-12 · Q-1042, Q-1048 |
| UAT-BID06-29 | Như trên | Sửa một đơn giá trên màn hình, chưa Lưu; xem nút **Tải xuống** | Nút khóa cho tới khi Lưu | BID06-12 · Q-1042 |
| UAT-BID06-30 | Như trên | Cuộn ngang bảng áp giá tới cuối | Các cột cuối: ĐVT áp giá, KL áp giá, Đơn giá, Doanh thu, Ghi chú áp giá; dòng nhóm không có ô nhập, hiện tổng doanh thu của các dòng dưới nó | BID06-13 · Q-812 · Q-1043 |
| UAT-BID06-31 | Dòng 5: ĐVT theo dõi m2, 12,500 m2, 50,000 md, không có cái / kg; đã lưu đơn giá 400.000 (doanh thu 5.000.000) | Mở ô ĐVT áp giá; chọn md, nhập 29.000, Lưu; chọn lại m2 | Danh sách không có cái, kg; md → KL áp giá 50,000, doanh thu 1.450.000; m2 → KL áp giá 12,500. Đơn hàng khác đã áp giá trước đó không đổi doanh thu | BID06-14 · Q-1043 |
| UAT-BID06-32 | Như trên | Gửi lưu dòng 5 với đơn vị kg (qua API) | Bị từ chối `ORD_ORDER_PLAN_PRICING_UNIT` "Dòng {n} không có khối lượng theo kg — chọn đơn vị tính khác." | BID06-14 · VAL (Q-1043) |
| UAT-BID06-33 | Tệp Tải xuống của AFP 01; trong Excel: nhập giá dòng 7; chèn dưới dòng 7 dòng "Vát cạnh" không Mã dòng, ĐVT md, KL 15,250, đơn giá 29.000; chép nguyên dòng 7 (cả Mã dòng) xuống, đổi Chủng loại đá thành "Lip cạnh", Đơn vị tính md, KL 0,930, đơn giá 29.000; xóa Vát cạnh cũ dưới dòng 3 | **Import Excel**, xem hộp xem trước, bấm **Thay bảng áp giá bằng N dòng của file**, rồi Lưu | Không lỗi, đếm 2 dòng thêm; dòng 7 có giá; Vát cạnh 442.250 và Lip cạnh 26.970 hiện ngay dưới dòng 7 (dòng chép thành dòng thêm, không đè dòng 7); Vát cạnh cũ không còn. Tải lại trước khi Lưu → bảng như cũ | BID06-15 · Q-1044 · Q-1045 |
| UAT-BID06-34 | Tệp có Mã dòng của AFP 02; đơn giá "abc"; ĐVT áp giá "tấn"; dòng thêm có giá nhưng trống ĐVT và KL; dòng thêm trống cả Hạng mục lẫn nội dung | Import Excel | Danh sách lỗi theo số dòng của tệp, đúng thông điệp ở *Kiểm tra dữ liệu*; nút Thay bảng khóa; bảng không đổi | BID06-16 · VAL (Q-1045) |
| UAT-BID06-35 | Sổ `…-gt.xlsx` cũ (sheet GIA_TRI, không có Mã dòng); và tệp Tải xuống có ô MÃ HĐ sửa thành mã khác | Import Excel lần lượt hai tệp | Tệp -gt bị từ chối "… Dùng file «Tải xuống» của Đơn hàng này để nhập giá."; tệp thứ hai chỉ cảnh báo "Mã HĐ trong file là … — kiểm tra đúng file.", Thay bảng vẫn bấm được | BID06-16 · VAL (Q-1045) |
| UAT-BID06-36 | AFP có 4 dòng có KL, đều có giá — Đã áp giá 4/4 | Thêm dòng "Khoan lỗ" dưới dòng 2, ĐVT lỗ, KL 12, chưa giá, Lưu; rồi nhập 15.000, Lưu | Lần 1: Đang áp giá 4/5, Danh mục dự án tính Đơn hàng vào Chờ áp giá. Lần 2: Đã áp giá 5/5, doanh thu nội bộ tăng 180.000 | BID06-17 · Q-1046 |
| UAT-BID06-37 | Tiếp UAT-BID06-36 (5/5); dòng 3 có Trọng lượng do P. TQT gõ, chọn ĐVT áp giá kg, có giá | P. TQT xóa Trọng lượng của dòng 3, P. Đấu thầu tải lại; rồi P. TQT xóa dòng 2, P. Đấu thầu tải lại | Lần 1: dòng 3 chờ giá lại, Đang áp giá 4/5. Lần 2: "Khoan lỗ" xuống cuối bảng, giữ KL 12 và đơn giá 15.000; Đang áp giá 3/4 | BID06-18 · Q-1044 · Q-1046 |

## Ghi chú bao phủ

- **Quy tắc nghiệp vụ**: BR-01 → UAT-13/-14 · BR-02 → UAT-18/-19 · BR-03 → UAT-3/-15 · BR-04 → UAT-6/-17 · BR-05 → UAT-9 · BR-06 → UAT-8/-23 · BR-07 → UAT-21/-22 · BR-08 → UAT-12/-25/-26. Đủ 8/8.
- **Kiểm tra dữ liệu & thông điệp**: VAL-1 → UAT-5 · VAL-2 → UAT-15 · VAL-3 → UAT-16 · VAL-4 → UAT-14. Đủ 4/4.
- **Kết quả mong đợi**: KQ-1 → UAT-2 · KQ-2 → UAT-18 · KQ-3 → UAT-11/-26 · KQ-4 → UAT-17 · KQ-5 → UAT-9 · KQ-6 → UAT-21 · KQ-7 → UAT-24. Đủ 7/7.
- **Chức năng trên màn hình**: CN-1 → UAT-2 · CN-2 → UAT-3/-4 · CN-3 → UAT-5/-6 · CN-4 → UAT-12/-20 · CN-5 → UAT-10. Đủ 5/5.
- Bảy kịch bản của mục *Kịch bản kiểm thử* trong đặc tả đều nằm trong bộ này: -1 → UAT-2/-13 · -2 → UAT-18 · -3 → UAT-4/-5 · -4 → UAT-9 · -5 → UAT-11/-21 · -6 → UAT-22 · -7 → UAT-12.
- **Khoảng trống của đặc tả** — ghi lại chứ không tự đặt quy tắc: (a) đặc tả không nói bảng áp giá **đã duyệt** có sửa lại được không, sửa thì có phiên bản và có duyệt lại không, nên không có kịch bản cho đường đó; (b) không nói `has_price` xử lý thế nào khi đơn bị huỷ **sau** khi đã duyệt giá; (c) thuế suất VAT chỉ xuất hiện ở mockup (8%), đặc tả không khai nguồn của nó trong *Tham số*; (d) mockup ghi chú "chỉ Ban lãnh đạo và P. Kế toán thấy **khối này**" cho cả khối tổng hợp, còn BR-05 chỉ giới hạn **cột giá vốn và biên lợi nhuận** — UAT-9 kiểm theo BR-05, phần doanh thu và VAT coi như ai cũng thấy cho tới khi đặc tả nói khác.
- **Nhóm C (12/12/2026)**: kịch bản đặc tả -12 → UAT-28/-29 · -13 → UAT-30 · -14 → UAT-31/-32 · -15 → UAT-33 · -16 → UAT-34/-35 · -17 → UAT-36 · -18 → UAT-37. Thông điệp mới ở *Kiểm tra dữ liệu* (`ORD_ORDER_PLAN_PRICING_UNIT`, `ORD_ORDER_PLAN_PRICING_EXTRA`, lỗi / cảnh báo Import) → UAT-32/-34/-35; riêng `ORD_ORDER_PLAN_PRICING_EXTRA` khi Lưu trên màn hình (dòng thêm có giá, thiếu ĐVT / KL) chưa có kịch bản riêng — UAT-34 kiểm cùng điều kiện qua Import.
- Ngưỡng giải trình 5% là ngưỡng của riêng màn hình này, khác ngưỡng lệch 10% của BID-02 — không trộn hai con số khi dựng dữ liệu kiểm thử.
- Liên màn hình: **ORD-03** (đơn hàng, chuẩn thông báo), **ORD-04/-05** (trạng thái sản xuất, cấp hàng — luồng không bị chặn), **BID-03** (giá vốn dự toán), **BID-05** (đơn giá BOQ hợp đồng), **ACC-09** (giá thành & lãi lỗ), **RPT-03** (cảnh báo chưa áp giá), **PL-B** (quyền ghi/đọc).
