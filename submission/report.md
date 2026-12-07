# Báo cáo Day 21 · DMS — nhóm 01 (gói `day21-g03`)

## 1. Phạm vi

3 clip tổng hợp (16 s, 30 fps, 480 frame/clip: c1 fatigue/synthetic_rgb, c2 distraction/simulated_gray, c3
occlusion/synthetic_rgb) và 12 ảnh landmark (3 ảnh tổng hợp/clip + 1 ảnh thật LaPa/clip). Bản gán độc lập: clip c1 và
3 ảnh tổng hợp của c1. Mẫu kiểm: 1440 frame state, 600 điểm landmark (12 mặt × 50), 5 event.

## 2. Ca khó và cách xử lý

| Ca | Vị trí | Cách xử lý theo guideline |
|---|---|---|
| Hai mắt lệch nhau (một nhắm, một mở) | c1, frame 188–193 | `eye=unknown`, `review_reason=asymmetric`, `can_review=true`; không gộp thành open/closed |
| Mắt nhắm chạm biên cuối clip, ngắn hơn ngưỡng | c1 466–479 (14 frame), c3 472–479 (8 frame) | event `true` từ frame đầu, `review_reason=partial_event` → công cụ ghi `pending`, không tính positive |
| Event phone ngắn và không có bằng chứng | c2 10–29 | `gaze=road` suốt đoạn, 20 < 30 frame → event `false`; event thật là 99–128 (`gaze=phone`, 30 frame) |
| Mặt ra khỏi khung | c2 53–63 | track `outside` → các trường thành unknown, không nối event qua đoạn này |
| Tay che mắt | c3 228–254 | `eye_*=occluded/unknown`, `review_reason=occlusion`, `eyes_closed_event=unknown` (không đoán) |
| Mặt bị che trong ảnh landmark | ảnh thật c2r (21 điểm outside, 2 occluded), 3 ảnh tổng hợp c3 (44 outside, 2 occluded) | điểm mất căn cứ để `outside` + lý do, không đặt (0,0), không xoá điểm |
| Ngáp | c3 55–84 | `mouth=yawn` liên tục 30 frame = 1 s → đúng ngưỡng ≥ 30 frame |

## 3. Số liệu trước / sau

Flag tự động (`check`):

| | Lần 1 (`qc/before`) | Sau sửa (`qc/after`) |
|---|---:|---:|
| Tổng flag | 10 | 2 |
| error | 8 | 0 |
| review | 2 | 2 |
| blocker | 0 | 0 |

Lỗi **đã xác nhận** theo tầng (mẫu số riêng, không cộng dồn; nguồn: `qc/review_log.csv`, `qc/qc_input_*.yaml`):

| Tầng | n | Lần 1 | Tỉ lệ | Sau sửa | Tỉ lệ |
|---|---:|---:|---:|---:|---:|
| Frame state | 1440 | 528 | 36,7 % | 8 | 0,6 % |
| Điểm landmark | 600 | 300 | 50,0 % | 0 | 0 % |
| Event | 5 | 2 | 40,0 % | 0 | 0 % |

Đã sửa: 20 frame (`phone_event` thừa ở c2, 2 flag), 14 frame (event chạm biên c1), 6 frame (`review_reason` thừa ở c1),
4 mặt thiếu group (c2, c2r, 200 điểm), 1 mặt thiếu `role=driver` (c1r, 50 điểm), `driver_id` c2 (480 frame),
`face_uid` của 5 mặt (c2 ×3, c2r, c3r, 250 điểm). Còn lại: 8 frame c3 thiếu `partial_event` (mục 6).

Lỗi `check` không bắt, tìm được khi đối chiếu `normalized/` với package README:

* c2: `driver_id=dv-g03` trên cả 480 frame (đúng là `drv-g03`) — **đã sửa**.
* c2 và c2r: `face_uid=driver` trên 4 mặt (đúng là `g03-c2-drv`, `g03-c2r-drv`) — **đã sửa**.
* c3r: `face_uid=g03-c3-drv` (đúng là `g03-c3r-drv`) — **đã sửa**.
* c3 472–479: thiếu `review_reason=partial_event` (event vẫn `pending` vì chạm biên) — **chưa sửa**, giữ `confirmed`.

Khi sửa ba lỗi ID chỉ đổi giá trị `driver_id`/`face_uid`; đối chiếu `normalized/` trước/sau sửa: không trường nhãn nào
khác thay đổi.

Cách đếm: lỗi thuộc tính mặt (group, role, face_uid) làm cả 50 điểm của mặt đó không nối được đúng mặt, nên tính 50 điểm;
lỗi thuộc tính track (`driver_id`) tính trên mọi frame của clip.

## 4. Đồng thuận và phân xử (clip c1)

`qc/agreement.json` (reference = bản after của annotator A, prediction = bản `-r2`, chỉ phần chung):

* State: 480 frame, mọi trường agreement 1,0; Cohen's kappa 1,0 cho `eye_left`, `eye_right`, `eye`, `mouth`,
  `eyes_closed_event` (head/gaze/yawn/phone chỉ có một lớp nên kappa không xác định). `frame_error_rate = 0`.
* Event: 1 cặp khớp (eyes_closed 18–33, tIoU 1,0, lệch biên 0); event 466–479 pending ở cả hai bản nên bị loại.
* Landmark: 150 điểm, 15 lệch ngoài dung sai (10 %), NME 0,0122; mỗi ảnh lệch đúng 5 điểm.

Phân xử:

* 12/15 điểm lệch là mi dưới (19, 21, 27, 29), lệch ~22 px theo trục x. Theo guideline, 19–21 nằm ở ¾, ½, ¼ bề ngang
  tính từ góc 14 (tương tự 27–29 từ góc 22). Bản A: 0,75 / 0,5 / 0,25 — đúng. Bản r2: 0,24 / 0,5 / 0,76 — đảo thứ tự
  mi dưới, làm polygon mắt tự cắt. **Giữ bản A làm reference**; lỗi thuộc người gán độc lập.
* 3/15 điểm là chóp mũi (13), lệch 6–8 px theo trục y. Toạ độ không đủ căn cứ để chọn nên reviewer (Đức) xem 3 ảnh
  c1: điểm 13 của bản A nằm đúng chóp mũi, bản r2 đặt thấp hơn. **Giữ bản A**.

Kết luận: cả 15 điểm bất đồng đều do bản gán độc lập; bản A được dùng làm reference đã phân xử
(`reference_ok: true`). Bài học: hướng dẫn thứ tự mi dưới (đi ngược từ góc trong về góc ngoài) dễ bị hiểu nhầm.

## 5. Quyết định QC

`qc/qc_summary.json`:

* Lần 1: **Rework (batch)** — lỗi hệ thống ở tầng state (`driver_id` sai cả clip c2) và landmark (group/face_uid sai
  trên mọi mặt c2/c2r), mọi tầng > 10 %.
* Sau sửa: mọi tầng ≤ 5 % (state 0,6 %, landmark 0 %, event 0 %), không còn lỗi hệ thống hay lỗi nghiêm trọng chưa
  phân xử, review đã hoàn tất (Đức xem cả 54 mục phiếu QC, gồm A2 ngưỡng mắt c2/c3 và A7 vị trí landmark của 12 mặt;
  16 dòng `review_log.csv`). Quyết định: **Release**.

Lỗi còn lại chấp nhận trong ngưỡng: c3 472–479 thiếu `review_reason=partial_event` (8/1440 frame); event vẫn được
công cụ đánh `pending` vì chạm biên nên không ảnh hưởng tầng event.

## 6. Hạn chế

* `check` không kiểm giá trị `driver_id`/`face_uid` so với package, nên lỗi hệ thống ở c2 lọt qua cả hai lượt `check`;
  nhóm chỉ phát hiện khi đối chiếu thủ công. Một rule so ID với manifest sẽ bắt được ngay.
* Đồng thuận chỉ đo trên c1; c2, c3 không có bản gán độc lập nên vị trí landmark (A7) và ngưỡng mắt (A2) của hai clip
  này phụ thuộc review bằng mắt.
* State c1 đồng thuận tuyệt đối (kappa 1,0) trên video tổng hợp, ít biến thiên; con số này không nói được độ khó của
  video thật.
* Tầng event chỉ có 5 đơn vị: một lỗi đã là 20 %, khoảng tin cậy rất rộng.
* Cách tính lỗi theo điểm cho lỗi cấp mặt làm tỉ lệ landmark lần 1 cao; đếm theo mặt (6/12) cũng vượt 10 %, nên
  quyết định lần 1 không đổi.
* Quyết định chỉ áp dụng cho mẫu đã kiểm, không phải nhận định về sản phẩm hay ngưỡng Euro NCAP.
