# Checkpoint 1 · Data Governance Charter · Nhóm gao-bac

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô "…" trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | Fork Ngày 2: `ngay-02/lab-2.md`, `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`, `0003-chia-se-doi-tac-bao-hiem.md` | Tách rõ 2 tầng quyết định (Owner vs Hội đồng dữ liệu); RACI 5 quyết định có đúng một chữ A là chức danh nghiệp vụ, đạt 10/10 theo phiếu quan sát viên. |
| Glossary và catalog (Ngày 3) | Fork Ngày 3: `ngay-03/lab-catalog.md`, `capstone/thuat-ngu.md`, `capstone/catalog/README.md`, `hop-dong-chuyen-di.md`, `golden-record-tai-xe.md`, `lineage-doanh-thu-theo-kenh.md` | Hoàn thiện 10 thuật ngữ đủ 3 thành phần (sự kiện, khoảng thời gian, nguồn), catalog đạt 11/11 bộ dữ liệu có owner nghiệp vụ và mô tả đã duyệt, lineage 7 cạnh truy ra lỗi `nghin_VND` ở 67 dòng HK02 (100/100 điểm quan sát viên). |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | Fork Ngày 4: `capstone/chat-luong/owners.md`, `quy-tac-cde.md` *(đang hoàn thiện `dq_rules.sql`, `sla.csv`, `lineage-cot.md`, `hop-dong-chat-luong.md`)* | Đã phân công rõ Owner/Steward/Custodian cho 5 nhóm CDE trọng yếu và giữ trung thực điểm trưởng thành ở mức 2 theo đúng bằng chứng hiện có; cần hoàn thiện thêm file SQL thực thi, SLA và hợp đồng chất lượng trên fork Ngày 4. |
| Phân loại trường (Ngày 5) | ngay-05/phan-loai-truong.csv | Đủ 20 trường vào 4 lớp khớp Nghị định 356/2025/NĐ-CP (Điều 3, khoản 1 Điều 4), mọi trường nhạy cảm xếp HAN_CHE kèm điều khoản cụ thể và owner nghiệp vụ. |
| Ma trận truy cập (Ngày 5) | ngay-05/ma-tran-truy-cap.csv | Đủ 4 vai trò × 4 lớp, mặc định từ chối, có điều kiện ABAC (`co_ticket`, `trong_ca`) và kiểm soát mục đích cho dữ liệu Mật/Hạn chế, quyết định 10/10 yêu cầu hợp lý. |
| Lịch lưu giữ (Ngày 5) | ngay-05/lich-luu-giu.csv | Đủ 10 tập dữ liệu bám đúng 5 sàn luật (kế toán, hợp đồng vận tải điện tử, GSHT, camera lái xe, nhật ký hệ thống), tôn trọng giữ pháp lý và có câu hỏi rõ gửi Pháp chế. |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | Trưởng khối Vận hành (TK VH) | Trưởng khối Vận hành | Trưởng phòng Định giá & Chính sách giá | Trưởng khối Vận hành | Chưa khớp cấp chức danh (cấp khối vs cấp phòng ở Ngày 4) |
| trang_thai | Trưởng khối Vận hành (TK VH) | Trưởng khối Vận hành | Giám đốc Vận hành | Trưởng khối Vận hành *(không nằm trong 20 trường Ngày 5, cùng miền `chuyen_di`)* | Chưa khớp tên gọi (`Giám đốc Vận hành` vs `Trưởng khối Vận hành`) |
| tai_xe_id / hồ sơ tài xế | Trưởng khối Vận hành *(chưa có dòng RACI riêng Ngày 2, thuộc khối Vận hành)* | Trưởng khối Vận hành | Trưởng phòng Quản lý Đối tác Tài xế | Trưởng khối Vận hành *(riêng `so_tai_khoan_ngan_hang`: Trưởng khối Tài chính)* | Chưa khớp cấp chức danh (cấp khối vs cấp phòng ở Ngày 4) |

## Điểm yếu nhất nhóm tự thấy

1. **Chưa thống nhất một cấp chức danh Data Owner xuyên suốt cả 4 ngày:** Ngày 2, 3 và 5 đang dùng chức danh cấp khối (`Trưởng khối Vận hành`, `Trưởng khối Tài chính`, `Trưởng Marketing`), trong khi `owners.md` ở Ngày 4 tách nhỏ xuống cấp phòng (`Trưởng phòng Định giá & Chính sách giá`, `Trưởng phòng Quản lý Đối tác Tài xế`, `Trưởng phòng Tài chính & Thanh toán`) hoặc đổi cách gọi (`Giám đốc Vận hành`). **Cách sửa:** Chốt một bảng chuẩn hóa chức danh Owner duy nhất cấp khối trong Hội đồng dữ liệu (chuyển chức danh cấp phòng xuống vai trò Steward/Người được ủy quyền) và cập nhật đồng bộ lại `owners.md`, `quy-tac-cde.md`, `sla.csv` và `phan-loai-truong.csv` trước mốc tổng hợp tiếp theo.
2. **Bằng chứng thực thi tự động hóa chất lượng dữ liệu ở fork Ngày 4 chưa hoàn tất đủ mức 3–4:** Hiện `dq_rules.sql`, `sla.csv`, `lineage-cot.md` và `hop-dong-chat-luong.md` trên fork Ngày 4 chưa điền xong (mới đạt mức trưởng thành 2 theo bằng chứng thật). **Cách sửa:** Hoàn thiện và chạy kiểm chứng đủ các file SQL quy tắc, SLA, lineage cột và hợp đồng báo trước 14 ngày trên fork Ngày 4 rồi mới cập nhật điểm trưởng thành lên mức 3–4.
3. **Một số tập dữ liệu Ngày 5 không có sàn luật chuyên ngành vẫn đang dùng thời hạn đề xuất tạm tính** (`anh_cccd_tai_xe`, `anh_khuon_mat_tai_xe`, `diem_gps_tho`, `chat_ho_tro`, `ghi_am_tong_dai`). **Cách sửa:** Gửi bộ câu hỏi đã nêu trong `ngay-05/lab-5.md` cho Trưởng ban Pháp chế phê duyệt chính thức bằng văn bản và cập nhật lại `ngay-05/lich-luu-giu.csv`.
