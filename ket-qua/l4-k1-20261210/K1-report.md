# Bàn giao K1 L4 · viewer1102 → PDManh23

Bản K1 đã được rà lại, sửa hồ sơ và xuất lại từ task 40 / job 43 ngày **11/12/2026**, hiện có **87 hộp**. Đã xác nhận đúng sáu frame L4 và đúng T nguồn của `viewer1102`. **Còn 10 nhóm ca cần phân xử hoặc xác nhận trên CVAT**, gồm 53 nhận định E8 chưa có số đo xác nhận ngưỡng che khuất. Người thực hiện là trợ lý AI theo yêu cầu `PDManh23`; chưa có chữ ký kiểm độc lập của người, không coi số dòng audit là số lỗi tác giả đã được chốt.

Ngày 11/12 đã rút kết luận E6 đối với hộp nguồn `7277` ở `s05f29`: camera bị cây che không chứng minh không có xe, trong khi LiDAR có 218 điểm thành cụm. Đã khôi phục nguyên lớp, hình học và cờ nguồn; CVAT cấp ID mới `6435` thay ID đã xóa `6428`. Các hộp khác giữ nguyên so với lần lưu trước. Phương án/biên nhận ngày 10/12 được giữ để truy vết; biên nhận sửa ngày 11/12 là `correction_receipt_20261211.json`.

## Nguồn và phiên bản

- T nguồn: `rifujin123/K5-L2-DAY24-T12-CuboidChain`, commit `8f4655c3d1f800bbef0ae51815bde27d6670878b`, tệp `ket-qua/snapshots/r1_L4_T.csv`, 88 hộp. SHA-256: `0a48cf7827c5afa67cf8c5dd6d831d4dc197166e05c372f7c526e3da71da6da5`.
- Tác giả: `viewer1102`; vai K1: `PDManh23`; K2 theo lịch: `quangts2531`. Áp dụng `guideline_v0.md` cho vòng 1.
- Task 40 là bản sao local được người dùng yêu cầu, giữ nguyên hình học, lớp và `occluded` khi nhập 88 hộp. ID do CVAT cấp lại có ánh xạ đầy đủ trong `id_map_T.csv`.
- T nguồn không bị sửa. K1 chuẩn hóa ID giữ lại về T nguồn để audit truy đúng hộp. Hộp mới mang ID `6434`, không trùng ID nguồn; bản xuất trực tiếp là `K1_raw_local_ids.csv`.

## Kết quả đã lưu

| Thao tác | Số hộp |
| --- | ---: |
| T nguồn | 88 |
| Sửa hộp hiện có (gồm cả `occluded`) | 54 |
| Xóa hộp ma E6 đang giữ | 0 (đã rút kết luận và khôi phục 1 hộp) |
| Loại ngoài phạm vi 50 m | 2 |
| Thêm người đi bộ E5 | 1 |
| K1 sau rà lại | **87** |

54 hộp được sửa không tương đương 54 lỗi hình học: phần lớn là bật `occluded`. Nhật ký có **68 dòng nhận định AI** vì một hộp có thể có nhiều mã: E1: 1; E2: 4; E3: 6; E4: 3; E5: 1; E6: 0; E8: 53. **53 dòng E8 được đánh dấu `[CHO_PHAN_XU]`**: cờ đã bật nhưng cần đối chiếu ngưỡng 15–20%, chưa được tính là lỗi tác giả đã xác nhận. Hai trường hợp ngoài phạm vi được ghi riêng trong `scope_exclusions.csv`, không gán là hộp ma.

| Frame | Số hộp K1 |
| --- | ---: |
| s02f25 | 14 |
| s02f37 | 10 |
| s03f08 | 14 |
| s04f36 | 14 |
| s05f07 | 21 |
| s05f29 | 14 |

Phân lớp sau rà lại: 63 Car, 12 Cyclist, 6 Pedestrian, 6 Truck. Một số nhận định còn cần người kiểm độc lập đối chiếu (ID đầu là T nguồn; ID CVAT trong ngoặc):

- `7203` (`6354`): SUV trắng phía sau Audi trên cam09 đang ngược đầu; xoay 180°, sửa chiều cao và đáy theo mái/đường, bật che khuất.
- `7223`, `7231`, `7283` (`6373`, `6380`, `6432`): đổi Car thành Truck theo hình ảnh van chở hàng hoặc van mui cao và R-T12-05.
- `7226`, `7573`, `7252` (`6376`, `6382`, `6401`): bổ sung phần thân/bánh dưới bị che, điều chỉnh chiều cao và đáy theo mặt cắt LiDAR.
- `7266` (`6415`): sửa hộp xe tải xanh quá rộng và thiếu phần mui; giữ hướng đầu xe theo cam09. Cờ PCA sau sửa xuất phát từ mặt trước cabin rộng, không đủ căn cứ xoay 90°.
- `7277` (ID cũ `6428`, hiện tại `6435`): đã rút kết luận hộp ma và khôi phục nguyên nhãn T; chuyển xác nhận trực tiếp vì camera bị che và LiDAR còn cụm điểm. Hộp `7275` (`6426`) xa hơn cũng được giữ và chuyển xác nhận trong pending.
- `7577`, `7581` (`6397`, `6433`): tâm cách gốc lần lượt khoảng 51.06 m và 59.80 m; loại theo phạm vi 50 m.
- Hộp K1 mới `6434`: người đẩy xe nôi phía sau bảng quảng cáo trạm xe buýt, cam07/cam08 lộ chân, 9 điểm trong hộp. Chỉ gán người thực, không gán người mẫu in trên bảng. Phần thân bị che được ước lượng và chuyển K2 xác nhận.

## Kiểm chứng và giới hạn

- Trước lần sửa ngày 11/12 đã kiểm 86 nhãn đang có vẫn khớp bản xuất trước, không có chỉnh sửa đồng thời. Sau khi khôi phục, đọc lại toàn bộ 87 hộp; xác nhận hộp 7277 khớp nguyên nhãn T và các hộp khác không đổi. Snapshot chuẩn hóa khớp bản xuất CVAT sau khi áp dụng ánh xạ ID.
- Có đúng sáu frame, 87 ID duy nhất, kích thước dương, tọa độ hữu hạn, hộp thẳng đứng; mọi tâm K1 trong 50 m. T nguồn giữ nguyên SHA-256.
- `checks.py` tạo 12 cờ trên 86 hộp trong phạm vi của T; K1 sau khôi phục có 6 cờ trên 87 hộp. T nguồn có 88 hộp, hai hộp ngoài 50 m bị script bỏ qua nên được kiểm phạm vi riêng. Cờ còn lại có giải thích trong `flags_K1_notes.csv`; đây không phải phép đo precision/recall hay xác nhận hết lỗi.
- Hai người đi bộ `7568`/`7569` (`6365`/`6366`) là hai cụm và hai người riêng trên cam07, dù gần như chồng nhau ở cam08; giữ cả hai. Các cờ đáy của người đứng trên vỉa hè có thể dùng nhầm mặt đường thấp hơn, nên không dịch hộp chỉ theo percentile.
- Những vật bị cây/xe che và nền không quan sát được được giữ hoặc chỉnh thận trọng; các quyết định còn thiếu căn cứ được ghi trong `pending_K1.csv`. Còn nhóm nghi thiếu người/xe hai bánh, chưa được tính là E5 đã giải quyết.

Đã kiểm cấu trúc hồ sơ bằng `python -X utf8 -m labkit --checkpoint round-1`; kết quả cấu trúc không thay thế kiểm chất lượng nhãn. Không dùng kết quả QC/Gold cũ để nghiệm thu phiên mới này.

## Bàn giao tiếp

1. Mở [job 43](http://localhost:8080/tasks/40/jobs/43), dùng cột `local_box_ids` trong `pending_K1.csv` để tìm hộp; đối chiếu mười nhóm ca, kiểm lại các ước lượng bị che và 53 đề xuất E8 trước khi chốt lỗi tác giả.
2. `quangts2531` thực hiện K2 độc lập trên bản K1 này, xuất K2 mới và ghi audit. Snapshot/audit K2 hiện có trong repo thuộc phiên cũ, chưa áp dụng cho task 40.
3. Sau khi đủ các lượt kiểm và khóa lại snapshot, chạy lại báo cáo/QC liên quan. Trạng thái phiên hiện tại: **Hold**.

Nhánh bàn giao: `Payjack123:l4-k1-pdmanh23-20261210`. PR chỉ chứa thay đổi L4 và hồ sơ bàn giao; phiên L5 mới nằm ở [PR #7](https://github.com/rifujin123/K5-L2-DAY24-T12-CuboidChain/pull/7).
