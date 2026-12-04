# TEAM · Track 5 · Day 05

- **Tên nhóm:** Nhóm 2 (gao-bac)
- **Lớp:** K5-L3 · Track 5
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi:** 

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 5 và Checkpoint 1 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | mynameduyjob | Phạm Duy Đức | 2A202603611 | Chu trình 1–2 (`phan-loai-truong.csv`, `ma-tran-truy-cap.csv`), lập `lich-luu-giu.csv` (Chặng 4 Lab 5) và viết mục Ngày 5 trong `charter-v0.md` |
| 2 | danh1126 | Nguyễn Duy Anh | 2A202603796 | Chu trình 3, xây dựng `nhan-dien.json` và `chinh-sach-che.json` (Chặng 1–2 Lab 5), chạy che tập kiểm, gộp nhánh và rà soát `lab-5.md` |
| 3 | nguyenhung1901 | Nguyễn Văn Hùng | 2A202603816 | Đối chiếu căn cứ pháp lý, chạy kiểm thử `kiem_truy_cap.py` & `kiem_luu_giu.py`, tổng hợp Ngày 2–4 vào `charter-v0.md`, soát chéo owner trong `checkpoint-1.md` và chạy `labkit` |

## Vai trong ba chu trình và Lab 5

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON), **Người đọc** (đọc to yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-05/lab-5.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · phân loại | @mynameduyjob | @nguyenhung1901 | @danh1126 |
| Chu trình 2 · truy cập | @danh1126 | @mynameduyjob | @nguyenhung1901 |
| Chu trình 3 · bảo vệ và vòng đời | @nguyenhung1901 | @danh1126 | @mynameduyjob |
| Lab 5 | @mynameduyjob | @nguyenhung1901 | @danh1126 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @mynameduyjob

- Việc đã làm: Biên soạn và hiệu chỉnh bảng phân loại 20 trường (`ngay-05/phan-loai-truong.csv`), ma trận truy cập (`ngay-05/ma-tran-truy-cap.csv`), lịch lưu giữ 10 tập dữ liệu (`ngay-05/lich-luu-giu.csv`) và viết mục Phân loại, truy cập và vòng đời trong `capstone/van-hanh/charter-v0.md`.
- Điều học được: Hiểu rõ cách phân biệt 4 lớp dữ liệu nội bộ (`MAT` < `HAN_CHE`) khớp với dữ liệu cá nhân cơ bản/nhạy cảm theo Nghị định 356/2025/NĐ-CP, và nguyên tắc tách biệt Data Owner nghiệp vụ khỏi Custodian kỹ thuật khi duyệt phân loại, cấp quyền và ký lệnh tiêu hủy.

### @danh1126

- Việc đã làm: Xây dựng và tinh chỉnh 8 bộ nhận diện PII trong `ngay-05/nhan-dien.json` (đạt F1 = 1.00 trên tập dev), thiết lập chính sách che `ngay-05/chinh-sach-che.json`, chạy `scripts/quet_pii.py --tap kiem --che` tạo `ket-qua/chat_kiem_da_che.csv`, gộp nhánh và rà soát `ngay-05/lab-5.md`.
- Điều học được: Hiểu vì sao bỏ sót dữ liệu cá nhân đắt hơn báo nhầm, cách kết hợp điểm mẫu, từ ngữ cảnh, từ loại trừ và phép kiểm tra (Luhn, mã tỉnh CCCD), cũng như lý do dữ liệu đã token hóa tất định mới là giả danh (chưa ẩn danh hoàn toàn) nên phải tách người giữ khóa khỏi người nhận dữ liệu.

### @nguyenhung1901

- Việc đã làm: Đối chiếu các sàn luật lưu giữ (Nghị định 174/2016/NĐ-CP, Nghị định 158/2024/NĐ-CP, Thông tư 71/2024/TT-BCA, Nghị định 53/2022/NĐ-CP), chạy kiểm thử `scripts/kiem_truy_cap.py` và `scripts/kiem_luu_giu.py`, tổng hợp mục Ngày 2–4 vào `capstone/van-hanh/charter-v0.md`, hoàn thiện bảng soát chéo owner trong `capstone/checkpoint-1.md` và kiểm tra bằng `python -m labkit --checkpoint-1`.
- Điều học được: Nhận ra tầm quan trọng của việc thống nhất chức danh Data Owner xuyên suốt từ RACI, catalog, chất lượng dữ liệu đến phân loại và vòng đời, cách điều kiện ABAC (`co_ticket`, `trong_ca`) bảo vệ dữ liệu Hạn chế theo đặc quyền tối thiểu và vì sao lệnh giữ pháp lý luôn ưu tiên cao hơn lịch xóa tự động.
