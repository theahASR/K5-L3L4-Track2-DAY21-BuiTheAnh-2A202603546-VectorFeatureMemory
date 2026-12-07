# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Bùi Thế Anh · MSSV: 2A202603546 · Mã race: 2A202603546. Thông tin lấy theo tên repo.

Máy đo: Intel Core i5-8265U, 8 CPU logic, Windows 11, `compose.yaml`. Windows báo 15,78 GiB RAM vật lý khả dụng cho hệ điều hành. Mỗi container có giới hạn riêng theo Compose.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Đề xuất phân bổ ngân sách 100 ms, đây là giả định thiết kế.

| Thành phần | Ngân sách ms |
|---|---:|
| Mạng và gateway | 15 |
| Đọc và chuẩn hóa feature | 15 |
| Tra vector | 25 |
| Rule engine và model | 20 |
| Ghi quyết định, audit | 10 |
| Dự phòng | 15 |

p99 phản ánh nhóm truy vấn chậm ảnh hưởng trải nghiệm phê duyệt. Trung bình có thể thấp dù một số khách phải chờ lâu. Tổng các p99 thành phần không bằng p99 toàn luồng, nên cần đo end-to-end để kiểm chứng ngân sách.

**A2.** Exact có p50 29,282 ms và p99 76,275 ms trên bộ nhớ 70.119 dòng, vượt ngân sách 25 ms ngay ở quy mô này (fraud.csv, index=none). Nếu giả định chi phí tăng tuyến tính theo số dòng, ngưỡng ước lượng là 70.119 × 25 / 76,275 ≈ 22.982 dòng. Đây là ngoại suy thô, cần đo lại theo tải và bộ nhớ máy.

**A3.** Lượt ramp từ 19:30:53 đến 19:32:15 cho các hàng không lỗi ở 1, 2, 4, 8 client. QPS lần lượt 323,4; 635,8; 898,7; 951,2. L=X×R lần lượt xấp xỉ 1, 2, 4, 8. Từ 4 lên 8 client, thông lượng tăng khoảng 5,8%, p99 tăng từ 12,24 lên 24,09 ms, cho thấy vùng bắt đầu bão hòa. Các hàng 16–64 client cùng lượt có lỗi khởi động nên cần đo lại để định vị đầu gối đầy đủ.

Với công suất quan sát 951,2 QPS ở 8 client, cận dưới cho 2.000 TPS là ceil(2.000/951,2)=3 replica, giả định phân tải đều và các replica độc lập. Chọn mức 4 client để có khoảng cách với SLO cũng cho ceil(2.000/898,7)=3 replica. Đây là phép tính từ tải đọc Cohere. Lượt churn ở D cho thấy cần kiểm tra lại khi có ghi/xóa đồng thời.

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

**C4.** Cả tám phép thử khớp hành vi dự kiến trong `results/leak-20261207-233748.json`. Bốn trường hợp trả dữ liệu ngoài chi nhánh.

| Trường hợp | Số hàng thấy | Hàng ngoài chi nhánh |
|---|---:|---:|
| Analyst, có chi nhánh | 1864 | 0 |
| Analyst, thiếu ngữ cảnh | 0 | 0 |
| Kết nối dùng lại, ngữ cảnh cũ | 17605 | 17605 |
| View chạy theo quyền chủ sở hữu | 180000 | 178136 |
| View theo quyền người gọi | 1864 | 0 |
| Hàm top-k theo quyền chủ sở hữu | 10 | 8 |
| Hàm top-k theo quyền người gọi | 2 | 0 |
| Role ETL đặc quyền | 180000 | 178136 |

Kiểm soát và tiêu chí CI đề xuất:

- Giới hạn ngữ cảnh chi nhánh trong từng giao dịch. Trên kết nối dùng lại, yêu cầu thiếu ngữ cảnh phải trả 0 hàng.
- Với view ứng dụng, dùng quyền người gọi. CI kiểm tra role ứng dụng chỉ đọc được hàng thuộc chi nhánh của yêu cầu.
- Với hàm tra cứu, dùng quyền người gọi và kiểm tra mọi hàng trong top-k thuộc chi nhánh hiện tại. Theo dõi fill riêng vì hàng hợp lệ vẫn có thể thiếu.
- Tách tài khoản ETL khỏi ứng dụng. CI đối chiếu quyền trực tiếp và quyền kế thừa với danh sách đặc quyền đã duyệt.

**C5.** Nhãn plan của Qdrant do lab suy ra từ số điểm khớp và ngưỡng khoảng 2.560 vector. Chi nhánh 1 có 17.605 điểm, ứng với filtered HNSW. Chi nhánh 18 và 95 ở dưới ngưỡng, ứng với quét exact trên payload index. Cả ba đều đạt recall 1,0000 trong mẫu đo. Ứng dụng nên lấy branch_id từ danh tính đã xác thực, gắn điều kiện đó vào mọi truy vấn phía máy chủ và giới hạn truy cập trực tiếp tới Qdrant. Chi phí vận hành là phải quản lý và kiểm thử thêm lớp phân quyền này.

**Cách chạy.** CSV do hàm cmd_branch của lab sinh, với sáu chế độ PostgreSQL và chế độ Qdrant chạy nối tiếp. Bước chuẩn bị chỉ bật và bắt buộc RLS, đặt policy branch_isolation và cấp quyền đọc cho analyst. Không tạo các đối tượng cố ý cấp quyền rộng trong bộ thử rò rỉ. Qdrant dùng kết nối gRPC loopback trực tiếp. Tệp CSV giữ nguyên từng byte từ đầu ra đo.

## Phần D: cuộc đua giờ cao điểm

**Kết quả dượt CP4.** Mỗi lượt dùng 16 client trong 60 s với mục tiêu 50 insert/s và xóa 4 khách/s. Write ratio là giá trị nhỏ hơn giữa tỷ lệ insert và tỷ lệ xóa hoàn thành.

| Engine và tham số | QPS | p99 (ms) | Recall sống | Insert lag p99 (s) | Erasure lag p99 (s) | Write ratio | Ghost | Lỗi |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| VectorChord, probes=10 | 736,0 | 68,00 | 0,9033 | 1,124 | 0,948 | 99,58% | 0 | 16 |
| HNSW, ef_search=20 | 257,7 | 188,16 | 0,9034 | 64,262 | 64,129 | 58,03% | 0 | 16 |
| Qdrant int8, ef=32 | 190,6 | 350,87 | 0,9085 | 15,008 | 15,036 | 99,58% | 0 | 16 |

VectorChord đạt 4/6 điều kiện, Qdrant đạt 3/6 và HNSW đạt 2/6. Cả ba lượt đều ghi nhận client sẵn sàng muộn. Qdrant ghi được 2.990/3.000 hàng và hoàn tất 239/240 yêu cầu xóa, nhưng insert lag p99 đạt 15,008 s so với giới hạn 2 s. Ngay cả cửa sổ từ giây 35 đến 40 cũng có p99 truy vấn 127,72 ms. Số đo vì vậy chưa cho thấy xử lý riêng việc khởi động client sẽ đưa p99 xuống 25 ms.

Nguồn số đo là `results/churn-pg-vchordrq-20261207-230217.json`, `results/churn-pg-hnsw-20261208-005724.json` và `results/churn-qd-int8-20261208-011459.json`.

**Lượt chính thức.** Mã `2A202603546`, `pg-vchordrq` build mặc định, `probes=10`. Lượt đo đạt 438,0 QPS, recall sống 0,9061, 0 ghost và write ratio 98,3% theo số làm tròn của leaderboard. p99 truy vấn 111,43 ms, insert lag p99 6,665 s và 16 lỗi client khởi động muộn khiến lượt đo trượt 3/6 điều kiện. Erasure lag p99 là 6,680 s. Điểm trên máy đo là 0. Cấu hình nộp khớp dòng leaderboard. Đã dùng 1/3 lượt. Nguồn là `results/leaderboard.csv` và `results/race-2A202603546-pg-vchordrq-20261208-012841.json`.

**Cơ sở lựa chọn cấu hình.**
1. Ramp ở A cho p99 24,09 ms tại 8 client, nên tải 16 client cần đánh giá thêm.
2. Sweep ở B cho VectorChord probes=10 đạt recall 0,9028, nhưng còn lỗi load generator.
3. Đồ thị HNSW thưa ở B3 làm catch biến động giữa các lần build, nên cần theo dõi cả catch và recall.
4. Exact-btree ở chi nhánh 1% đạt fill=1 và p99 7,746 ms trong C, gợi ý chọn đường truy vấn theo số hàng khớp.
5. Các trường hợp rò rỉ ở C4 cho thấy SLO hiệu năng phải đi cùng kiểm soát quyền.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Đề xuất thử nghiệm.** Tiếp tục với PostgreSQL và pgvector/VectorChord để tận dụng phân quyền và vận hành cơ sở dữ liệu hiện có. VectorChord `probes=10` đạt 438 QPS, recall sống 0,9061 và p99 111,43 ms ở lượt chính thức. Kết quả vượt ngân sách 25 ms nên chưa đủ để đưa tra vector vào đường phê duyệt bắt buộc. Trên PaySim, IVFFlat `probes=32` có catch@1%=0,8915 và p99 18,231 ms ở một client. Cần kiểm định nghiệp vụ riêng vì hai phép đo dùng hai bộ dữ liệu khác nhau.

**Cô lập.** Dùng role ứng dụng quyền tối thiểu, policy chi nhánh và ngữ cảnh theo từng giao dịch. Chọn exact theo chi nhánh nhỏ hoặc iterative scan khi phù hợp. RLS thường ở chi nhánh 1% chỉ đạt fill=0,043 trong C. Kiểm thử CI cần bao phủ tái sử dụng kết nối, view, hàm và tài khoản ETL. Qdrant là phương án tiếp tục đánh giá nếu lớp API có cơ chế bắt buộc lọc chi nhánh.

**Xóa và lưu trữ.** Duy trì lineage customer_id đến mọi vector, xóa mọi hàng của khách, kiểm tra ghost và đồng bộ các bản sao. VectorChord có erasure lag p99 0,948 s và 0 ghost trong lượt dượt. VACUUM/optimizer thu hồi dung lượng, còn vòng đời backup và khả năng khôi phục dữ liệu cần quy trình riêng. Giả định thiết kế thận trọng là coi vector có liên kết customer_id là dữ liệu cần bảo vệ. Trường hợp giữ hồ sơ bắt buộc phải được bộ phận tuân thủ xác nhận và cách ly khỏi mục đích tra cứu đã hết hạn.

**Căn cứ về dữ liệu và quyền xóa.** Lịch sử giao dịch ngân hàng thuộc nhóm dữ liệu cá nhân nhạy cảm theo điểm k khoản 1 Điều 4 Nghị định 356/2025/NĐ-CP. Với vector còn liên kết được với khách hàng, đề xuất áp dụng kiểm soát tương ứng. Khoản 1–3 và 5 Điều 14 Luật 91/2025/QH15 quy định trường hợp xóa, ngoại lệ dẫn chiếu Điều 19, yêu cầu xóa an toàn và thông báo khi có lý do chính đáng khiến việc xóa không thể thực hiện. Khoản 4 Điều 5 Nghị định 356 quy định phản hồi trong 2 ngày làm việc và thực hiện trong 20 ngày, hoặc 30 ngày nếu cần bên xử lý hoặc bên thứ ba thực hiện. Độ trễ xóa trong benchmark chỉ đo bước kỹ thuật. [Luật 91/2025/QH15](https://chinhphu.vn/?docid=214590&pageid=27160&typegroupid=3) · [Nghị định 356/2025/NĐ-CP](https://chinhphu.vn/?docid=216387&pageid=27160)

**Vận hành và rollback.** Dùng cấp độ 3 làm giả định thiết kế nếu luồng phục vụ khách hàng phải chạy 24/7 và không chấp nhận ngừng ngoài kế hoạch (điểm c khoản 4 Điều 5 TT 09/2020/TT-NHNN). Cấp độ thực tế cần được phê duyệt theo phạm vi và quy mô hệ thống. Mã hóa khi truyền và khi lưu theo phân loại đã duyệt, phân quyền tài khoản dịch vụ, tập trung nhật ký và thử khôi phục bản sao. Nếu tách Qdrant, đưa cả hai hệ thống vào quy trình phân quyền, nhật ký, sao lưu và kiểm thử thay đổi. Khi chất lượng giảm, chuyển tính năng sang chế độ giám sát hoặc quay về phiên bản truy vấn đã kiểm thử. Thời gian phục hồi chưa được đo. Cơ sở dữ liệu quốc gia ghi nhận TT 09 hết hiệu lực một phần. Khoản 6 Điều 22 TT 50/2024/TT-NHNN bãi bỏ Điều 25. [TT 09/2020/TT-NHNN](https://vbpl.moj.gov.vn/nganhangnhanuoc/Pages/vbpq-van-ban-goc.aspx?ItemID=144532) · [TT 50/2024/TT-NHNN](https://vbpl.moj.gov.vn/nganhangnhanuoc/Pages/vbpq-toanvan.aspx?ItemID=171687)

**Giới hạn.** PaySim là mô phỏng, Cohere là proxy độ khó. Dữ liệu nhỏ có thể nằm trong RAM. Closed loop và client khởi động muộn làm hạn chế diễn giải đuôi độ trễ. CPU/RAM container thiếu ở một số lượt. Cần phép đo không lỗi, dữ liệu nghiệp vụ được phê duyệt và kiểm thử tải open loop trước triển khai.

## Ghi chú dùng AI

ChatGPT/Codex được dùng để đọc tài liệu, chuẩn bị dữ liệu, chạy phép đo, đối chiếu CSV/JSON và soạn báo cáo. Người học đã chạy các lệnh trong PowerShell và commit CP1–CP3. Số đo ở CP4 được đối chiếu giữa JSON gốc, nhật ký lượt chạy và leaderboard. Báo cáo dẫn bằng chứng sinh từ lab và nguồn pháp lý công khai.
