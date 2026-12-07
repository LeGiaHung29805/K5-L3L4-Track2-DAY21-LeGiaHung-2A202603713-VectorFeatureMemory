# Báo cáo Lab 21 · Tra giao dịch tương tự

Lê Gia Hưng · MSSV 2A202603713 · Mã học viên `2A202603713`

Máy đo dùng Intel Core i5-11400H, 6 lõi vật lý, 12 CPU logic, 23,78 GiB RAM và Windows 10 Home. `compose.yaml` ghim PostgreSQL ở CPU 0–3 và Qdrant ở CPU 4–7.

## Phần A · Ngân sách độ trễ

**A1.** Đây là phân bổ thiết kế cho ngân sách 100 ms. Lab đo thành phần tra vector.

| Bước tuần tự | Ngân sách (ms) | Cơ sở phân bổ |
|---|---:|---|
| Nhận request và trả phản hồi | 20 | Dành thời gian cho mạng hai chiều và xử lý tại cổng |
| Lấy và chuẩn hóa đặc trưng | 15 | Đọc dữ liệu cần cho giao dịch trước khi tra |
| Kiểm tra luật nghiệp vụ | 15 | Áp hạn mức và các điều kiện chặn |
| Tra vector | 25 | Phần ngân sách còn lại sau khi dành 75 ms cho các bước khác |
| Chấm điểm và ra quyết định | 15 | Tính điểm và kết hợp với kết quả luật |
| Ghi dấu vết phục vụ đối soát | 10 | Dành cho thao tác đồng bộ trước khi phản hồi |
| **Tổng** | **100** | |

SLO tra vector đặt trên **p99 ≤ 25 ms** vì các truy vấn ở đuôi có thể làm chậm quyết định dù phần lớn giao dịch xử lý nhanh. PaySim exact có p50 **12,694 ms** và p99 **26,367 ms**. Cần đo p99 cả luồng riêng vì độ trễ đuôi ở từng bước có thể rơi vào các yêu cầu khác nhau. [Đề bài A1](../docs/LAB.md#5-phần-a-ngân-sách-slo-15-điểm-20-phút) · [fraud.csv, dòng 2](../results/fraud.csv)

**A2.** Exact search vượt ngân sách p99 **1,367 ms** ở bộ nhớ khoảng 70.000 giao dịch. Để giữ cấu hình truy vấn hiện tại, cần dùng ANN hoặc tối ưu đường exact rồi đo lại. Ngoại suy bậc một với cùng máy, số chiều và chi phí mỗi dòng cho ngưỡng khoảng `70.000 × 25 / 26,367 ≈ 66.400` dòng. Đây là ước lượng quy mô từ lượt chuẩn. Cache và chi phí cố định có thể dịch chuyển ngưỡng. [fraud.csv, dòng 2](../results/fraud.csv) · [Quy mô PaySim trong đề](../docs/LAB.md#5-phần-a-ngân-sách-slo-15-điểm-20-phút)

**A3.** Đầu gối nằm khoảng **8–16 client**. Lượt lặp ghi QPS tăng từ **1.175,8 lên 1.740,6** khi đi từ 4 lên 8 client. Từ 8 lên 16 client, QPS chỉ tăng **158,3** trong khi p99 từ **11,42 lên 20,91 ms**. Ở 16 client, lượt đầu có p99 **28,22 ms**, nên mức tải này thiếu dư địa giữa các lượt. Kiểm Little ở 8 client lượt đầu cho `1.046,4 × 7,65 / 1.000 ≈ 8,00`, bằng `conc`. Tại 4 client, hai lượt đều dưới 25 ms. Dùng mức thấp hơn là **1.175,8 QPS** và giả định một lượt tra trên mỗi giao dịch, dữ liệu đầy đủ ở mỗi replica và chia tải đều, cần `⌈2.000 / 1.175,8⌉ = 2` replica. Đây là ước lượng công suất cho tải chỉ đọc. [ramp.csv, dòng 4–6 và 9–11](../results/ramp.csv) · [Biểu đồ ramp](../results/ramp.png)

## Phần B · Đánh đổi giữa index, recall và catch

**B1.** Cohere, 8 client. Chọn mức tìm kiếm nhỏ nhất đã thử có recall ≥ 0,90 và `errors=0`. Các lượt đều dùng tham số build mặc định.

| Engine | Build (s) | Dung lượng (MB) | RAM (MB) | Tham số tìm | Recall | QPS | p99 (ms) | Dòng CSV |
|---|---:|---:|---:|---|---:|---:|---:|---:|
| `pg-hnsw` | 67,8 | 371,1 | 889,2 | `ef_search=20` | 0,9008 | 1.244,6 | 17,56 | 3 |
| `pg-vchordrq` | 11,8 | 394,4 | 877,1 | `probes=10` | 0,9055 | 951,0 | 27,92 | 14 |
| `qd-int8` | 11,2 | 402,0 | 568,9 | `ef=32` | 0,9107 | 2.624,5 | 5,50 | 29 |
| `pg-halfvec` | 71,0 | 185,6 | 889,2 | `ef_search=20` | 0,9041 | 3.028,0 | 5,60 | 33 |

VectorChord build nhanh hơn **5,75 lần** nhờ phân cụm và mã RaBitQ với cấu hình đã thử. Ở điểm đầu đạt recall, nó có QPS thấp hơn và p99 cao hơn HNSW. Tăng `probes` xét thêm cụm và tăng recall, đổi lại thêm ứng viên để tính khoảng cách. `halfvec` giảm khoảng **50%** dung lượng index (371,1 xuống 185,6 MB), có thể tăng khả năng dùng cache. RAM container được ghi bằng nhau. `qd-binary` đạt recall cao nhất **0,6547** trong năm điểm đã đo. Cột dung lượng của Qdrant đo cả collection, còn PostgreSQL đo index. Pareto có cả điểm bị lỗi, nên dùng CSV để kiểm `errors`. [sweep.csv, dòng 3, 11–17 và 29–39](../results/sweep.csv) · [Biểu đồ Pareto](../results/pareto.png)

**B2.** Lặp `pg-hnsw ef_search=20` ba lần cho **1.837,4**, **1.929,5**, **1.756,9 QPS** và cùng recall **0,9008**. Biên độ **172,6 QPS** tương đương khoảng **9,4%** trung vị. Nếu tính cả lượt sweep ban đầu **1.244,6 QPS**, biên độ lên **684,9 QPS**. Do đó, chênh lệch cỡ 173 QPS chưa thuyết phục ngay cả trong ba lượt lặp gần nhau. So sánh đáng tin hơn cần đo lặp hai engine dưới cùng tải và thấy chênh lệch duy trì ngoài biên độ dao động. [sweep.csv, dòng 3 và 8–10](../results/sweep.csv)

**B3.** PaySim, `k=10`, một client. Các dòng HNSW ghi theo thứ tự hai lần dựng.

| Index và tham số | Fill | Recall | Catch@1% | AUC | p99 (ms) | Dòng CSV |
|---|---|---|---|---|---|---|
| Exact | 1 | 1 | 0,8915 | 0,9796 | 26,367 | 2 |
| HNSW `m=16, ef=5` | 0,5005 / 0,5005 | 0,4788 / 0,4638 | 0,8661 / 0,8394 | 0,9624 / 0,9555 | 2,828 / 2,192 | 3, 12 |
| HNSW `m=4, ef=10` | 1 / 1 | 0,6978 / 0,8130 | 0,8383 / 0,8734 | 0,9722 / 0,9755 | 2,444 / 2,616 | 9, 18 |
| IVFFlat `lists=265, probes=8` | 1 | 1 | 0,8915 | 0,9796 | 4,205 | 24 |

- **B3a.** Với `ef_search=5`, HNSW trả khoảng 5/10 hàng xóm, truy vấn vẫn hoàn tất. Giám sát phân bố `số hàng trả về/k` và tỉ lệ truy vấn trả dưới `k` để phát hiện thiếu hàng dù ứng dụng nhận phản hồi thành công. [fraud.csv, dòng 3 và 12](../results/fraud.csv)
- **B3b.** So với exact, giảm `ef` ở `m=16` làm recall mất **52,12–53,62 điểm phần trăm**, catch mất **2,54–5,21 điểm**. Với `m=4, ef=10`, recall mất **18,70–30,22 điểm**, catch mất **1,81–5,32 điểm**. Thứ tự catch đảo chiều giữa hai lần dựng. So cùng `ef=10`, cấu hình `m=16` có recall **0,9532 / 0,9184** so với **0,6978 / 0,8130** của `m=4`. Cấu hình dựng còn thay đổi `ef_construction` từ 64 xuống 16, nên không quy toàn bộ chênh lệch cho riêng `m`. Bộ chấm điểm đặt trọng số lớn hơn lên hàng xóm gần, vì vậy một lần mất hàng xóm có thể tác động rất khác nhau lên catch. Theo dõi recall cho truy xuất và catch@FPR cho hiệu quả nghiệp vụ. [fraud.csv, dòng 2–4, 9, 12–13 và 18](../results/fraud.csv) · [Cách tính điểm](../vlab/bank.py)
- **B3c.** IVFFlat ở điểm trên giảm p99 khoảng **6,27 lần** và giữ nguyên catch của lượt exact. Nếu exact đạt ngân sách trên tập nhỏ, ANN tạo dư địa khi số giao dịch hoặc tải tăng. Quét 100 triệu hàng sẽ phải xét khoảng **1.400 lần** số vector so với bộ nhớ 70.000 hàng. Với 10 chiều float32, riêng vector thô chiếm khoảng **4 GB**. Ngoại suy thẳng từ lượt exact cho độ trễ hàng chục giây. Chi phí bộ nhớ và I/O ở quy mô đó cần benchmark riêng. [fraud.csv, dòng 2 và 24](../results/fraud.csv)
- **B3d.** PaySim chia bộ nhớ và truy vấn theo thời gian. Khi đặc trưng của gian lận mới thay đổi, hàng xóm đã gắn nhãn có thể kém đại diện, làm catch giảm ngay cả khi recall so với exact vẫn cao. Độ tươi **p99 ≤ 2 s** giới hạn khoảng chậm từ lúc nhận ca đã xác nhận đến lúc tra được. Catch theo tuần cần được kiểm tra riêng với cùng ngân sách báo nhầm. [Đề B3 và D](../docs/LAB.md) · [fraud.csv](../results/fraud.csv)

## Phần C · Lọc chi nhánh và RLS

Mỗi ô ghi **fill / recall / p99 (ms)** ở lượt đầu. Cả **42 dòng** qua hai lượt có `foreign_rows=0`.

| Chế độ | Chi nhánh 1 (9,78%) | Chi nhánh 18 (1,04%) | Chi nhánh 95 (0,20%) |
|---|---|---|---|
| `post-filter` | 0,391 / 0,3723 / 1,342 | 0,045 / 0,0433 / 1,610 | 1 / 1 / 1,662 |
| `iterative-strict` | 1 / 0,9293 / 1,909 | 1 / 0,9190 / 8,005 | 1 / 1 / 1,643 |
| `iterative-relaxed` | 1 / 0,9327 / 1,869 | 1 / 0,9493 / 6,099 | 1 / 1 / 1,212 |
| `exact-btree` | 1 / 1 / 10,953 | 1 / 1 / 3,394 | 1 / 1 / 1,491 |
| `rls` | 0,391 / 0,3723 / 4,374 | 0,045 / 0,0433 / 4,304 | 1 / 1 / 4,119 |
| `rls-iterative` | 1 / 0,9293 / 4,933 | 1 / 0,9190 / 10,933 | 1 / 1 / 4,205 |
| `qdrant` | 1 / 0,9967 / 5,978 | 1 / 1 / 3,922 | 1 / 1 / 3,243 |

[branch.csv, lượt đầu ở dòng 2–22 và lượt lặp ở dòng 23–43](../results/branch.csv)

- **C1.** Với `ef=40` và `k=10`, công thức `40 × share / 10` dự báo fill **0,391**, **0,042** và **0,008** nếu HNSW lấy ứng viên rồi mới lọc. Hai chi nhánh lớn hơn đo được **0,391** và **0,045** cho post-filter lẫn RLS. Chi nhánh 18 trung bình chỉ thấy **0,45 trên 10** kết quả. Chi nhánh 95 đạt fill **1** vì planner chọn btree và tính exact. Kiểm `foreign_rows` bao phủ cô lập, còn fill phát hiện cả các truy vấn trả rỗng.
- **C2.** Chi nhánh 95 dùng `btree bitmap + sort`, recall **1**. Ưu tiên thử lọc btree rồi tính exact ở nhóm đã đo đến khoảng 1% vì p99 **1,491–3,394 ms** và recall **1**. Ở nhóm gần 10%, exact p99 **10,953 ms**, còn RLS iterative cho p99 **4,933 ms**, fill **1** và recall **0,9293**. Chọn iterative ở nhóm lớn khi mức recall đó đáp ứng mục tiêu. Với nhóm trung gian, benchmark theo số hàng khớp và kiểm lại plan dưới role ứng dụng.
- **C3.** Ở chi nhánh 18, relaxed giữ fill **1**, recall **0,9493**, p99 **6,099–6,726 ms**. Strict cho fill **1**, recall **0,9190**, p99 **8,005–12,706 ms** trong hai lượt. Relaxed cho phép thứ tự ứng viên lệch khi duyệt. Bước sort ngoài CTE đảm bảo thứ tự khoảng cách của tập ứng viên đã thu được.
- **C4.** Tệp JSON chuẩn có đủ **8 phép thử** và cả 8 khớp kỳ vọng. Bốn tình huống cấu hình không an toàn có dòng ngoài chi nhánh. Trạng thái `pass` nghĩa là phép thử cho kết quả dự kiến, kể cả khi kết quả dự kiến là phát hiện rò rỉ. Hàm invoker trả **2/10** dòng trong phép thử này, tất cả thuộc chi nhánh được phép. [Kết quả C4](../results/leak-20261207-173347.json)

| Phép thử | Dòng nhìn thấy | Dòng ngoài chi nhánh | Ý nghĩa |
|---|---:|---:|---|
| Analyst có ngữ cảnh theo giao dịch | 1.864 | 0 | Chỉ thấy dữ liệu đúng chi nhánh |
| Analyst thiếu ngữ cảnh | 0 | 0 | Fail-closed |
| Pool còn ngữ cảnh phiên cũ | 17.605 | 17.605 | Ngữ cảnh tồn dư làm lộ dữ liệu của chi nhánh khác |
| View theo quyền chủ sở hữu | 180.000 | 178.136 | View có đặc quyền làm mất cô lập |
| View theo quyền người gọi | 1.864 | 0 | RLS giữ đúng phạm vi chi nhánh |
| Hàm theo quyền chủ sở hữu | 10 | 8 | Kết quả tìm kiếm chứa dữ liệu ngoài phạm vi |
| Hàm theo quyền người gọi | 2 | 0 | Đúng phạm vi, trả thiếu hàng xóm |
| Role ETL có `BYPASSRLS` | 180.000 | 178.136 | Role ETL có tầm nhìn toàn bảng và phải tách khỏi ứng dụng |

| Trường hợp C4 | Biện pháp và điều kiện CI |
|---|---|
| Connection pool | Dùng ngữ cảnh theo transaction. Trên cùng kết nối, sau giao dịch đầu, giao dịch thiếu ngữ cảnh phải thấy 0 dòng. Giao dịch có ngữ cảnh mới chỉ thấy chi nhánh được cấp. |
| View | Dùng view invoker cho truy vấn phục vụ. Kiểm quyền của role ứng dụng và xác nhận kết quả qua view cùng tập dòng với bảng khi RLS áp dụng. |
| Hàm | Dùng hàm invoker và cấp quyền thực thi riêng. CI kiểm tra cấu hình quyền và xác nhận top-k chỉ chứa dữ liệu thuộc chi nhánh đã xác thực. |
| Role ETL | Tách tài khoản ETL và role phục vụ. CI kiểm rằng role phục vụ không có `BYPASSRLS`, không là superuser và không kế thừa membership vào role ETL. |

- **C5.** Harness tính Qdrant payload scan exact khi tập khớp dưới khoảng **2.560 vector**, gồm chi nhánh 18 (**1.864**) và 95 (**358**). Chi nhánh 1 (**17.605**) chọn filtered HNSW theo cột `plan`. Cả hai hệ đều hưởng lợi khi dùng exact cho tập khớp nhỏ. Với Qdrant, cổng dịch vụ phải lấy chi nhánh từ danh tính đã xác thực, gắn filter bắt buộc vào truy vấn và từ chối khi thiếu ngữ cảnh. Chỉ service được kết nối trực tiếp tới Qdrant. Đổi lại phải vận hành và kiểm thử thêm cổng dịch vụ, cấu hình mạng và quyền. [branch.csv, dòng 8, 15 và 22](../results/branch.csv)

## Phần D · Tải đọc, ghi và xoá đồng thời

Lượt chính thức dùng `qd-int8`, build mặc định, `ef=48`, mã `2A202603713`. Đo được **2.408,8 QPS**, `slo_met=True` và điểm lượt **2.408,8**. Nhật ký workspace ghi **1 lượt**. Thứ hạng do lượt giảng viên chạy lại xác định. [Leaderboard, dòng 2](../results/leaderboard.csv) · [Nhật ký](../results/race-attempts.csv) · [Cấu hình chạy lại](race-config.json)

| Điều kiện | Số đo | Kết quả |
|---|---:|---|
| Recall sống ≥ 0,90 | 0,9385 | Đạt |
| p99 đọc ≤ 25 ms | 13,50 ms | Đạt |
| Insert lag p99 ≤ 2 s | 0,101 s | Đạt |
| Ghost hit = 0 | 0 | Đạt |
| Lỗi = 0 | 0 | Đạt |
| Write ratio ≥ 95% | 99,58% | Đạt |

Erasure lag p99 **0,085 s**. Hoàn tất **2.995/3.000 insert** và **239/240 khách cần xoá**, tương ứng **656 dòng**. Write ratio lấy tỉ lệ thấp hơn trong hai tỉ lệ hoàn thành. [JSON lượt race](../results/race-2A202603713-qd-int8-20261207-170657.json)

1. A3 đặt vùng đầu gối ở khoảng 8–16 client và ghi p99 **20,91–28,22 ms** tại 16 client, nên ưu tiên kiểm dư địa độ trễ khi thêm ghi xoá. [ramp.csv](../results/ramp.csv)
2. B1 cho `qd-int8 ef=32` đạt **2.624,5 QPS** ở 8 client, nhưng lượt dượt có **16 lỗi** và recall sống **0,9093**, sát ngưỡng 0,90. [sweep.csv, dòng 29](../results/sweep.csv) · [Dượt ef=32](../results/churn-qd-int8-20261207-165425.json)
3. `ef=64` tăng recall sống lên **0,9539**, nhưng dượt có p99 **26,53 ms** và **7 lỗi**. Chọn mức giữa `ef=48` vì dượt giữ recall **0,9369**, có **0 lỗi**, đủ ghi và độ tươi, dù p99 **25,36 ms** vẫn sát ngưỡng. Lượt chính thức giảm xuống **13,50 ms**, cho thấy độ dao động cần lưu ý khi tái lập. [Dượt ef=64](../results/churn-qd-int8-20261207-163638.json) · [Dượt ef=48](../results/churn-qd-int8-20261207-170222.json)
4. `pg-halfvec` có p99 **19,89 ms** dưới tải nhưng insert lag p99 **11,023 s**, nên độ trễ đọc tốt chưa đủ cho tuyến chính. [Dượt pg-halfvec](../results/churn-pg-halfvec-20261207-163925.json)
5. C cho Qdrant fill **1** ở chi nhánh 1% với filter, còn B3 cho thấy catch thay đổi khác recall. Hai bằng chứng này đặt ra kiểm tra riêng về filter bắt buộc và catch trên dữ liệu giao dịch trước khi đưa cấu hình thắng lượt local vào tuyến duyệt. [branch.csv, dòng 15](../results/branch.csv) · [fraud.csv](../results/fraud.csv)

## Phần E · Memo kiến trúc cho hội đồng rủi ro

**Quyết định.** Giữ PostgreSQL làm nguồn chuẩn và tuyến dự phòng, thử nghiệm Qdrant phía sau cổng có filter bắt buộc. Lượt race Qdrant `ef=48` đạt **2.408,8 QPS**, recall **0,9385**, p99 **13,50 ms**. Phép đo lọc Qdrant riêng ghi fill **1** ở chi nhánh khoảng 1%. Tuyến PostgreSQL IVFFlat `probes=8` đạt catch@1% **89,15%** với p99 **4,205 ms** trên PaySim. Chỉ mở lưu lượng thực sau khi đo catch@1% của chính tuyến Qdrant trên dữ liệu có nhãn. [Lượt race](#phần-d--tải-đọc-ghi-và-xoá-đồng-thời) · [PaySim](../results/fraud.csv) · [Chi nhánh](../results/branch.csv)

**Cô lập và xoá.** Cổng lấy chi nhánh từ danh tính đã xác thực, từ chối nếu thiếu và gắn filter cho Qdrant. PostgreSQL dùng RLS với role riêng. Lab đo **0 dòng ngoài chi nhánh** trên đường đọc được lọc. Rủi ro còn lại gồm đường đọc chưa qua cổng và các kiểm tra quyền nêu ở C4. Thiết kế bảo vệ vector như thông tin cá nhân hạn chế truy cập vì còn ánh xạ về giao dịch qua lineage. Quy trình xác minh yêu cầu, khoá đọc theo `customer_id`, xoá mọi ID tương ứng khỏi cả hai kho, đối soát replica và áp lại danh sách xoá khi khôi phục backup. Erasure p99 **0,085 s** và **0 ghost** đo hiệu lực tra cứu. VACUUM và optimizer dọn dữ liệu theo cơ chế lưu trữ riêng, nên cần thêm bằng chứng chống khôi phục. Đối chiếu Luật 91, Điều 4 khoản 1 điểm d, Điều 14 khoản 1–3 và 5, Điều 19, và NĐ 356, Điều 4 khoản 1 điểm k, Điều 5 khoản 4. So với mốc 20 ngày trong ghi chú, phần cần kiểm chứng là quy trình xác minh, phê duyệt, đối soát và xử lý backup. Nếu một nghĩa vụ giữ hồ sơ được xác nhận, cách ly hồ sơ trong kho hạn chế và chặn tra cứu trực tuyến theo chính sách được phê duyệt. [Phần C–D](#phần-c--lọc-chi-nhánh-và-rls) · [Ghi chú pháp lý](../docs/LEGAL_NOTES.md)

**Vận hành và rollback.** Nếu tuyến này thuộc hệ thống phục vụ 24/7 không chấp nhận dừng ngoài kế hoạch, đối chiếu tiêu chí cấp độ 3 theo Điều 5 khoản 4 điểm c. Kiểm cả tiêu chí quy mô của cấp 4 và quy tắc lấy cấp cao nhất của các thành phần. Thiết kế mã hóa dữ liệu lưu và truyền, tách tài khoản dịch vụ theo quyền đọc, ghi, xoá, gán người chịu trách nhiệm và giám sát quản trị. Với cấp 3, ghi nhận yêu cầu sao lưu tự động trong 24 giờ, chuyển bản sao ra nơi khác chậm nhất ngày làm việc tiếp theo, thử khôi phục hằng năm và giữ log tập trung 3 tháng trực tuyến, 1 năm sao lưu. Qdrant bổ sung một đường sao lưu, phục hồi và audit cần kiểm thử. Nếu catch giảm, tắt định tuyến Qdrant, chuyển về PostgreSQL đã xác nhận, giữ filter và danh sách xoá. Đặt **mục tiêu rollback 5 phút**, xác minh bằng diễn tập. [Ghi chú TT 09/2020, Điều 4, 5, 8, 22, 26, 28 và 41](../docs/LEGAL_NOTES.md)

**Giới hạn.** PaySim mô phỏng, Cohere chỉ làm proxy. Tải closed-loop có thể đánh giá thấp độ trễ đuôi dưới dòng đến cố định. Tập 100K vector vừa bộ nhớ máy đo. Thời gian rollback, catch của Qdrant và phân loại pháp lý của hệ thống thật còn cần xác minh.

## Ghi chú dùng AI

Codex hỗ trợ hướng dẫn và chạy các checkpoint, đồng thời ghi chú báo cáo dựa trên tệp kết quả của lab.
