# Kịch bản kiểm thử tải HTTP bằng k6

VM Test phát tải đến Nginx trên VM Server. VM Monitoring thu số liệu tài nguyên trong cùng khoảng thời gian. Mục tiêu là so sánh thông lượng, độ trễ p95 và tỷ lệ lỗi giữa các mức tải, sau đó lặp lại cùng kịch bản để đánh giá hiệu quả tối ưu.

## Một người dùng ảo làm gì?

Trong [http-test.js](http-test.js), mỗi người dùng ảo (VU) liên tục gửi một yêu cầu `GET /benchmark/payload.bin`, chờ phản hồi, nghỉ 100 ms rồi lặp lại. k6 giữ cố định số VU trong mỗi lượt. Vì vậy, 100 VU biểu thị 100 người dùng ảo đồng thời, còn số yêu cầu mỗi giây phụ thuộc vào tốc độ phản hồi.

Mỗi yêu cầu có thời gian chờ tối đa 10 giây, không đi theo chuyển hướng và yêu cầu máy chủ trả dữ liệu không nén. k6 ghi nhận yêu cầu hợp lệ khi nhận HTTP 200 và đúng 65.536 byte. Trước và sau mỗi lượt, script điều khiển tải riêng một bản để kiểm tra thêm SHA-256.

## Trình tự thực nghiệm

| Chế độ | Mục tiêu | Số VU | Làm nóng | Đo mỗi lượt | Số lượt |
|---|---|---|---:|---:|---:|
| smoke | Xác nhận đường truyền và nội dung phản hồi trước khi tăng tải | 1 | 0 s | 15 s | 1 |
| pilot | Quan sát hệ thống ở tải nhẹ và kiểm tra dữ liệu giám sát | 1, 5, 15 | 30 s | 120 s | 1/mức |
| probe | Thăm dò từng mức để chọn tải thấp, trung bình và cao | Một mức mỗi lần gọi, ví dụ 100, 500 hoặc 1000 | 30 s | 120 s | 1 |
| official | Lấy số liệu so sánh ở ba mức đã chốt | Ba mức tăng dần | 30 s | 120 s | 3/mức, tổng 9 |

Với pilot, probe và official, script nghỉ ít nhất 60 giây trước lượt đầu và giữa các lượt. Chỉ xác nhận tiếp tục khi CPU và mạng đã về gần mức nghỉ, đồng thời Grafana vẫn có dữ liệu. Pha làm nóng dùng cùng số VU với pha đo và ghi log riêng.

## Chạy trên VM Test

Từ thư mục gốc của repo, đặt URL theo IP thực tế của VM Server. Trước khi xác nhận bắt đầu, điền cấu hình host, ba VM và tình trạng tải nền vào tệp conditions.md mà script vừa tạo.

```bash
URL='http://192.168.100.10/benchmark/payload.bin'
bash scripts/test/run-benchmark.sh smoke "$URL"
bash scripts/test/run-benchmark.sh pilot "$URL"
```

Sau khi kiểm tra kết quả pilot, chạy probe lần lượt với từng mức muốn khảo sát. Ví dụ với ba mức 100, 500 và 1000 VU:

```bash
bash scripts/test/run-benchmark.sh probe "$URL" 100
bash scripts/test/run-benchmark.sh probe "$URL" 500
bash scripts/test/run-benchmark.sh probe "$URL" 1000
```

Nếu nhóm đã chốt 100, 500 và 1000 VU, chạy lệnh dưới đây một lần cho cấu hình ban đầu và lặp lại sau khi tối ưu. Giữ cùng host, payload và ba mức tải, ghi rõ thay đổi cấu hình giữa hai lần đo.

```bash
bash scripts/test/run-benchmark.sh official "$URL" 100 500 1000
```

## Kiểm tra và đối chiếu kết quả

- **Dừng và kiểm tra** nếu payload trước hoặc sau lượt sai HTTP, kích thước hoặc SHA-256, nếu k6 kết thúc với lỗi hoặc bộ phân tích không tổng hợp được dữ liệu. Riêng smoke yêu cầu số request lỗi bằng 0 mới chuyển sang pilot.
- **Đọc kết quả** trong thư mục mới dưới `~/ket-qua-benchmark/` hoặc đường dẫn do `BENCH_RESULT_ROOT` quy định. Tệp `summary.csv` tổng hợp cả đợt. Mỗi lượt có `summary.json`, `k6.log`, mẫu gốc `samples.ndjson.gz` và hai tệp `check-before.txt`, `check-after.txt`.
- **Đối chiếu trên VM Monitoring** theo đúng lượt và cửa sổ đo UTC. So sánh thông lượng, p95 và tỷ lệ lỗi với CPU, mạng của VM Server. Kiểm tra cả tải trên VM Test trước khi kết luận nút thắt nằm ở Server. Khi so sánh trước và sau tối ưu, đối chiếu cả ba lượt ở cùng mức VU.

Mã điều khiển và tổng hợp nằm tại [run-benchmark.sh](../../scripts/test/run-benchmark.sh) và [analyze-results.py](../analysis/analyze-results.py).
