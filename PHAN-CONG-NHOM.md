# Phân công nhóm 5 người · Day 24 Cuboid Chain

Phân công ngẫu nhiên. **rifujin123** là người yêu cầu lập bảng. Các tên còn lại được ghi theo ảnh danh sách cộng tác viên. Ba lời mời của PDManh23, quangts2531 và Derr đang chờ chấp nhận tại thời điểm lập bảng.

## Vai trò và lịch kiểm

| Phần | Tác giả | Vòng 1: K1 → K2 | Vòng 2: K1 → K2 | Đầu mối chung |
|---|---|---|---|---|
| L1 | quangts2531 | rifujin123 → Derr | Derr → rifujin123 | Script và đánh giá luật |
| L2 | rifujin123 | Derr → viewer1102 | viewer1102 → Derr | Điều phối và nộp bài |
| L3 | Derr | viewer1102 → PDManh23 | PDManh23 → viewer1102 | Guideline và mã lỗi |
| L4 | viewer1102 | PDManh23 → quangts2531 | quangts2531 → PDManh23 | Audit, snapshot và báo cáo thành viên |
| L5 | PDManh23 | quangts2531 → rifujin123 | rifujin123 → quangts2531 | QC 5 và trình bày |

Mỗi phần có 6 frame. T là tác giả; K1 và K2 là hai người kiểm khác tác giả. Vòng 2 giữ tác giả và frame, đảo thứ tự hai người kiểm. Các vai đầu mối chịu trách nhiệm theo dõi và tổng hợp; cả nhóm cùng thực hiện và cung cấp dữ liệu.

## Phân chia 30 frame

Seed chung: **24122026**. Nhóm tự chọn 30 frame từ Data-VF để thực hành, mỗi người 6 frame. Nếu Coach cung cấp danh sách chính thức, cần đối chiếu và cập nhật trước khi nộp. SHA-256 danh sách theo thứ tự phân chia: `0cd32b2f933603c3305ac10254b171635352ff1623f4e0da2c245c4b7da34eb4`.

| Phần | Tác giả | 6 frame |
|---|---|---|
| L1 | quangts2531 | `s05f23`, `s03f22`, `s04f53`, `s03f52`, `s01f38`, `s04f28` |
| L2 | rifujin123 | `s01f02`, `s04f24`, `s01f27`, `s01f58`, `s03f11`, `s05f42` |
| L3 | Derr | `s02f32`, `s02f22`, `s05f12`, `s01f33`, `s03f12`, `s04f03` |
| L4 | viewer1102 | `s05f08`, `s04f43`, `s04f17`, `s03f34`, `s02f42`, `s02f18` |
| L5 | PDManh23 | `s02f46`, `s05f01`, `s03f57`, `s05f27`, `s01f42`, `s02f13` |

## Checklist chung cho từng thành viên

- [ ] Chấp nhận lời mời GitHub nếu còn chờ; clone fork nhóm và chuẩn bị Python 3.11+, CVAT local cùng SDK tương thích.
- [ ] Nhận đúng 6 frame của phần mình; kiểm tra task 3D và ảnh camera. Tạo hoặc nạp pre-label theo hướng dẫn, rồi xuất snapshot `r0_L<n>.csv`.
- [ ] Vòng 1: sửa cuboid của phần mình, kiểm tâm, đáy, kích thước, hướng, lớp và vật bị thiếu; lưu và xuất `r1_L<n>_T.csv`.
- [ ] Đến máy tác giả để kiểm các phần được giao với vai K1 hoặc K2. Ghi audit ngay khi kiểm; lưu và xuất snapshot tương ứng sau từng lượt.
- [ ] Trước vòng 2, ghi một điểm yếu có số liệu, một chỉ số và mục tiêu cải thiện của mình. Thống nhất định nghĩa, đơn vị và cơ sở so sánh giữa hai vòng.
- [ ] Vòng 2: áp dụng guideline v1 đã duyệt; sửa phần mình và kiểm các phần được giao. Chạy cổng QC trước khi chuyền, ghi số cờ, cách xử lý hoặc lý do giữ lại; xuất snapshot sau mỗi lượt.
- [ ] Đo lại chỉ số cá nhân, nêu kết quả và hành động cải thiện; hỗ trợ lấy mẫu QC và giải quyết ca mơ hồ.
- [ ] Làm exit ticket 3 câu; kiểm tra fork nhóm và nộp URL theo yêu cầu LMS.

Task nằm trên máy CVAT local của tác giả: K1 và K2 lần lượt sang máy đó, không chuyển task sang máy khác. Giữ nguyên mọi snapshot; ghi mã vai hoặc bí danh, mã lỗi, mức lỗi và bằng chứng trong audit.

## quangts2531 · L1 và script

- [ ] Làm tác giả **L1**; xuất r0, sau đó lưu snapshot T, K1 và K2 trong từng vòng theo lịch.
- [ ] Kiểm **L5 với vai K1 vòng 1**, **L4 với vai K2 vòng 1**; sang vòng 2 kiểm **L4 với vai K1**, **L5 với vai K2**.
- [ ] Chép `scripts/checks_starter.py` thành `ket-qua/checks.py`; bổ sung ít nhất 3 hàm `rule_*` để tổng cộng có ít nhất 6 luật.
- [ ] Chạy đánh giá trên snapshot và audit đúng vòng; báo precision, recall cùng tử số và mẫu số. Nếu mẫu số bằng 0, giữ `null` và giải thích.
- [ ] Kiểm các cảnh báo không khớp audit, minh họa luật mới và ghi giới hạn hoặc ca bỏ sót trong `script_report.md`.
- [ ] Hướng dẫn cả nhóm chạy cổng QC ở vòng 2; cung cấp số liệu và kết quả cho báo cáo, slide.

## rifujin123 · L2, điều phối và nộp bài

- [ ] Làm tác giả **L2**; xuất r0 và bảo đảm có đủ snapshot T, K1, K2 ở hai vòng.
- [ ] Kiểm **L1 với vai K1 vòng 1**, **L5 với vai K2 vòng 1**; sang vòng 2 kiểm **L5 với vai K1**, **L1 với vai K2**.
- [ ] Tạo hoặc kiểm fork Public theo quy định, mời các thành viên và theo dõi việc chấp nhận lời mời.
- [ ] Nhận danh sách frame từ Coach, lưu `local/frames.txt`, tạo hai lịch và ghi SHA256 cùng thông tin phiên vào `ket-qua/session.md`.
- [ ] Điền `TEAM.md`, chép vào hồ sơ nhóm; theo dõi thời gian, lượt chuyền và các ca cần Coach phân xử.
- [ ] Chạy `python -m labkit --checkpoint round-1`, `--checkpoint qc` và `--checkpoint submit` tại các mốc; phối hợp sửa thiếu sót.
- [ ] Trước khi nộp, kiểm danh sách tệp được stage, commit và push hồ sơ lên fork; kiểm link Public, gửi link cho các thành viên tự nộp LMS.

## Derr · L3, guideline và mã lỗi

- [ ] Làm tác giả **L3**; xuất r0 và bảo đảm có đủ snapshot T, K1, K2 ở hai vòng.
- [ ] Kiểm **L2 với vai K1 vòng 1**, **L1 với vai K2 vòng 1**; sang vòng 2 kiểm **L1 với vai K1**, **L2 với vai K2**.
- [ ] Cùng nhóm viết `guideline_v0.md` tối đa một trang, có ít nhất 5 Rule ID đo được; thống nhất mã lỗi, mức và cách ghi bằng chứng.
- [ ] Thu thập các ca mơ hồ và điểm yếu từ vòng 1; lập `cr_form.csv`, đưa nhóm duyệt thay đổi.
- [ ] Cập nhật `guideline_v1.md` và changelog, ghi mã đề xuất đã duyệt cho từng thay đổi; thông báo lại cho cả nhóm trước vòng 2.
- [ ] Hỗ trợ thống nhất cách áp dụng guideline và chuyển ca chưa đủ bằng chứng để phân xử.

## viewer1102 · L4, audit và snapshot

- [ ] Làm tác giả **L4**; xuất r0 và bảo đảm có đủ snapshot T, K1, K2 ở hai vòng.
- [ ] Kiểm **L3 với vai K1 vòng 1**, **L2 với vai K2 vòng 1**; sang vòng 2 kiểm **L2 với vai K1**, **L3 với vai K2**.
- [ ] Gom `audit_log_r1.csv`, `audit_log_r2.csv` và snapshot từ các tác giả vào đúng thư mục `ket-qua/snapshots/`.
- [ ] Đối chiếu frame, ID, nguồn snapshot, mã lỗi, mức và bằng chứng; nhắc bổ sung dòng thiếu. Mục tiêu rubric: ít nhất 90% dòng audit đủ mã lỗi, mức và bằng chứng.
- [ ] Tổng hợp số liệu điểm yếu, mục tiêu và kết quả từng người vào `member_report_v0.md` và `member_report_v1.md`; giữ cùng đơn vị và cơ sở so sánh.
- [ ] Trước QC 5, phối hợp khóa đúng các tệp `r2_L<n>_K2.csv` làm bộ v1; ghi tên tệp và mốc commit để dùng nhất quán khi đối chiếu Gold.

## PDManh23 · L5, QC 5 và trình bày

- [ ] Làm tác giả **L5**; xuất r0 và bảo đảm có đủ snapshot T, K1, K2 ở hai vòng.
- [ ] Kiểm **L4 với vai K1 vòng 1**, **L3 với vai K2 vòng 1**; sang vòng 2 kiểm **L3 với vai K1**, **L4 với vai K2**.
- [ ] Điều phối lấy mẫu từ bộ v1 đã khóa: ít nhất 60 cuboid trong 50 m của cả nhóm, theo hạn ngạch từng phần, frame bẫy và lớp/khoảng cách nếu có.
- [ ] Tổ chức quét frame để tìm vật thiếu hộp; ghi riêng vào `qc5-frames.csv`, ghi kết quả kiểm hộp vào `qc5.csv`.
- [ ] Dùng `docs/qc5.html` đối chiếu quy tắc và lập `decision.md` hoặc `qc5.pdf` với quyết định Release, Hold hoặc Rework và căn cứ. E5 nặng đã xác minh trong lượt quét dẫn đến Rework; ca thiếu bằng chứng chuyển phân xử.
- [ ] Ghi số Coach công bố vào `gold_report.md`; phối hợp hoàn thiện `present.pdf` đủ 5 slide, mỗi kết luận có số liệu.

## Lịch gợi ý và lệnh tạo lịch

| Thời gian | Mốc |
|---|---|
| 14:00–14:45 | Chia vai, guideline v0, pre-label và snapshot r0 |
| 14:45–15:30 | Tác giả → K1 → K2, audit vòng 1 |
| 15:30–16:30 | Sprint script, đo điểm yếu, duyệt thay đổi và guideline v1 |
| 16:30–17:10 | Vòng 2 và cổng QC |
| 17:10–17:35 | QC 5 và đối chiếu Gold do Coach mở |
| 17:35–18:00 | Trình bày, hoàn thiện hồ sơ và exit ticket |

Chạy tại gốc repo sau khi có đúng 30 mã frame hợp lệ do Coach giao. Dùng cùng thứ tự bí danh cho cả hai vòng:

```powershell
python scripts/session.py local/frames.txt quangts2531 rifujin123 Derr viewer1102 PDManh23 --out ket-qua/schedule.csv
python scripts/session.py local/frames.txt quangts2531 rifujin123 Derr viewer1102 PDManh23 --round 2 --out ket-qua/schedule_r2.csv
```

Không đưa dữ liệu VF, BIN/PCD, ảnh camera, ảnh BEV, Gold hoặc thông tin đăng nhập lên fork Public. PDF chỉ dùng bảng, biểu đồ và sơ đồ. Danh sách hồ sơ đầy đủ và cách nộp xem tại [SUBMISSION.md](SUBMISSION.md); lệnh từng chặng xem [ngay-24/lab-24.md](ngay-24/lab-24.md).
