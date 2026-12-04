# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm …

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1.00 | 0.14 | 0.25 | Không có báo nhầm (0 báo nhầm)|
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE | 1.00 | 0.56 | 0.72 | 0 báo nhầm (còn bỏ sót 2 BIEN_SO, 10 SDT và chưa làm HO_TEN, DIA_CHI)|
- Bộ nhận diện nào khó nhất, vì sao: STK (dễ trùng các dãy số khác như mã giao dịch/mã đơn/số tiền nên phải đặt điểm thấp và dựa vào ngữ cảnh/loại trừ), SDT (nhiều biến thể dấu cách, dấu chấm và đầu +84), hoặc HO_TEN/DIA_CHI (tiếng Việt có dấu, cấu trúc câu tự do).
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): Chấp nhận nới một phần điều kiện cho SDT/STK để tránh bỏ sót số thật khi cần rà soát dữ liệu cá nhân, vì báo nhầm một dãy số thường vẫn an toàn hơn để lọt SĐT/CCCD/số thẻ thật.
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): Ghi rõ bộ khởi đầu lấy từ nhan-dien.json, các mẫu và tham số mới do nhóm tự viết/chỉnh dựa trên kết quả chạy quet_pii.py trên tập dev (nếu có dùng công cụ AI hỗ trợ thì ghi rõ tên công cụ và phần nhóm chỉnh sửa).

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
| Y02 | TỪ CHỐI | Đồng ý | Không cần sửa. Tổng đài viên không có nhiệm vụ xem CCCD của tài xế. |
| Y03 | CẤP MỘT PHẦN (GPS: `KHONG`, giá cước: `TONG_HOP`) | Đồng ý với phần dữ liệu tổng hợp | Giữ nguyên. Việc huấn luyện mô hình giá không mặc nhiên cần tọa độ gốc. |
| Y04 | TỪ CHỐI (thiếu `co_ticket`) | Đồng ý | Giữ điều kiện có ticket trước khi cho phép nối dữ liệu theo khách. |
| Y05 | CẤP MỘT PHẦN (email: `KHONG`, đồng ý tiếp thị: `TONG_HOP`) | Đồng ý, nhưng chưa đủ điều kiện gửi email | Chưa sửa. Khi triển khai chiến dịch vẫn phải kiểm tra sự đồng ý của từng khách hàng. |
| Y06 | TỪ CHỐI | Đồng ý | Không cần sửa. Marketing không được xem vị trí gốc để gửi khuyến mại. |
| Y07 | CẤP (`CHE` ảnh CCCD và số CCCD) | Đồng ý ở mức xem bản che | Giữ quyền hiện tại. Nếu cần đối chiếu bản gốc để duyệt hồ sơ, phải xin phê duyệt riêng. |
| Y08 | TỪ CHỐI (thiếu `trong_ca`) | Đồng ý | Không cần sửa. Yêu cầu phát sinh ngoài ca làm việc. |
| Y09 | TỪ CHỐI (thiếu `trong_ca`) | Đồng ý | Không cần sửa. Tổng đài không được tra cứu nội dung chat ngoài ca. |
| Y10 | CẤP (`TONG_HOP`) | Đồng ý | Không cần sửa. Báo cáo doanh thu được cấp ở dạng tổng hợp. |


- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: Marketing được đề xuất chiến dịch nhưng không tự quyết định việc sử dụng dữ liệu hành khách hoặc cấp quyền xem dữ liệu cá nhân. Owner nghiệp vụ xem xét mục đích sử dụng trong phạm vi được giao. DPO kiểm tra yêu cầu bảo vệ dữ liệu cá nhân, còn Data Engineering chỉ triển khai phân quyền sau khi có phê duyệt. Theo cách phân quyền đã thống nhất ở Day 02, đề xuất chia sẻ dữ liệu ra ngoài phải được Hội đồng dữ liệu quyết định.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | … |
| AN_DANH | … |
| LUU_TRU_LANH | … |
| GIỮ PHÁP LÝ | … |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: …
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: …
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: …
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: …

**Kết luận:** …
