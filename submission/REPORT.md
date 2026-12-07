# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: _(điền)_ · MSSV: _(điền)_ · Mã học viên (`--team`): _(điền)_

Máy đo: CPU _(điền)_, số lõi _(điền)_, RAM _(điền)_, hệ điều hành _(điền)_, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): _(điền)_

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ |
| Tra vector | ≤ 25 (p99) | _(điền)_ |

Vì sao SLO đặt trên p99 chứ không phải trung bình: _(điền)_

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): _(điền)_. Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: _(điền)_

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png`: _(điền)_. Kiểm `L=X*R` so với `conc`: _(điền)_. Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: _(điền)_

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| Engine | Build | Build (s) | Dung lượng (MiB) | RAM container (MiB) | Điểm đầu tiên đạt recall ≥ 0,90 trong sweep | Recall@10 | QPS (8 client) |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định | 162,7 | 371,1 | 890,0 | ef_search=20 | 0,9040 | 621,5 |
| pg-vchordrq | mặc định | 38,2 | 394,4 | chưa đo được | probes=10 | 0,9028 | 511,9 |
| qd-int8 | mặc định | 18,1 | 755,0 | 521,1 | ef=32 | 0,9038 | 446,0 |

Bảng dùng lượt sweep đầu của mỗi engine trong `results/sweep.csv`. Biểu đồ ở `results/pareto.png`. PostgreSQL báo kích thước index, Qdrant báo dung lượng trên đĩa của collection. Mỗi hàng trong bảng ghi 8 lỗi ở phép đo tải. Recall được đo riêng với một client. Docker không trả số liệu bộ nhớ lúc build VectorChord.

VectorChord build nhanh hơn HNSW khoảng 4,26 lần, với index lớn hơn 23,3 MiB trên cùng bảng 95.000 vector. Lab chưa đo halfvec trên máy này.

**B2.** Ba lần lặp pg-hnsw, ef_search=20, 8 client (19:44:40 đến 19:45:19 trong `results/sweep.csv`) đạt 624,4, 879,8 và 934,8 QPS. Recall cả ba lần bằng 0,9040. Khoảng dao động quan sát là 310,4 QPS. Cả ba lượt ghi 8 lỗi. Cần đo lại dưới tải ổn định để ước lượng mức chênh lệch đáng tin giữa các engine.

**B3.** Các điểm đối chiếu trên PaySim. Toàn bộ 24 dòng đo nằm trong `results/fraud.csv`.

| Index và tham số | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) |
|---|---:|---:|---:|---:|---:|
| exact | 1,0 | 1,0 | 0,8915 | 0,9796 | 76,275 |
| m=16 · hnsw.ef_search=5 · build 1 | 0,487 | 0,5005 | 0,8875 | 0,9679 | 7,329 |
| m=16 · hnsw.ef_search=40 · build 1 | 0,9669 | 1,0 | 0,8895 | 0,9791 | 6,984 |
| m=4 · hnsw.ef_search=5 · build 1 | 0,4492 | 0,5003 | 0,8716 | 0,9629 | 4,747 |
| m=4 · hnsw.ef_search=40 · build 1 | 0,8627 | 1,0 | 0,8838 | 0,9776 | 5,262 |
| m=16 · hnsw.ef_search=5 · build 2 | 0,4831 | 0,5005 | 0,8747 | 0,9636 | 3,985 |
| m=4 · hnsw.ef_search=5 · build 2 | 0,4371 | 0,5004 | 0,8281 | 0,9437 | 4,467 |
| m=4 · hnsw.ef_search=40 · build 2 | 0,8538 | 1,0 | 0,8652 | 0,9682 | 5,078 |
| lists=265 · ivfflat.probes=1 | 0,8797 | 0,9988 | 0,8917 | 0,9776 | 2,824 |
| lists=265 · ivfflat.probes=32 | 1,0 | 1,0 | 0,8915 | 0,9796 | 18,231 |

**B3a.** Với k=10 và ef_search=5, HNSW chỉ có ngân sách tìm kiếm khoảng năm ứng viên. Cả bốn lần build đều trả khoảng một nửa số hàng yêu cầu. Truy vấn vẫn hoàn tất. Khi vận hành, cần theo dõi cả fill và tỷ lệ truy vấn trả dưới k hàng, phân nhóm theo index và chi nhánh.

**B3b.** So với exact, ở m=16 và ef_search=5, recall giảm khoảng 51 điểm phần trăm trong cả hai lần build. Catch giảm lần lượt 0,40 và 1,68 điểm phần trăm. Ở m=4 và cùng ef_search, catch giảm 1,99 và 6,34 điểm phần trăm. Điểm gian lận ưu tiên hàng xóm gần theo khoảng cách nên thiếu một hàng xóm có thể ảnh hưởng ít hoặc nhiều tùy nhãn và trọng số của nó. Khoảng dao động giữa các lần build cho thấy cần theo dõi cả recall và catch ở cùng mức báo động giả.

**B3c.** Exact trên 70.119 dòng mất 76,275 ms ở p99 với một client. IVFFlat với 32 probes cho recall 1,0000 sau làm tròn, cùng catch 0,8915 và p99 18,23 ms. Với 100 triệu dòng, quét toàn bảng sẽ phải xét khoảng 1.426 lần số vector hiện tại cho mỗi truy vấn. Độ trễ ở quy mô đó cần đo lại vì còn phụ thuộc RAM, băng thông và tải ghi.

**B3d.** Thống kê đầu vào do bank-prepare sinh trong `data/paysim/paysim-stats.json` cho thấy tỷ lệ gian lận của TRANSFER và CASH_OUT ở tuần 0 là 0,225%, tuần 4 là 2,815%. Sự thay đổi tỷ lệ này chưa cho biết catch giảm bao nhiêu. Có thể kiểm tra bằng cách so catch@1% theo tuần giữa bộ nhớ cố định và bộ nhớ cập nhật. Insert lag ở CP4 đo thời gian ca mới trở nên tra được.

## Phần C: lọc theo chi nhánh và RLS

Đo 300 truy vấn trên 180.000 hàng với k=10 và ef=40. Cả 21 tổ hợp đều ghi 0 hàng sai chi nhánh. Mỗi ô dưới đây lần lượt ghi **fill / recall / p99 (ms)**. Số đầy đủ và cột plan nằm trong `results/branch.csv`.

| Chế độ | Chi nhánh 1 (9,781%) | Chi nhánh 18 (1,036%) | Chi nhánh 95 (0,199%) |
|---|---|---|---|
| post-filter | 0.391 / 0.3713 / 6.564 | 0.043 / 0.0417 / 13.618 | 1.0 / 1.0 / 3.362 |
| iterative-strict | 1.0 / 0.9093 / 6.934 | 1.0 / 0.8903 / 59.302 | 1.0 / 1.0 / 4.314 |
| iterative-relaxed | 1.0 / 0.9167 / 4.964 | 1.0 / 0.9433 / 14.513 | 1.0 / 1.0 / 12.359 |
| exact-btree | 1.0 / 1.0 / 38.841 | 1.0 / 1.0 / 7.746 | 1.0 / 1.0 / 5.291 |
| rls | 0.391 / 0.3713 / 16.124 | 0.043 / 0.0417 / 46.224 | 1.0 / 1.0 / 48.801 |
| rls-iterative | 1.0 / 0.9093 / 27.914 | 1.0 / 0.8903 / 74.957 | 1.0 / 1.0 / 23.942 |
| qdrant | 1.0 / 1.0 / 10.685 | 1.0 / 1.0 / 7.777 | 1.0 / 1.0 / 15.643 |

**C1.** Với giả định ứng viên HNSW phân bố như toàn bảng, fill ước tính bằng min(1, 40 × tỷ lệ chi nhánh / 10). Hai chi nhánh lớn hơn cho kỳ vọng 0,391 và 0,041, gần với post-filter thực đo 0,391 và 0,043. Ở chi nhánh 18, truy vấn chỉ trả trung bình 0,43 hàng dù yêu cầu 10. Kiểm tra cô lập cần đi cùng kiểm tra fill.

**C2.** Ở chi nhánh 95, planner dùng btree bitmap + sort nên fill và recall đều bằng 1. Ước tính HNSW ở C1 không áp dụng cho đường này. Exact-btree cho p99 5,29 ms ở chi nhánh nhỏ nhất nhưng lên 38,84 ms ở chi nhánh lớn nhất. Nên đo theo số hàng thực sự khớp bộ lọc để chọn giữa exact trong chi nhánh và ANN có quét tiếp.

**C3.** Ở chi nhánh 18, strict và relaxed đều lấp đầy top-10. Recall lần lượt là 0,8903 và 0,9433. Strict duy trì thứ tự khoảng cách khi quét. Relaxed cho phép lệch thứ tự trong lúc tìm ứng viên nên cần sắp lại theo khoảng cách ở truy vấn ngoài trước khi hiển thị. Mỗi p99 trong bảng dựa trên một lượt 300 truy vấn.

**C4 (một phần).** Kiểm tra đọc bằng role analyst trên cùng một kết nối, lần lượt mở giao dịch mới với ngữ cảnh trống, chi nhánh 18, ngữ cảnh trống, chi nhánh 95. Số hàng nhìn thấy lần lượt là 0, 1.864, 0 và 358. Hai giao dịch có ngữ cảnh chỉ thấy đúng chi nhánh đã đặt. Trong CI cần kiểm tra ngữ cảnh được giải phóng khi trả kết nối, quyền thực thi của view và hàm theo người gọi, cùng quyền tối thiểu của tài khoản ứng dụng. Bộ tám phép thử chính thức chưa được thực hiện.

**C5.** Nhãn plan của Qdrant do lab suy ra từ số điểm khớp và ngưỡng khoảng 2.560 vector. Chi nhánh 1 có 17.605 điểm, ứng với filtered HNSW. Chi nhánh 18 và 95 ở dưới ngưỡng, ứng với quét exact trên payload index. Cả ba đều đạt recall 1,0000 trong mẫu đo. Ứng dụng nên lấy branch_id từ danh tính đã xác thực, gắn điều kiện đó vào mọi truy vấn phía máy chủ và giới hạn truy cập trực tiếp tới Qdrant. Chi phí vận hành là phải quản lý và kiểm thử thêm lớp phân quyền này.

**Cách chạy.** CSV do hàm cmd_branch của lab sinh, với sáu chế độ PostgreSQL và chế độ Qdrant chạy nối tiếp. Bước chuẩn bị chỉ bật và bắt buộc RLS, đặt policy branch_isolation và cấp quyền đọc cho analyst. Không tạo các đối tượng cố ý cấp quyền rộng trong bộ thử rò rỉ. Qdrant dùng kết nối gRPC loopback trực tiếp. Tệp CSV giữ nguyên từng byte từ đầu ra đo.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_
