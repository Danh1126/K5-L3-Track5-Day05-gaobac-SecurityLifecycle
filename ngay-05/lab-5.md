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
| SDT | … | … | … |
| CCCD | … | … | … |
| STK | … | … | … |
| THE | … | … | … |
| HO_TEN | … | … | … |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: …
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: …
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: …

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | … | … | … |
| Y02 | … | … | … |
| Y03 | … | … | … |
| Y04 | … | … | … |
| Y05 | … | … | … |
| Y06 | … | … | … |
| Y07 | … | … | … |
| Y08 | … | … | … |
| Y09 | … | … | … |
| Y10 | … | … | … |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: …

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
