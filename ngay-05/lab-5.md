# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm gao-bac

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1.00 | 0.14 | 0.25 | Không có báo nhầm (0 báo nhầm)|
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI | 1.00 | 1.00 | 1.00 | Không có báo nhầm (84/84 đúng trên tập dev; 0 báo nhầm, 0 bỏ sót) |
- Bộ nhận diện nào khó nhất, vì sao: STK (dễ trùng các dãy số khác như mã giao dịch/mã đơn/số tiền nên phải đặt điểm thấp và dựa vào ngữ cảnh/loại trừ), SDT (nhiều biến thể dấu cách, dấu chấm và đầu +84), và HO_TEN/DIA_CHI (tiếng Việt có dấu, cấu trúc câu tự do).
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): Chấp nhận nới một phần điều kiện cho SDT/STK để tránh bỏ sót số thật khi cần rà soát dữ liệu cá nhân, vì báo nhầm một dãy số thường vẫn an toàn hơn để lọt SĐT/CCCD/số thẻ thật.
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): Bộ khởi đầu EMAIL và SDT lấy từ file `ngay-05/nhan-dien.json` của lab; các bộ nhận diện CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI và tinh chỉnh điểm, từ ngữ cảnh, từ loại trừ do nhóm tự thiết kế và kiểm thử trên tập dev bằng `scripts/quet_pii.py`.

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Nhà khoa học dữ liệu | Dùng để nối các tin nhắn với chuyến đi theo cùng khách hàng mà không cần xem số điện thoại thật. |
| CCCD | `thay:<CCCD>` | Nhà khoa học dữ liệu | Không cần số căn cước để phân tích dữ liệu chat. |
| STK | `thay:<STK>` | Nhà khoa học dữ liệu | Không cần thông tin tài khoản ngân hàng trong tập phân tích. |
| THE | `thay:<THE>` | Nhà khoa học dữ liệu | Thay số thẻ bằng nhãn để tránh lộ thông tin thanh toán. |
| HO_TEN | `thay:<HO_TEN>` | Nhà khoa học dữ liệu | Không cần biết tên thật của người trong cuộc trò chuyện. |

Ba loại còn lại là EMAIL, BIEN_SO và DIA_CHI cũng được thay bằng các nhãn tương ứng trong file chính sách che.

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: Nhóm chọn `token` cho SDT. Cùng một số điện thoại, sau khi chuẩn hóa và dùng cùng khóa, sẽ tạo ra cùng token để đối chiếu các bản ghi. Nếu dùng `thay:<SDT>`, tất cả số điện thoại đều thành một nhãn giống nhau nên không thể xác định các bản ghi của cùng khách hàng. Token vẫn có thể dùng để liên kết thông tin về một người, vì vậy dữ liệu này mới được giả danh chứ chưa được ẩn danh hoàn toàn.
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: Nhóm đề xuất Trưởng Data Engineering giữ vai trò custodian và quản lý khóa trong kho bí mật, không đưa vào repo hoặc giao cho nhà khoa học dữ liệu. Tổng đài chỉ được sử dụng số thật khi xử lý yêu cầu hỗ trợ hợp lệ và được cấp quyền phù hợp. Ma trận hiện tại chỉ cấp quyền `CHE`, nên nếu cần gọi khách thì nên dùng hệ thống gọi ẩn số. Trường hợp cần truy cập số đầy đủ phải có phê duyệt ngoại lệ và lưu nhật ký. Lần chạy thử đang dùng khóa mẫu của lab, không dùng khóa đó khi xử lý dữ liệu thật.
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: Không. Dù số điện thoại đã được token hóa và các trường nhận diện được thay bằng nhãn, nội dung chat vẫn có thể chứa dữ liệu nội bộ hoặc cho phép liên kết các bản ghi theo khách hàng. Bản này chưa được xác nhận là dữ liệu công khai hay đã ẩn danh hoàn toàn. Muốn chia sẻ cho dịch vụ bên ngoài cần đánh giá lại mục đích sử dụng, lớp dữ liệu và quyền phê duyệt.

**Kết quả kiểm thử:** Nhóm chạy `py scripts/quet_pii.py --tap kiem --che` trên 180 tin nhắn. Chương trình ghi nhận 217 phát hiện và tạo hai file `ket-qua/phat_hien_kiem.csv`, `ket-qua/chat_kiem_da_che.csv`. Bản chat sau che có 47 SDT được thay bằng token, cùng với 31 EMAIL, 23 CCCD, 24 BIEN_SO, 19 STK, 13 THE, 50 HO_TEN và 10 DIA_CHI được thay bằng nhãn. Kiểm tra lại file xuất không thấy số điện thoại còn nguyên theo các mẫu đã rà soát. Tập kiểm không có nhãn trong repo nên chưa thể tính Precision, Recall hoặc F1 cho 217 phát hiện. Kết quả này không đồng nghĩa với việc mọi dữ liệu cá nhân đều đã được loại bỏ.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP (`CHE` tên và SDT) | Đồng ý có điều kiện | Giữ quyền `CHE`. Tổng đài cần gọi qua hệ thống ẩn số vì không xem được số điện thoại đầy đủ. |
| Y02 | TỪ CHỐI (mục đích `goi_lai_khach` không được phép trên lớp `HAN_CHE`) | Đồng ý | Không cần sửa. Tổng đài viên không có nhiệm vụ xem CCCD của tài xế khi gọi lại khách. |
| Y03 | CẤP MỘT PHẦN (GPS: `KHONG`, giá cước: `TONG_HOP`) | Đồng ý với phần dữ liệu tổng hợp | Giữ nguyên. Việc huấn luyện mô hình giá không mặc nhiên cần tọa độ gốc. |
| Y04 | TỪ CHỐI (thiếu `co_ticket`) | Đồng ý | Giữ điều kiện có ticket trước khi cho phép nối dữ liệu theo khách. |
| Y05 | CẤP MỘT PHẦN (email: `KHONG`, đồng ý tiếp thị: `TONG_HOP`) | Đồng ý, nhưng chưa đủ điều kiện gửi email | Chưa sửa. Khi triển khai chiến dịch vẫn phải kiểm tra sự đồng ý của từng khách hàng. |
| Y06 | TỪ CHỐI | Đồng ý | Không cần sửa. Marketing không được xem vị trí gốc để gửi khuyến mại. |
| Y07 | CẤP (`CHE` ảnh CCCD và số CCCD) | Đồng ý ở mức xem bản che | Giữ quyền hiện tại. Nếu cần đối chiếu bản gốc để duyệt hồ sơ, phải xin phê duyệt riêng. |
| Y08 | TỪ CHỐI (thiếu `co_ticket`, `trong_ca`) | Đồng ý | Không cần sửa. Yêu cầu phát sinh ngoài ca làm việc, không có ticket và mục đích xếp ca không được phép truy cập dữ liệu sức khỏe nhạy cảm. |
| Y09 | TỪ CHỐI (thiếu `trong_ca`) | Đồng ý | Không cần sửa. Tổng đài không được tra cứu nội dung chat ngoài ca. |
| Y10 | CẤP (`TONG_HOP`) | Đồng ý | Không cần sửa. Báo cáo doanh thu được cấp ở dạng tổng hợp. |


- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: Marketing được đề xuất chiến dịch nhưng không tự quyết định việc sử dụng dữ liệu hành khách hoặc cấp quyền xem dữ liệu cá nhân. Owner nghiệp vụ xem xét mục đích sử dụng trong phạm vi được giao. DPO kiểm tra yêu cầu bảo vệ dữ liệu cá nhân, còn Data Engineering chỉ triển khai phân quyền sau khi có phê duyệt. Theo cách phân quyền đã thống nhất ở Day 02, đề xuất chia sẻ dữ liệu ra ngoài phải được Hội đồng dữ liệu quyết định.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 123.164.000 |
| AN_DANH | 2.860.000 |
| LUU_TRU_LANH | 14.470.000 |
| GIỮ PHÁP LÝ | 1.989.000 |

*(Ngoài ra còn `181.565.000` dòng đang ở trạng thái **GIỮ** vì vẫn còn trong thời hạn lưu giữ tính đến ngày `2026-12-03`.)*

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT:
  - `chuyen_di`: **Nghị định 158/2024/NĐ-CP, khoản 2 Điều 18** — đơn vị kinh doanh vận tải sử dụng hợp đồng vận tải điện tử phải lưu trữ dữ liệu hợp đồng điện tử tối thiểu **36 tháng (03 năm)**.
  - `du_lieu_gsht`: **Thông tư 71/2024/TT-BCA, khoản 5 Điều 11** — đơn vị kinh doanh vận tải phải cập nhật, lưu trữ dữ liệu thu thập từ thiết bị giám sát hành trình (GSHT) tối thiểu **12 tháng (01 năm)**.
  - `hinh_anh_lai_xe`: **Thông tư 71/2024/TT-BCA, khoản 5 Điều 11** — đơn vị kinh doanh vận tải phải lưu trữ dữ liệu từ thiết bị ghi nhận hình ảnh người lái xe tối thiểu **03 tháng**.
  - Vì sao `diem_gps_tho` không theo sàn GSHT: `diem_gps_tho` là tọa độ GPS thô gửi mỗi 5 giây từ ứng dụng điện thoại tài xế (dùng cho định vị trên app, tính cước và xử lý khiếu nại lộ trình), tách biệt với thiết bị GSHT chuyên dụng gắn trên xe theo quy chuẩn (truyền mỗi 30 giây). Vì không thuộc phạm vi sàn lưu trữ của Thông tư 71/2024/TT-BCA, tập này phải tuân thủ nguyên tắc tối thiểu hóa dữ liệu vị trí nhạy cảm theo Nghị định 356/2025/NĐ-CP (khoản 1 Điều 4 điểm h) và công khai thời hạn lưu giữ theo Luật BVQLNTD 19/2023/QH15 (Điều 16, 17, 20).
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: Các tập không có sàn luật chuyên ngành riêng gồm `anh_cccd_tai_xe`, `anh_khuon_mat_tai_xe`, `diem_gps_tho`, `chat_ho_tro` và `ghi_am_tong_dai`. Câu hỏi gửi Pháp chế: (1) Với `anh_cccd_tai_xe` và `anh_khuon_mat_tai_xe` (dữ liệu cá nhân nhạy cảm theo khoản 1 Điều 4 điểm i, đ Nghị định 356/2025/NĐ-CP), mốc tính thời hạn xóa 12 tháng nên tính từ cuối năm tạo hay tính từ thời điểm tài xế chấm dứt hợp tác, và có cần xóa sớm hơn ngay sau khi hoàn tất eKYC không? (2) Với `diem_gps_tho` (đề xuất 12 tháng), `chat_ho_tro` và `ghi_am_tong_dai` (đề xuất 24 tháng), thời hạn nội bộ này có phù hợp với thời hiệu giải quyết khiếu nại theo Luật BVQLNTD 19/2023/QH15 (Điều 16, 17, 20) hay có thể rút ngắn `diem_gps_tho` xuống 3–6 tháng để giảm rủi ro lưu trữ vị trí cá nhân không?
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: Dữ liệu đang bị giữ pháp lý (`chat_ho_tro`, `ghi_am_tong_dai` và `du_lieu_gsht` năm 2022 phục vụ vụ kiện tai nạn tháng 8/2022) là chứng cứ cho tranh chấp, tố tụng hoặc thanh tra đang diễn ra; việc xóa dù đã quá hạn thông thường sẽ làm mất chứng cứ, vi phạm nghĩa vụ cung cấp tài liệu và gây bất lợi pháp lý nghiêm trọng cho CaseCo. Chỉ **Trưởng ban Pháp chế** (hoặc chức danh có thẩm quyền ban hành lệnh giữ ban đầu bằng văn bản, như Kế toán trưởng/Pháp chế sau khi thanh tra kết thúc) mới được gỡ lệnh giữ bằng văn bản có ngày hết hiệu lực (ví dụ lệnh giữ `anh_cccd_tai_xe` năm 2020 hết hiệu lực ngày `2025-06-30`); Data Engineering/IT không có quyền tự gỡ.
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: **Data Owner** (chức danh nghiệp vụ sở hữu tập dữ liệu: `Trưởng khối Vận hành`, `Trưởng khối Tài chính`, `Chủ tịch hội đồng dữ liệu`) là người ký duyệt lệnh xóa/ẩn danh định kỳ sau khi **Trưởng ban Pháp chế** xác nhận không có lệnh giữ pháp lý còn hiệu lực; **Data Engineering / IT** (custodian) chỉ thực thi kỹ thuật theo lệnh đã duyệt. **Bằng chứng xóa** (biên bản tiêu hủy ghi rõ tên tập dữ liệu, phân vùng năm, số dòng đã xử lý, phương pháp xóa/ẩn danh, thời điểm, người duyệt, người thực thi và kết quả đối soát — không lưu lại dữ liệu cá nhân gốc) được lưu trong **sổ nhật ký kiểm toán tuân thủ chỉ-đọc (compliance audit log)** do DPO và Pháp chế giám sát.

**Kết luận:** Với 20 trường dữ liệu được phân vào 4 lớp khớp Nghị định 356/2025/NĐ-CP, bộ nhận diện PII đạt F1 = 1.00 trên tập dev và đã che 217 phát hiện trên tập kiểm (token hóa `SDT`, thay nhãn các loại còn lại), ma trận truy cập 4 vai trò × 4 lớp áp dụng mặc định từ chối kết hợp điều kiện ABAC (`co_ticket`, `trong_ca`) cùng kiểm soát mục đích, và lịch lưu giữ 10 tập dữ liệu bám đúng 5 sàn luật bắt buộc (kế toán, hợp đồng vận tải điện tử, GSHT, camera lái xe, nhật ký hệ thống), CaseCo trả lời trọn vẹn câu hỏi "ai được xem, ở dạng nào, trong bao lâu": sẵn sàng xóa `123.164.000` dòng, ẩn danh `2.860.000` dòng, chuyển lưu trữ lạnh `14.470.000` dòng quá hạn, đồng thời bảo toàn `1.989.000` dòng đang giữ pháp lý và giữ lại `181.565.000` dòng còn hạn.
