# Báo cáo Lab 21: truy vấn vector trong phê duyệt thẻ

Họ tên: Hồ Anh Tú · MSSV: 2A202603811 · Mã `--team`: `hv2A202603811`

Máy đo: Intel Core i7-1195G7, 4 lõi/8 luồng, RAM 16 GB, Windows 11; dùng `compose.yaml` cùng `compose.small.yaml`. Các phép đo là dữ liệu mô phỏng Cohere/PaySim. Số liệu lấy từ các tệp `results/` được dẫn tại từng mục; không suy rộng số đo thành cam kết production.

## Phần A: ngân sách SLO

**A1.** Phân bổ thiết kế (ước lượng, tổng 100 ms): mạng và gateway 10 ms; rule/risk feature 15 ms; truy vấn vector 25 ms; mô hình gian lận 30 ms; ghi quyết định/log 10 ms; dự phòng 10 ms. Giới hạn vector ở p99 ≤25 ms để phần đuôi không chiếm hết ngân sách của các bước kế tiếp. Trung bình có thể che các yêu cầu chậm; p99 giới hạn độ trễ của gần như toàn bộ yêu cầu và phù hợp hơn với trải nghiệm giờ cao điểm.

**A2.** Exact PaySim (`fraud.csv`, hai dòng `index=none`): p50 10,875/10,321 ms, p99 17,512/15,253 ms. Ở tập 70 nghìn dòng × 10 chiều trong bài, exact đáp ứng ngân sách truy vấn 25 ms trên máy đo; chưa có ANN bắt buộc ở quy mô này. Ngoại suy tuyến tính thô từ lượt p99 15,253 ms cho ngưỡng 25 ms là khoảng 115 nghìn dòng; đây chỉ là ước lượng vì cache, chiều vector và phân phối dữ liệu làm chi phí không tuyến tính.

**A3.** `ramp.csv` có lượt lỗi ở concurrency 1–8 (không dùng để kết luận). Ở lượt hợp lệ, QPS đạt 1.483 tại conc=4, 1.948 tại 8, 1.832 tại 16, 2.038 tại 32 và giảm còn 1.542 tại 64; p99 tăng từ 8,62 ms (4) lên 12,4 (8), 25,35 (16), 49,42 (32), 202,52 (64). Đầu gối thực dụng khoảng 8–16 client: sau đó p99 tăng nhanh và QPS gần bão hòa. Little: L=X×R lần lượt 4,00; 8,01; 16,01; 32,04; 64,19, xấp xỉ conc. Ước lượng sơ bộ để phục vụ 2.000 TPS với p99≤25 ms: dùng năng lực ở conc=8 khoảng 1.948 QPS nên cần ceil(2000/1948)=2 replica tương đương; đây là phép chia tải lý tưởng, chưa đo phối hợp nhiều replica và headroom vận hành.

## Phần B: index và đánh đổi

**B1.** `sweep.csv` và `state.json`; các build cũ không ghi đủ tuỳ chọn nên `--opt` ghi “mặc định/không lưu trong CSV”, không suy đoán. Điểm rẻ nhất đạt recall≥0,90:

| Engine     |                       Build (s) | Dung lượng (MB) |                  RAM (MB) | `--set`      | Recall | QPS (conc=8) |
| ---------- | ------------------------------: | --------------: | ------------------------: | ------------ | -----: | -----------: |
| pg-hnsw    |                73,3 (build mới) |           371,1 | chưa thu được ở sweep mới | ef_search=20 | 0,9041 |      1.806,9 |
| pg-halfvec | 193,7 (đo cũ); 56,3 (build mới) |     index 185,6 |             666,1 (đo cũ) | ef_search=20 | 0,9024 |      3.353,1 |
| qd-int8    |                            30,9 |           402,0 |                     489,8 | ef=32        | 0,9044 |      2.076,0 |

Ở sweep pg-halfvec, các trường hợp lặp ef_search=40 cho QPS 2.481,2 / 2.304,0 / 2.263,1, recall đều 0,9536; khoảng dao động QPS 218,1 (9,2% so với trung bình 2.349,4), recall không đổi ở độ chính xác lưu trong CSV. Cần coi chênh lệch QPS nhỏ hơn khoảng 10% là không thuyết phục trên ba lần đo này; đây là tiêu chuẩn thực dụng của mẫu nhỏ, không phải kiểm định thống kê. HNSW float32 có kích thước chỉ mục 371,1 MB so với halfvec 185,6 MB (giảm xấp xỉ 50%); giảm I/O/bộ nhớ có thể tăng QPS, nhưng có sai số lượng tử hoá. Halfvec build cũ 193,7 s và build mới 56,3 s chênh lớn, cho thấy biến động môi trường/trạng thái; không dùng hai lượt đó để tuyên bố tốc độ build ổn định. VectorChord có sweep lịch sử nhưng lượt build gần nhất không hoàn tất/không ghi state; vì vậy không dùng làm so sánh build đáng tin.

**B2.** Lặp pg-halfvec, ef_search=40: QPS 2.481,2 / 2.304,0 / 2.263,1; recall 0,9536 cả ba. Dải QPS 218,1, khoảng 9,2% trung bình; do đó khác biệt nhỏ hơn khoảng 10% cần lặp thêm trước khi kết luận. Nguồn `sweep.csv`, ba dòng 2026-12-08 22:49.

**B3.** PaySim (`fraud.csv`; p50/p99 ms):

| Index / tham số    | Recall@10 |   Fill | Catch@1% |    AUC |                    p99 |
| ------------------ | --------: | -----: | -------: | -----: | ---------------------: |
| none / exact       |    1,0000 | 1,0000 |   0,8915 | 0,9796 | 15,253 (lượt mới nhất) |
| HNSW m16 / ef=5    |    0,4863 | 0,5006 |   0,8820 | 0,9686 |                  1,317 |
| HNSW m16 / ef=40   |    0,9690 | 1,0000 |   0,8873 | 0,9793 |                  1,542 |
| HNSW m4 / ef=5     |    0,4431 | 0,5003 |   0,8573 | 0,9620 |                  0,947 |
| IVFFlat / probes=1 |    0,8742 | 1,0000 |   0,8939 | 0,9781 |                  0,949 |

- **B3a.** HNSW ef nhỏ trả thiếu hàng: fill ≈0,5 dù không exception. Theo dõi fill/độ đầy top-k, recall và catch@1%, không chỉ lỗi truy vấn.
- **B3b.** So với exact, HNSW m16 ef=5 giảm recall 0,5137 nhưng catch chỉ giảm 0,0095; m4 ef=5 giảm recall 0,5569 và catch giảm 0,0342. Neighbor recall đo độ giống hình học, còn catch đo khả năng bắt fraud ở ngưỡng false-positive cố định; hai mục tiêu không đồng nhất.
- **B3c.** Exact ở tập nhỏ cho chuẩn đối chiếu nhưng chi phí tăng theo số vector/chiều; ở 100 triệu dòng, quét toàn bộ mỗi truy vấn khó đáp ứng p99 và tài nguyên, nên ANN hoặc phân vùng/thu hẹp ứng viên cần được đánh giá. Đây là lập luận độ phức tạp, chưa phải phép đo 100 triệu.
- **B3d.** Fraud rate theo tuần trong thống kê PaySim tăng từ 0,00225/0,00149 ở tuần 0–1 lên 0,01881/0,02815 ở tuần 3–4 (`bank-prepare` output; bảng tạo bởi lab). Thay đổi phân phối làm láng giềng và ngưỡng lệch; cần giám sát drift, đánh giá theo cửa sổ thời gian và cập nhật index/model. Tươi dữ liệu cũng bị ràng buộc bởi insert lag, không chỉ chất lượng offline.

## Phần C: lọc chi nhánh và RLS

`branch.csv` (k=10, ef=40; fill/recall/p99 ms/foreign rows):

| Share | Chế độ                     |  Fill |          Recall |            p99 | Foreign | Planner       |
| ----: | -------------------------- | ----: | --------------: | -------------: | ------: | ------------- |
|   10% | post-filter                | 0,388 |           0,381 |          0,855 |       0 | HNSW          |
|   10% | iterative-strict / relaxed | 1,000 | 0,9597 / 0,9643 |  1,341 / 1,497 |       0 | HNSW          |
|   10% | exact-btree                | 1,000 |           1,000 |          15,78 |       0 | bitmap + sort |
|    1% | post-filter                | 0,045 |          0,0447 |          1,061 |       0 | HNSW          |
|    1% | iterative-strict / relaxed | 1,000 |   0,939 / 0,967 | 179,14 / 8,027 |       0 | HNSW          |
|    1% | exact-btree                | 1,000 |           1,000 |           3,39 |       0 | bitmap + sort |
|  0,2% | mọi chế độ                 | 1,000 |           1,000 |     0,871–6,13 |       0 | bitmap + sort |

- **C1.** Ước lượng ngây thơ ef×share ở ef=40: 4 ứng viên cho chi nhánh 10%, 0,4 cho 1%, 0,08 cho 0,2%. Post-filter quan sát fill 0,388 / 0,045 / 1,000; trường hợp nhỏ 0,2% chuyển sang exact nên đủ hàng. “Không có foreign row” chỉ kiểm soát lộ dữ liệu, không chứng minh đủ top-k hay recall; post-filter có thể trả thiếu mà vẫn an toàn.
- **C2.** Planner dùng HNSW ở share 10% và 1%, nhưng chọn bitmap B-tree + sort ở 0,2%. Exact B-tree tại 10% có p99 15,78 ms; tại 1% là 3,39 ms và 0,2% là 0,893 ms. Quy tắc thực nghiệm: với nhánh rất nhỏ, lọc bằng B-tree rồi sort chính xác rẻ hơn ANN hậu lọc; ngưỡng cần benchmark trên tải thật.
- **C3.** Ở 1%, strict giữ thứ tự nhưng p99 179,14 ms, relaxed 8,027 ms nhưng phải sort lại kết quả ngoài để đảm bảo thứ tự toàn cục. Recall lần lượt 0,939 và 0,967. Ở 10%, p99 1,341/1,497 ms. Iterative scan cải thiện fill so post-filter nhưng có tail cost phụ thuộc độ chọn lọc.
- **C4.** `leak-20261208-225910.json` có 8 probe; mọi phép thử đúng kỳ vọng (pass=true). Các tình huống lộ được cố ý phát hiện: session branch còn sót qua pool 17.605 foreign rows; view superuser 178.136; SECURITY DEFINER top-k 8; BYPASSRLS ETL 178.136. Cách giảm rủi ro/CI: đặt branch bằng `SET LOCAL` trong transaction và test request kế tiếp bị thiếu context; view `security_invoker=true` và test cả owner/non-owner; hàm mặc định SECURITY INVOKER, cấm/duyệt SECURITY DEFINER và test chéo tenant; hạn chế BYPASSRLS, audit role đặc quyền và test bằng role ứng dụng. Các regression test phải khẳng định foreign_rows=0 cho role ứng dụng.
- **C5.** Qdrant phải nhận filter `branch_id` trong từng truy vấn; payload index cho phép lọc trước/đồng thời truy vấn vector. Trade-off là duy trì payload/index và đường phân quyền riêng. Ở 1%, 1.864 điểm thấp hơn full_scan_threshold khoảng 2.560 nên Qdrant dùng exact payload-index scan; ở 10% dùng filtered HNSW (`branch.csv`). Không được dựa vào filter phía ứng dụng sau khi nhận kết quả.

## Phần D: tải cao điểm và giới hạn bằng chứng

Hai lượt race đã chạy (`leaderboard.csv`, hai tệp `race-hv2A202603811-*.json`). `pg-halfvec`/ef_search=40: QPS 1.173,6, p99 49,22 ms, recall 0,955, lỗi 0, ghost 0, write ratio 0,77, insert lag p99 35,385 s, erasure lag p99 35,364 s; trượt p99, freshness, writes_kept_up. `qd-int8`/ef=64: QPS 1.217,8, p99 41,61 ms, recall 0,9505, ghost 0, write ratio 0,996, insert lag p99 0,292 s, erasure lag p99 0,462 s; trượt p99 và no_errors (3 client khởi động sau khi cửa sổ đo bắt đầu). `race-config.json` chọn đúng dòng `qd-int8` của leaderboard vì nhiều điều kiện đạt hơn và độ tươi tốt hơn, nhưng **không có lượt nào đạt đủ SLO**. Tập dượt halfvec ở conc=8 (`churn-pg-halfvec-20261209-012619.json`) có p99 13,49 ms và insert lag 0,197 s; tải race conc=16 cho kết quả kém hơn rõ rệt. Không có bằng chứng đạt SLO trên máy này hoặc máy giảng viên.

Năm nhận định để kiểm chứng khi có race: (1) tăng concurrency từ 8 lên 16 có thể tăng QPS nhưng p99 có thể vượt 25 ms (`ramp.csv`); (2) ef_search=40 cho recall 0,9536 và QPS 2.263–2.481 trong sweep halfvec; (3) branch 1% dùng iterative strict có p99 179,14 ms, nên nhánh nhỏ cần planner/exact phù hợp (`branch.csv`); (4) churn halfvec giữ recall 0,955 và insert lag 0,197 s nhưng mới ở conc=8; (5) xóa không ghost trong phép thử, nhưng phải đối chiếu erasure lag và write ratio dưới tải race trước kết luận (`churn-pg-halfvec-20261209-012619.json`).

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất có điều kiện:** ưu tiên pgvector trong Postgres hiện hữu cho luồng cần RLS, audit và backup tích hợp; chỉ tách Qdrant khi lợi ích benchmark đủ bù thêm một hệ thống cần vận hành và kiểm soát riêng. Đây là đề xuất từ lab mô phỏng, chưa phải phê duyệt production.

1. **Số đo:** PaySim exact p99 15,253 ms; halfvec ef=40 sweep recall 0,9536, QPS 2.263–2.481; fraud catch@1% 0,8873 ở HNSW m16/ef40; branch 1% iterative relaxed fill=1, recall=0,967, p99=8,027 ms. Nguồn `fraud.csv`, `sweep.csv`, `branch.csv`.
2. **Cô lập chi nhánh:** dùng RLS fail-closed và transaction-local context; kiểm tra cả pool reuse, view, hàm đặc quyền, BYPASSRLS. Leak probe chứng minh một số cấu hình đặc quyền có thể làm lộ chéo; CI phải chạy bằng role ứng dụng và assert 0 foreign rows. Rủi ro còn lại gồm cấu hình owner/role, connection pool và bản sao/backup.
3. **Dữ liệu/xóa:** vector giao dịch có thể liên kết cá nhân/giao dịch; việc phân loại pháp lý và thời hạn lưu phải do ngân hàng xác định theo Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 và Nghị định 356/2025/NĐ-CP (hiệu lực 01/01/2026 theo tài liệu lab), không tự suy ra ngoại lệ lưu. Dùng `customer_id` để xóa toàn bộ dòng/vector liên quan, đo p99 erasure lag; lab halfvec ghi 0,198 s trong churn. VACUUM thu hồi tuple chết nhưng không đồng nghĩa xóa ngay khỏi mọi backup/WAL; cần lịch lưu, purge và kiểm tra khôi phục phù hợp nghĩa vụ.
4. **Vận hành:** áp dụng yêu cầu TT 09/2020/TT-NHNN theo cấp độ và phân loại đã được tổ chức xác nhận: mã hóa thông tin thuộc diện bảo vệ, sao lưu/khôi phục thử, log tập trung, tài khoản dịch vụ riêng và quyền tối thiểu. Qdrant riêng sẽ cần thêm quản lý truy cập, mã hóa, sao lưu, giám sát và quy trình xóa độc lập. Tài liệu lab lưu ý chưa xác minh văn bản sửa đổi TT 09/2020, cần xác minh trước khi viện dẫn production.
5. **Rollback:** giữ ứng dụng đọc từ Postgres, chuyển traffic theo feature flag; khi lỗi, tắt đường vector mới, quay về truy vấn exact/luồng hiện hành, phục hồi snapshot/backup theo runbook đã thử. Thời gian rollback chưa được đo trong lab.
6. **Giới hạn:** Cohere là proxy văn bản, PaySim và chi nhánh là mô phỏng; không có dữ liệu thực, 100 triệu dòng, benchmark đa replica, kiểm thử DR hay race. Số liệu máy cá nhân không dự đoán thứ hạng/lượt chạy lại của giảng viên.

## Ghi chú dùng AI

Tôi sử dụng Codex để giải thích yêu cầu bài lab, hỗ trợ đọc lỗi và kết quả đo, kiểm tra phép tính, góp ý lập luận và soạn bản nháp báo cáo. Tôi đã đối chiếu từng số liệu được sử dụng với tệp tương ứng trong results/, kiểm tra lại các phép tính và tự rà soát, chỉnh sửa lập luận trước khi nộp. Các nhận định pháp lý trong báo cáo được đối chiếu với docs/LEGAL_NOTES.md, những vấn đề cần áp dụng vào thực tế vẫn cần kiểm tra văn bản chính thức và ý kiến bộ phận pháp chế. Tôi chỉ sử dụng dữ liệu mô phỏng của lab, không cung cấp dữ liệu khách hàng thật, key hoặc token cho Codex.
