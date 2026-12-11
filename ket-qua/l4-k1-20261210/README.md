# L4 · Kiểm K1 có trợ lý AI hỗ trợ · 10/12/2026

Đã rà lại ngày 11/12/2026 và lưu bản K1 vào [CVAT task 40 / job 43](http://localhost:8080/tasks/40/jobs/43): **87 hộp trên sáu frame**. Đây là bản sao local của T do `viewer1102` xuất, được tạo và kiểm theo yêu cầu `PDManh23`. Đã rút kết luận E6 đối với hộp nguồn `7277`, khôi phục nguyên nhãn tác giả với ID CVAT mới `6435`. Có **10 nhóm ca chờ**, gồm việc xác nhận ngưỡng che khuất cho 53 nhận định E8 của AI. Chưa chốt lỗi tác giả, K2 hay Release.

Xem [báo cáo và cách bàn giao](K1-report.md), [nhật ký nhận định AI](audit_log_K1.csv), [các ca chờ](pending_K1.csv) và [57 thay đổi đang giữ](changes_K1.csv).

| Tệp | Cách dùng |
| --- | --- |
| `r1_L4_T_source.csv` | T nguồn 88 hộp, giữ nguyên byte từ commit `8f4655c3d1f800bbef0ae51815bde27d6670878b` |
| `K1_raw_local_ids.csv` | Xuất trực tiếp từ task 40 sau khi lưu, dùng ID trên CVAT local |
| `r1_L4_K1.csv` | Cùng nhãn với bản xuất trực tiếp, đổi ID các hộp giữ lại về ID trong T nguồn; bản chuẩn ở `../snapshots/r1_L4_K1.csv` |
| `id_map_T.csv`, `id_map_K1.csv` | Ánh xạ source ID ↔ CVAT ID; có trạng thái giữ, xóa E6, loại ngoài phạm vi, thêm K1 |
| `audit_log_K1.csv` | 68 dòng nhận định AI; 53 dòng E8 đánh dấu `[CHO_PHAN_XU]`, chưa xác nhận ngưỡng 15–20%. ID tham chiếu T nguồn; E5 để trống ID nguồn |
| `scope_exclusions.csv` | Hai hộp có tâm ngoài 50 m; ghi riêng, không tính E6 |
| `flags_T.csv`, `flags_K1.csv`, `flags_K1_notes.csv` | Cờ script và kết quả đối chiếu; cờ không tự chứng minh lỗi |
| `plan_K1.json`, `receipt_K1.json` | Phương án và biên nhận lần lưu đầu ngày 10/12; kết luận xóa E6 trong phương án đã được rút ngày 11/12 |
| `correction_receipt_20261211.json`, `withdrawn_audit_20261211.csv` | Biên nhận khôi phục hộp 7277 và dòng E6 đã rút; không tính dòng đã rút vào audit hiện hành |
| `summary_K1.json`, `task.json` | Số liệu hiện tại và nguồn gốc task |
| `manifest.sha256` | SHA-256 của các bảng và hồ sơ JSON trong thư mục |
| `superseded_*` | Bản K1/audit K1 cũ để truy vết, không dùng làm kết quả của task 40 |

Không đưa ảnh VF, BIN/PCD, camera, BEV hay thông tin đăng nhập lên Git. Ảnh đối chiếu và bản sao nhãn trước/sau nằm trong `local/l4-k1-20261210/` trên máy thực hiện. `localhost` chỉ truy cập được ở máy đang chạy CVAT; người khác kiểm hồ sơ qua Git hoặc mở CVAT trên máy đó.

Theo lịch vòng 1: **viewer1102 (T) → PDManh23 (K1) → quangts2531 (K2)**. Bản sao local này là ngoại lệ theo yêu cầu trực tiếp của người dùng đối với quy định giữ task trên máy tác giả trong `RULES.md`; không tự đồng bộ về task gốc của `viewer1102`.
