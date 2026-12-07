# Day 21 · DMS — Bài nộp nhóm 01 (gói `day21-g03`)

## Phiên bản

| Thành phần | Phiên bản |
|---|---|
| CVAT | `CVAT 2.74.0` — export định dạng CVAT for video/images 1.1, annotations-only |
| Toolkit | `dms_lab 1.1.0` |
| Guideline | `dms-lab-v1.1` (schema 50 điểm, 7 cụm) |
| Manifest | `clips.csv` sha256[:12] = `1cd8a9d3deb2` |

## Nội dung thư mục

| Đường dẫn | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` từ gói nhóm |
| `exports/before/`, `exports/after/` | mỗi thư mục 6 ZIP (3 state + 3 landmark), chỉ có `annotations.xml` |
| `exports/overlap/` | 2 ZIP c1 gán độc lập (`-r2`) |
| `normalized/` | đầu ra `normalize` từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` của từng lượt |
| `qc/review_log.csv` | quyết định review từng flag (status, decision, evidence_ref) |
| `qc/agreement.json` | `compare --intersect` giữa bản after (reference) và bản `-r2` |
| `qc/qc_input_before.yaml`, `qc/qc_input_after.yaml` | số lỗi đã xác nhận theo tầng (đầu vào `qc`) |
| `qc/qc_summary.json`, `qc/qc_form.csv` | quyết định Release/Hold/Rework trước/sau và phiếu QC |
| `report.md` | ca khó, số liệu trước/sau, phân xử, hạn chế |

Làm sạch dữ liệu cá nhân: ZIP trong `exports/` đã được bỏ `username`/`email` trong `<owner>`/`<assignee>` và bỏ một
tệp ZIP lồng (`build_phase.zip`) không phải nhãn trong state c2 after. Tên task, frame và nhãn giữ nguyên. Toàn bộ
`normalized/` và `qc/` được chạy lại từ đúng các ZIP đã làm sạch này (với before và overlap, kết quả trùng với lần chạy
trên ZIP gốc).

## Lệnh chạy lại

Chạy từ gốc repo, sau khi giải nén gói `day21-g03-package.zip` (cần `data/manifests/`). Trên Windows dùng
`.venv\Scripts\python` thay cho `python`.

```bash
# kiểm lần 1 và sau khi sửa
python -m dms_lab normalize --input submission/exports/before  --out work/sub_before
python -m dms_lab check     --input work/sub_before            --out submission/qc/before
python -m dms_lab normalize --input submission/exports/after   --out submission/normalized
python -m dms_lab check     --input submission/normalized      --out submission/qc/after

# đồng thuận trên phần gán chung (clip c1 + 3 ảnh tổng hợp của c1)
python -m dms_lab normalize --input submission/exports/overlap --out work/sub_overlap
python -m dms_lab compare --ref submission/normalized --pred work/sub_overlap --intersect --out submission/qc/agreement.json

# quyết định QC và phiếu QC
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out submission/qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv   # mẫu trống; bản đã điền là submission/qc/qc_form.csv
```

Export từ CVAT (mỗi annotator trên máy mình): `python -m dms_lab export --out exports/before` (lần 1),
`--out exports/after` (sau khi sửa), `--replica 2 --out exports/overlap` (người gán độc lập).

## Bảng đóng góp

| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| Phạm Duy Thanh | Annotator c1, Data engineer / QC | Gán c1 (state + 3 ảnh tổng hợp + ảnh thật c1r); sửa REVIEW_FLAG, event 466–479 và role c1r; gom ZIP, sửa lỗi driver_id/face_uid, chạy normalize/check/compare, làm sạch ZIP, viết phiếu QC |
| Trần Trọng Thái | Annotator c2 | Gán c2 (state + 3 ảnh + c2r); sửa event phone thừa 10–29 và group của 4 mặt |
| Nguyễn Thị Hương Giang | Annotator c3 | Gán c3 (state + 3 ảnh + c3r); xử lý đoạn che mắt 228–254 và event chạm biên cuối clip |
| Nguyễn Ngọc Đức | Annotator độc lập, Reviewer | Gán độc lập c1 (`-r2`); review flag và phân xử bất đồng landmark c1 |
