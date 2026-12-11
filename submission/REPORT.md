# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Lương Đức Anh · MSSV: 2A202603931 · Mã học viên (`--team`): 2A202603931

Máy đo: ARM Neoverse-N1 (aarch64), 4 lõi, 22 GiB RAM, Oracle Linux Server 9.9, `compose.yaml` + `compose.small.yaml`. Podman rootless không có cpuset controller; Part D ghim lõi bằng `taskset`.

Số liệu dưới đây lấy từ các tệp trong `results/`; cấu hình sweep là trên tập Cohere 100K, không phải giao dịch thật. Các số chính ở cuối mỗi mục ghi đường dẫn và dòng CSV theo thứ tự dữ liệu.

## Phần A: ngân sách SLO

**A1.** Phân bổ ngân sách thiết kế cho 100 ms, tổng 100 ms:

| Bước | Ngân sách (ms) | Lý do |
|---|---:|---|
| Network/TLS | 15 | Dành chỗ cho round trip và biến động mạng nội bộ. |
| Parse xác thực và tra feature | 15 | Xử lý request và đọc feature không-vector. |
| Mô hình gian lận | 25 | Suy luận online. |
| Rule engine | 10 | Áp dụng luật quyết định. |
| Audit logging | 10 | Ghi sự kiện đồng bộ. |
| Tra vector | 25 | SLO của lab: p99 không quá 25 ms. |

SLO đặt trên p99 vì trung bình che giấu phần đuôi: ngay cả khi đa số giao dịch nhanh, 1% chậm có thể vượt 100 ms và rơi sang rà soát bất đồng bộ; trong khoảng đó quyết định gian lận đến muộn.

**A2.** Exact scan trên 70,119 giao dịch, 10 chiều: p50 = **13.812 ms**, p99 = **33.625 ms**. p99 đã vượt 25 ms ở quy mô này. Tuyến tính thô theo số dòng cho p99 khoảng 480 ms ở 1 triệu, 4.8 s ở 10 triệu, và 48 s ở 100 triệu dòng; đây chỉ là phép ngoại suy, chưa tính RAM, cache và băng thông. Nguồn: `results/fraud.csv`, dòng 2 (`index=none`).

**A3.** Đầu gối ở conc=4: 1,696.4 QPS, p99=5.86 ms. Từ đó throughput gần như bão hòa trong khi độ trễ tăng: conc=8: 1,687.3 QPS / 12.2 ms; conc=16: 1,744.5 / 23.99 ms; conc=32: 1,838.6 / 45.95 ms và 1 lỗi. Đây là closed-loop, nên sau đầu gối thêm client chủ yếu tạo hàng đợi. Kiểm Little (`L = QPS × mean_ms / 1000`) lần lượt xấp xỉ 1.00, 2.00, 4.00, 8.00, 16.01, 31.83 và 57.11 ở conc=1,2,4,8,16,32,64; điểm conc=64 có timeout/lỗi. Với 2,000 TPS, lấy mức đo dưới p99 25 ms là khoảng 1,744 QPS ở conc=16: `ceil(2000/1744)=2` replica tối thiểu, chưa có headroom hay failover. Nguồn: `results/ramp.csv`, dòng 2–8; `results/ramp.png`.

## Phần B: index và đánh đổi

**B1.** Điểm rẻ nhất trong sweep đạt recall ≥0.90:

| Engine | opt | Build (s) | Kích thước (MB) | RAM (MB) | set | Recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định | 108.7 | 371.1 | 856.3 | `ef_search=20` | 0.9016 | 2173.4 |
| pg-halfvec | mặc định | 106.5 | 185.6 | 856.4 | `ef_search=20` | 0.9017 | 1925.2 |
| pg-vchordrq | mặc định | 17.6 | 394.3 | 879.7 | `probes=10` | 0.9065 | 1603.5 |
| qd-int8 | mặc định | 11.0 | 989.0* | 549.1 | `ef=64` | 0.9512 | 1723.0 |

`*` Sweep ghi 989.0 MB; lần build/race sau ghi disk 637.0 MB, là một phép đo khác. Pareto: `results/pareto.png`. `halfvec` dùng 16-bit thay 32-bit mỗi thành phần nên kích thước xấp xỉ giảm một nửa (371.1 xuống 185.6 MB); QPS có thể tăng nếu footprint nhỏ hơn giảm áp lực băng thông/cache, dù điểm đo này ở ef=20 chậm hơn HNSW. VectorChord build nhanh hơn HNSW khoảng 6.2× (108.7/17.6), đổi lại tăng chi phí search khi recall cao; IVF cũng có thể cần huấn luyện lại nếu phân phối đổi và centroid lệch.

**B2.** Ba lần `pg-hnsw`, `ef_search=40`: recall đều 0.9537; QPS 1547.9, 1753.5, 1817.4, khoảng dao động 270 QPS (~16% so với mức thấp nhất). Vì vậy chênh lệch nhỏ hơn khoảng 270 QPS chưa đủ tin cậy từ ba lần đo này; cần lặp thêm để kết luận. Nguồn: `results/sweep.csv`, dòng 4–6.

**B3.** PaySim, k=10:

| Index | setting | recall | fill | catch@1% | AUC | p99 ms |
|---|---|---:|---:|---:|---:|---:|
| exact | exact | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 33.625 |
| HNSW m=16 | ef=5 | 0.4739 | 0.5006 | 0.8617 | 0.9629 | 0.624 |
| HNSW m=16 | ef=10 | 0.9411 | 1.0000 | 0.8652 | 0.9755 | 0.632 |
| HNSW m=4 | ef=10, build 1 | 0.7757 | 1.0000 | 0.8730 | 0.9768 | 4.736 |
| HNSW m=4 | ef=10, build 2 | 0.7071 | 1.0000 | 0.8526 | 0.9653 | 4.887 |
| HNSW m=4 | ef=10, build 3 | 0.8368 | 1.0000 | 0.8643 | 0.9648 | 4.074 |
| IVFFlat | probes=2 | 0.9769 | 1.0000 | 0.8917 | 0.9795 | 4.677 |

Nguồn: `results/fraud.csv`, dòng 2–3, 4, 14, 18, 22, 28.

- **B3a.** Với ef_search=5 và k=10, fill chỉ khoảng 0.50: danh sách ứng viên cạn trước khi đủ 10 hàng sau lọc; truy vấn vẫn thành công, không có SQL exception. Theo dõi `avg(returned_rows)/k` (fill rate) hoặc missing-neighbors ratio, không chỉ error rate và p99. HNSW m=16: fill 0.5006, 0.5005; m=4: 0.5002–0.5014.
- **B3b.** m=16, ef=10 đạt recall 0.9366–0.9411 và catch@1% 0.8652–0.8668. m=4, ef=10 dao động recall 0.7071–0.8368, catch 0.8526–0.8730. Recall giảm nhiều hơn catch vì các giao dịch gian lận có cụm gần nhau; score có trọng số `1/(d+0.001)` làm láng giềng gần nhất đóng góp mạnh. Mạng cần giám sát cả recall và catch@FPR: hai chỉ số trả lời câu hỏi kỹ thuật và nghiệp vụ khác nhau.
- **B3c.** Exact đã p99=33.625 ms trên 70K; HNSW/IVFFlat trong các cấu hình này ở khoảng 0.6–6 ms. Ngoại suy tuyến tính đến 100M (~1,400 lần số hàng) cho thấy exact không phù hợp trong ngân sách, dù benchmark chưa mô phỏng chính xác hệ thống production.
- **B3d.** `bank-prepare` ghi tỉ lệ gian lận tuần 0 là 0.00225, tuần 4 là 0.02815. Khi phân phối đổi, bộ nhớ cũ có thể bỏ sót mẫu mới; vì vậy yêu cầu freshness insert_lag_p99 ≤2 s là điều kiện riêng, không thể thay bằng recall trên snapshot tĩnh.

## Phần C: lọc theo chi nhánh và RLS

| Branch (share) | mode | fill | recall | p99 ms | foreign_rows | plan |
|---|---|---:|---:|---:|---:|---|
| 1 (9.78%) | post-filter | .390 | .369 | 4.582 | 0 | HNSW index scan |
| 1 (9.78%) | iterative-strict | 1.000 | .926 | 3.677 | 0 | HNSW index scan |
| 1 (9.78%) | iterative-relaxed | 1.000 | .937 | 4.885 | 0 | HNSW index scan |
| 1 (9.78%) | exact-btree | 1.000 | 1.000 | 23.354 | 0 | btree bitmap + sort |
| 1 (9.78%) | Qdrant | 1.000 | .9967 | 21.602 | 0 | filtered HNSW, 17,605 points |
| 18 (1.04%) | post-filter | .046 | .0437 | 4.757 | 0 | HNSW index scan |
| 18 (1.04%) | iterative-strict | 1.000 | .9107 | 21.928 | 0 | HNSW index scan |
| 18 (1.04%) | iterative-relaxed | 1.000 | .961 | 14.652 | 0 | HNSW index scan |
| 18 (1.04%) | exact-btree | 1.000 | 1.000 | 6.713 | 0 | btree bitmap + sort |
| 18 (1.04%) | Qdrant | 1.000 | 1.000 | 15.484 | 0 | payload exact, 1,864 points |
| 95 (0.20%) | exact-btree | 1.000 | 1.000 | 1.355 | 0 | btree bitmap + sort |
| 95 (0.20%) | Qdrant | 1.000 | 1.000 | 13.459 | 0 | payload exact, 358 points |

Nguồn: `results/branch.csv`, các dòng tương ứng theo thứ tự bảng; tệp có 21 dòng dữ liệu.

- **C1.** Với ef=40, kỳ vọng thô là 40×0.0978=3.91 kết quả (fill 0.391), đo được 0.39; ở 1.04%, 40×0.0104=0.416 (fill 0.042), đo được 0.046. Nhân viên nhánh 1% có thể nhận 0–1 hàng thay vì 10, làm sai score dù foreign_rows=0. Kiểm tra không rò chéo không phát hiện trả thiếu.
- **C2.** Nhánh 95 (0.20%) dùng btree bitmap + sort trong mọi mode Postgres; fill/recall=1, p99 1.355–11.293 ms. Ở nhánh 1, exact-btree p99=23.354 ms so với iterative-strict 3.677 ms. Quy tắc ban đầu: exact btree cho branch nhỏ khi lọc ít hàng; iterative HNSW cho branch lớn hơn, xác nhận lại theo p99 và recall khi phân phối thật.
- **C3.** Strict cho fill=1, recall .926/.9107, p99 3.68/21.93 ms; relaxed cho fill=1, recall .937/.961, p99 4.89/14.65 ms (nhánh 1 / 18). Relaxed cho phép thứ tự gần đúng; truy vấn phải materialize ứng viên rồi có outer `ORDER BY d + 0` để tính lại thứ tự cuối cùng (`vlab/txstore.py`, dòng 148–150). Nếu bỏ bước đó, thứ tự top-k có thể không đúng theo khoảng cách và loại mất match gần hơn.
- **C4.** Tám probe trong `results/leak-20261208-180815.json`:

| Probe | Rows seen | foreign | Ý nghĩa / kiểm thử CI đề xuất |
|---|---:|---:|---|
| analyst + SET LOCAL | 1,864 | 0 | Đường an toàn; assert đúng branch và 0 foreign. |
| analyst quên branch | 0 | 0 | Fail closed; assert count(*)=0. |
| pool giữ session SET | 17,605 | 17,605 | Rò request trước; dùng transaction-local context, test tái dùng connection A→B và assert B chỉ thấy B. |
| view superuser, invoker=false | 180,000 | 178,136 | Owner bypass RLS; dùng `security_invoker=true`, test view dưới analyst và assert 0 foreign. |
| view security_invoker=true | 1,864 | 0 | Đã sửa; giữ regression test trên. |
| SECURITY DEFINER top-k | 10 | 8 | Owner bỏ RLS; chuyển INVOKER hoặc kiểm quyền branch trong hàm, test gọi với branch B và assert 0 foreign. |
| SECURITY INVOKER top-k | 2 | 0 | Đã sửa; giữ regression test trên. |
| role BYPASSRLS etl_job | 180,000 | 178,136 | Bypass có chủ đích; loại khỏi role ứng dụng, audit grants và assert app role không có `rolbypassrls`. |

Các probe đánh dấu `pass` trong JSON nghĩa là hành vi kỳ vọng của probe được tái hiện, kể cả khi probe cố ý chứng minh đường rò.
- **C5.** Qdrant chọn filtered HNSW ở nhánh 9.78% (17,605 ≥ ngưỡng khoảng 2,560) và payload-index exact scan ở 1.04% (1,864) / 0.20% (358). Điều này cùng hướng với exact-btree cho nhóm rất nhỏ và ANN cho nhóm lớn. Vì Qdrant không có Postgres RLS, API gateway phải lấy `branch_id` từ JWT đã xác minh và tự chèn filter bắt buộc (hoặc tách collection theo nhánh). Gateway tạo thêm thành phần tin cậy cần vận hành/giám sát; collection riêng tăng chi phí quản trị và blast radius khi cấu hình sai.

## Phần D: cuộc đua giờ cao điểm

Dòng được chọn: `results/leaderboard.csv`, dòng 2; JSON: `results/race-2A202603931-qd-int8-20261208-185730.json`. Cấu hình khớp là `qd-int8`, opt mặc định, `ef=64`. Kết quả: 1,530.9 QPS, recall 0.9519, p99 25.79 ms, 0 lỗi, 0 ghost, write_ratio 0.996, insert lag p99 0.103 s, erasure lag p99 0.096 s. Năm trong sáu kiểm tra đạt; **p99 trượt 25 ms nên `slo_met=False`**.

1. Ở 16 clients, ramp đạt 1,744.5 QPS nhưng p99=23.99 ms, sát giới hạn; tăng thêm client làm queue tăng (32 clients p99=45.95 ms), nên race p99=25.79 ms là rủi ro thực. (`results/ramp.csv`, dòng 6–8; race JSON `checks.p99`.)
2. `qd-int8 ef=64` cho recall 0.9512 và 1,723 QPS trong sweep, còn ef=32 chỉ recall 0.9027, 1,340.9 QPS; ef=64 là điểm có recall dư hơn ngưỡng. (`results/sweep.csv`, dòng 35–36.)
3. Trên PaySim, HNSW m=16 ef=10 đạt catch@1%=0.8652–0.8668 ở recall 0.9366–0.9411; recall và catch không trùng nhau, nên tôi theo dõi cả hai. (`results/fraud.csv`, dòng 4, 8.)
4. Post-filter ở nhánh 1.04% chỉ fill 0.046 dù không có foreign row; production cần iterative scan hoặc exact filter tùy branch size. (`results/branch.csv`, dòng 8–14.)
5. Leak probes tái hiện rò qua pool (17,605 foreign rows), view superuser (178,136) và SECURITY DEFINER (8/10 top-k); race không đo được an toàn này, vì vậy branch context và quyền phải có regression tests độc lập. (`results/leak-20261208-180815.json`, probes 3, 4, 6.)

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất: Postgres sẵn có với pgvector, RLS và iterative scan**, vì giữ vector cùng lineage/xóa, backup và kiểm soát truy cập hiện hữu. Trước triển khai phải cải thiện p99 race: cấu hình hiện tại đạt recall=.9519, QPS=1,530.9 nhưng p99=25.79 ms nên chưa đạt SLO. Sweep `qd-int8 ef=64` đo recall=.9512/QPS=1,723; PaySim HNSW m16 ef10 catch@1%=.8652–.8668; fill ở branch 1.04% với post-filter chỉ .046, còn iterative scan đủ 1.00. Các số này thuộc dataset/môi trường lab, không dự báo production trực tiếp.

Phân nhánh bằng RLS fail-closed, `FORCE ROW LEVEL SECURITY`, role ứng dụng NOBYPASSRLS, transaction-local branch context, và iterative scan để đủ k. Đã thử pool session leak, view owner/superuser, SECURITY DEFINER và BYPASSRLS; production vẫn có rủi ro từ cấu hình role, luồng ETL, connection pool và thay đổi schema, cần audit grants, CI kiểm foreign rows và kiểm thử theo từng role. Qdrant cần gateway tin cậy tự áp branch filter hoặc collection tách riêng, đồng nghĩa thêm một ranh giới bảo mật và vận hành.

Theo ghi chú pháp lý của lab: NĐ 356/2025/NĐ-CP Điều 4 khoản 1 điểm k và khoản 2 xếp dữ liệu giao dịch/thẻ vào dữ liệu nhạy cảm, cần hạn chế quyền và có quy trình bảo vệ; Điều 5 khoản 4 quy định phản hồi yêu cầu trong 02 ngày làm việc và thực hiện trong 20 ngày (có trường hợp khác theo ghi chú). Luật 91/2025/QH15 Điều 4 khoản 1 điểm d ghi nhận quyền yêu cầu xóa; Điều 14 khoản 1–3, 5 nêu trường hợp, biện pháp an toàn và thông báo khi không thể xóa vì lý do chính đáng; Điều 19 khoản 1 điểm b và Điều 14 khoản 2 liên quan ngoại lệ xử lý. Điều 2 khoản 1 và Điều 12 khoản 1 phân biệt khử nhận dạng với mã hóa; embedding có còn nhận diện được khách hay không cần đánh giá, không mặc định. Kỹ thuật nên xóa theo `customer_id` qua lineage, chặn truy vấn ngay, xóa vật lý/compaction và kiểm ghost=0. Lab erasure lag p99=.096 s, thấp hơn mốc 20 ngày, nhưng lag truy vấn không tự chứng minh dữ liệu đã được xóa an toàn khỏi mọi bản sao. VACUUM/segment optimization và backup retention cần nằm trong quy trình có kiểm soát, theo Điều 14 khoản 3; không quyết định thay ngân hàng ngoại lệ lưu hồ sơ nào áp dụng. Các quy định hết hiệu lực không được dùng làm căn cứ hiện hành.

Với TT 09/2020/TT-NHNN, tổ chức cần tự phân loại cấp độ theo Điều 5, loại thông tin theo Điều 4 và nghĩa vụ bảo vệ/mã hóa theo Điều 8; đáp ứng backup/restore (Điều 22), log (Điều 26), tài khoản dịch vụ/quản trị tối thiểu quyền (Điều 28, 30). Chọn Qdrant thứ hai sẽ thêm hệ thống stateful phải đưa vào phạm vi phân loại, kiểm soát truy cập, backup, log, khôi phục và kiểm thử. Các sửa đổi sau 2020 chưa được xác minh trong tài liệu lab.

Rollback: giữ cấu hình/index trước đó đến khi canary đạt p99, catch@1% và fill; chuyển truy vấn về index cũ, rồi rebuild/restore nếu cần. Mục tiêu vận hành đề xuất là chuyển luồng trong 15 phút; số này là mục tiêu thiết kế, chưa được đo trong lab. Bằng chứng có giới hạn: PaySim mô phỏng; Cohere 100K là Wikipedia difficulty proxy, 100K vừa RAM; tải closed-loop làm tail thấp hơn open-loop do coordinated omission; CPU pinning, rootless Podman và tiến trình khác ảnh hưởng kết quả. Luật và cấp độ cuối cùng phải được đối chiếu văn bản chính thức và quyết định nội bộ.

## Ghi chú dùng AI

Đã dùng Codex để đọc hướng dẫn, đối chiếu trực tiếp CSV/JSON trong `results/`, diễn giải số liệu và soạn bản báo cáo; môi trường benchmark được chạy trước đó bằng `lab.py` trong rootless Podman. Các giá trị được kiểm lại với file nguồn nêu cạnh từng mục. Chưa chạy lại benchmark trong lượt soạn này. `python3 -m labkit` được dùng để kiểm tra hình thức submission.
