# Báo cáo cá nhân — Lab 19: Lakehouse và quản lý dữ liệu AI có phiên bản

## 1. Thông tin

- Họ và tên: Trần Đình Nhật Minh.
- MSSV: 2A202604083.
- Khóa / level / track: K5 / L3–L4 / Track2, Day19. Mã lớp cụ thể: L3-4 Track2.
- Ngày thực hiện: 03/12/2026, giờ Việt Nam.
- Repo bài nộp: [https://github.com/trandinhnhatminh1452/K5-L3L4-Track2-DAY19-TranDinhNhatMinh-2A202604083-Lakehouse-AI-Data.git](https://github.com/trandinhnhatminh1452/K5-L3L4-Track2-DAY19-TranDinhNhatMinh-2A202604083-Lakehouse-AI-Data).
- Commit được nộp: 
- Môi trường chạy: Python **3.11.18**, Windows (`win32`, build `10.0.26300`), NumPy **2.0.2**, pytest **8.4.2**; sử dụng `.venv` trong repo.

## 2. Tóm tắt cách làm

Bài thực hành sử dụng dữ liệu tổng hợp LogiX-VN và engine được cấp để quan sát cách quản lý dữ liệu qua snapshot. Phần triển khai nằm trong [template.py](../../lab/src/template.py), giữ nguyên chữ ký hàm và không chỉnh engine, dữ liệu hoặc bộ kiểm thử.

M1 tạo run manifest ghim snapshot cùng cấu hình model, dimension, prompt và index, sau đó đọc lại dữ liệu lịch sử khi bảng đã được cập nhật. M2 đối chiếu khả năng đọc trực tiếp với khả năng ghi qua catalog. M3 kiểm tra sự khác nhau giữa xóa logic, hết hạn snapshot và xóa file không còn được tham chiếu. M4 dùng khóa nội dung và cấu hình embedding để chỉ tính vector còn thiếu. M5 dùng thông tin phân vùng để bỏ qua file không phù hợp. Phần stretch nâng bảng mô phỏng từ v2 lên v3 và quan sát row ID cùng sidecar xóa.

Đã hoàn thành các hàm của M1–M5 và S1, chạy kiểm thử core, stretch và kiểm tra biên/FROZEN. Engine lưu JSON/JSONL để minh họa các khái niệm Iceberg; đây không phải bảng Iceberg chuẩn để DuckDB hoặc Spark mở trực tiếp. Embedder là test double xác định từ hash, không tải model Qwen và không chứng minh chất lượng embedding ngữ nghĩa.

## 3. Kết quả và bằng chứng

Các kết quả dưới đây lấy từ chương trình và kiểm thử đã chạy, không điền theo số kỳ vọng của đề. Bằng chứng được lưu trong repo:

| Bằng chứng | Nội dung |
|---|---|
| [Code bài làm](../../lab/src/template.py) | Các hàm triển khai M1–M5 và S1 |
| [Log core](../../lab/results/pytest-core.txt) | `8 passed, 2 deselected in 1.63s` |
| [Log biên/FROZEN](../../lab/results/pytest-edge.txt) | `20 passed in 4.43s` |
| [Log stretch](../../lab/results/pytest-stretch.txt) | `2 passed, 8 deselected in 0.48s` |
| [Log M1 ban đầu](../../lab/results/pytest-m1.txt) | Hai test M1 đã đạt ở lần kiểm tra riêng trước khi hoàn thiện các phần còn lại |
| [Run manifest](../../lab/results/run_manifest.json) | Bản sao nguyên trạng manifest do lần chạy M1 cuối tạo ra |
| [Kết quả từng milestone](../../lab/results/milestone-results.json) | Giá trị trả về thực tế của M1–M5 và S1 ở lần chạy kiểm chứng cuối |

Các lệnh kiểm tra đã chạy từ root repo bằng môi trường `.venv`:

```powershell
.\.venv\Scripts\python.exe lab/tools/check_frozen.py
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m stretch
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q
.\.venv\Scripts\python.exe lab/src/template.py
```

Output kiểm tra hash là `FROZEN OK: 17/17 protected files match.` Smoke kết thúc với exit code 0. Các test `deselected` do chọn marker core hoặc stretch, không phải test lỗi. Các log thuộc working tree hiện tại; chưa có commit bài nộp để đối chiếu.

Warehouse của lần tạo `milestone-results.json` nằm trong thư mục tạm và đã được dọn sau khi sao chép manifest. Vì vậy, trường `manifest_path` trong JSON ghi lại đường dẫn tại thời điểm chạy; file bằng chứng được giữ lại là `lab/results/run_manifest.json`. Muốn kiểm tra lại metadata và data files cần chạy lại chương trình với một warehouse mới.

### M1 — Time Travel và Run Manifest

`build_run_manifest` trả về đủ bảy trường: `run_id`, `table`, `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`. `run_time_travel_proof` nạp corpus v1, tính `chunk_hash` từ nội dung và append thành snapshot **1001**. Manifest được ghi xuống đĩa trước khi cập nhật corpus v2 thành snapshot **1002**.

Sau cập nhật, hàm đọc lại manifest từ đĩa và dùng `snapshot_id` trong đó để gọi `read_rows`. Chunk `CHUNK-COD-01A` ở snapshot 1001 chứa mức phí COD **1.5%**, còn bản mới nhất chứa **2.0%**. Danh sách lịch sử có **8 chunk hash**; kiểm tra bổ sung đã đối chiếu các hash này với corpus v1.

`current_snapshot_after_time_travel = 1002` và `read_did_not_rollback = true` cho thấy việc đọc lịch sử không thay đổi snapshot hiện tại. Manifest lưu snapshot 1001, dimension 64, model `Qwen3-Embedding-0.6B-LocalZeroKey`, prompt `ops-assistant-v2.3` và index `cosine-mrl64-v1`. Hai test M1 đạt trong bộ core.

### M2 — Direct Path và Catalog

Hàm tạo bảng và nạp corpus v1, sau đó khởi tạo `DirectPathTableReader` từ đường dẫn metadata. Đọc trực tiếp trả về **8 dòng**. Thao tác ghi qua reader này phát sinh `PermissionError`, được ghi nhận bằng `direct_write_blocked = true`.

Tiếp theo, bảng được mở lại qua `catalog.load_table` và append một chunk mới. Số dòng sau ghi là **9** và `catalog_snapshot_advanced = true`. Kết quả minh họa vai trò của catalog trong đường ghi được engine hỗ trợ. Test M2 đạt trong bộ core.

### M3 — Delete-But-Still-There

Chunk `CHUNK-RECALL-01` được append ở một commit riêng để có file dữ liệu riêng. Các trạng thái được đo trước khi chuyển sang bước tiếp theo:

| Thời điểm | Có trong latest | Đọc được snapshot trước delete | File thu hồi còn trên đĩa |
|---|---|---|---|
| Sau logical delete | Không | Có | Có |
| Sau `expire_snapshots(keep_last=1)` | — | Không; đọc phát sinh `KeyError` | Có |
| Sau `remove_orphan_files()` | — | — | Không |

Dấu `—` chỉ trạng thái không được đo lại ở bước đó. Danh sách orphan đã xóa có một file dữ liệu thu hồi. Hai test M3 đạt trong bộ core.

Xóa logic chỉ làm chunk không còn hiển thị ở snapshot mới. Expire loại snapshot cũ khỏi metadata hiện hành nhưng không tự xóa file. Cleanup mới xóa file không được snapshot còn sống nào tham chiếu. Quan sát này áp dụng cho API và filesystem của engine lab, không chứng minh dữ liệu đã biến mất khỏi mọi bản sao hoặc backup bên ngoài.

### M4 — Hash-Keyed Incremental Re-Embed

`reembed_incremental` lập tập khóa `(chunk_hash, model_id, dimension)` từ các embedding hiện có và sao chép danh sách cũ sang kết quả. Với mỗi chunk, hàm dùng hash được cung cấp hoặc tính lại từ text khi thiếu hash. Chỉ khóa chưa có mới gọi embedder và thêm hàng vector; khóa vừa tạo cũng được thêm ngay vào tập để tránh tính lặp trong cùng lượt.

| Lượt chạy | Số lần gọi embedder |
|---|---:|
| Corpus v1, 64 chiều | 8 |
| Corpus v2, cùng model và 64 chiều | 2 |
| Corpus v2, chuyển sang 128 chiều | 8 |

Kết quả giữ **18 hàng vector**, đồng thời có dimension 64 và 128. Chỉ hai chunk đổi nội dung cần tính lại ở lượt cập nhật 64 chiều. Khi đổi dimension, khóa thay đổi nên cần tính đủ tám vector mới nhưng vẫn giữ các vector cũ. Hai test M4 đạt.

Kiểm tra bổ sung bằng assert đã xác nhận: hai chunk trùng nội dung chỉ tính một vector; chạy lại cùng khóa không tăng số lần gọi; đầu vào rỗng vẫn giữ embedding cũ; đổi model tạo hàng mới; đầu vào không bị sửa; dimension 16 bị embedder từ chối. Các assert này chạy trong terminal, không thêm vào bộ test được khóa.

### M5 — Partition Pruning

Bảng được tạo với `partition_spec={"depot_buckets": 4, "region_truncate": 2}`. Tám chunk được nhóm theo bốn bưu cục và append riêng từng nhóm để tạo **4 data files**.

Khi gọi `explain_pruning(region_prefix="HN", depot_id="HN-CG")`, kết quả thực tế là **1 file được quét, 3 file bị bỏ qua**. Hai chunk khớp là `CHUNK-COD-01A` và `CHUNK-COD-01B`. Test M5 đạt.

Thông tin phân vùng giúp loại file chắc chắn không phù hợp trước khi đọc dữ liệu. Engine vẫn lọc dòng trong file được quét, vì một bucket có thể chứa nhiều giá trị bưu cục. Bucket trong lab dùng MD5 ổn định và không tương thích hoàn toàn với bucket Iceberg production.

### Stretch S1 — Nâng v2 → v3

Bảng ban đầu ở format v2 chứa tám dòng. Sau `upgrade_to_v3`, hàm xóa logic `CHUNK-SLA-04B` và đọc cả snapshot trước lẫn sau xóa. Kết quả: format hiện tại **3**, snapshot cũ **8 dòng**, snapshot mới **7 dòng**, có `_row_id` và có file `puffin/dv-*.json`.

Hai test stretch đạt. Kiểm tra bổ sung xác nhận hiệu hai tập chunk ID chính xác là `CHUNK-SLA-04B` và bảy row ID còn lại là duy nhất. Sidecar là JSON mô phỏng deletion vector, không phải file Puffin binary chuẩn. File SQL DuckDB trong tài liệu được dùng để đối chiếu khái niệm; không chạy DuckDB SQL hoặc kết nối REST Catalog thực tế.

## 4. Quyết định kỹ thuật

Quyết định chính là dùng khóa **nội dung + model + dimension** cho việc tái sử dụng embedding, đồng thời giữ toàn bộ hàng vector cũ. Chỉ dùng `chunk_id` sẽ không phân biệt được một chunk có nội dung đã sửa. Chỉ dùng hash nội dung sẽ không phân biệt được vector của hai model hoặc hai dimension khác nhau.

Đầu vào là các chunk cần xử lý, các embedding đã có và cấu hình đích. Đầu ra gồm các hàng cũ cộng với những hàng thiếu khóa. Tập khóa giúp kiểm tra nhanh và tránh gọi embedder nhiều lần cho cùng nội dung/cấu hình trong một lượt.

Đánh đổi là danh sách vector tăng theo các phiên bản nội dung và cấu hình. Lab giữ các phiên bản này để minh họa chuyển đổi 64 sang 128 chiều. Hệ thống thực tế cần thêm chính sách lưu giữ và thu gom vector không còn được sử dụng. Bài không triển khai chính sách đó hoặc đánh giá chất lượng truy hồi.

## 5. Khó khăn và cách xử lý

Lỗi thực tế gặp khi cài dependency là `.venv` ban đầu dùng **Python 3.13.7**. Chạy lệnh cài `lab/config/requirements.txt` khiến pip lấy NumPy 2.0.2 dạng source và lỗi ở bước chuẩn bị metadata với thông báo `Unable to detect GNU compiler type`.

Cách xử lý là tạo lại cấu hình `.venv` bằng **Python 3.11.18** đã có trên máy, giữ nguyên requirements của đề. Cài lại thành công bằng wheel `numpy-2.0.2-cp311-cp311-win_amd64.whl`. Sau đó chạy lại FROZEN và smoke bằng chính `.venv`, rồi chạy các bộ core, stretch và biên/FROZEN để kiểm chứng code hoàn chỉnh. Không sửa phiên bản dependency hoặc checksum để vượt lỗi.

Một điểm cần chú ý khác là file vật lý phải được kiểm tra ngay sau từng bước delete, expire và cleanup. Nếu chỉ đo ở cuối, sẽ không có bằng chứng phân biệt ba giai đoạn. Các biến kết quả trong hàm M3 được ghi nhận đúng thời điểm để giữ được chuỗi quan sát này.

## 6. Tự đánh giá và sử dụng AI

### Đối chiếu rubric

| Tiêu chí | Kết quả tự kiểm | Điểm tối đa theo rubric |
|---|---|---:|
| CP1 / M1 | Manifest ghim snapshot; đọc được COD 1.5%/2.0%; không rollback | 25 |
| CP2 / M2 | Direct path đọc 8 dòng, chặn ghi; catalog ghi thành 9 dòng | 10 |
| CP3 / M3 | Đo đủ trạng thái sau delete, expire và cleanup | 25 |
| CP4 / M4 | Số lần gọi 8/2/8; giữ 18 hàng, có cả 64d và 128d | 25 |
| CP5 / M5 | Bốn file, bỏ qua ba file, trả đúng hai chunk COD | 15 |
| S1 | Hai test đạt; snapshot 8/7 dòng, row ID và sidecar | +5 riêng |

Các hành vi kỹ thuật đã kiểm tra khớp năm tiêu chí core và stretch. Bảng trên ghi điểm tối đa của tiêu chí, không phải điểm chấm chính thức. Điều kiện đạt theo rubric là ít nhất 75/100 và M1, M3, M4 đạt đầy đủ; TA còn đối chiếu code, bằng chứng và vấn đáp.

### Công cụ AI và phạm vi hỗ trợ

Đã sử dụng **Codex trong ChatGPT** để đọc đề, giải thích yêu cầu, triển khai các TODO 1–7 trong `template.py`, xử lý môi trường Python, thực thi chương trình và kiểm thử, lưu output thực tế, đối chiếu kết quả và soạn báo cáo này. Báo cáo có hỗ trợ AI; không trình bày phần triển khai do AI hỗ trợ thành công việc hoàn toàn tự làm.

## 7. Tài liệu tham khảo

- [README của bài](../../README.md): phạm vi, thiết lập và cấu trúc repo.
- [Student Guide](../../docs/student_guide.md): trình tự triển khai M1–M5 và S1.
- [Checkpoints](../../docs/CHECKPOINTS.md), [Rubric](../../docs/RUBRIC.md), [Quy định](../../docs/RULES.md), [Hướng dẫn nộp](../../docs/SUBMISSION.md).
- [Engine mô phỏng được cấp](../../lab/src/lakehouse_engine.py): các API catalog, snapshot, delete, pruning và embedder.
- [SQL tham khảo DuckDB](../../docs/references/duckdb/iceberg_duckdb_reference.sql): đối chiếu khái niệm, không dùng làm bằng chứng đã chạy DuckDB.
- Các log và JSON kết quả trong mục 3. Không tra cứu tài liệu bên ngoài repo khi soạn báo cáo này.
