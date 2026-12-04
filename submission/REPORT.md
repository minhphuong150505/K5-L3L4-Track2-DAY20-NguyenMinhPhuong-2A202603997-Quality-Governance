# Báo cáo công bố orders

Trả lời năm câu R7 bằng kết quả của chính lần chạy đã nộp. Mỗi câu 3–6 câu văn, toàn báo cáo tối đa 2 trang. Nêu số đo hoặc ID, đường dẫn và cơ chế tạo kết quả.

Giữ các tiêu đề và viết câu trả lời ngay dưới dòng nguồn số liệu.

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trên dữ liệu tích hợp, Q01 có 32/4.054 lỗi và Q02 có 8/2.000 lỗi, cùng dẫn đến `HOLD`. Q03 có 9/4.252 lỗi và Q04 có 27/4.252 lỗi, cùng dẫn đến `QUARANTINE`. Q05 có 162/4.090 lỗi (`WARN`), còn Q06 có 60/4.252 lỗi và tỷ lệ đạt 98,59% (`PASS`), kèm cảnh báo riêng về lần nhận muộn. Nâng Q05 lên `HOLD` có thể chặn cả một lô mà Silver xử lý được bằng dedup, còn nâng hành động của Q06 chỉ ảnh hưởng các lô dưới ngưỡng 95%. Gold so số hàng và tổng tiền theo cutoff, ngày đơn, vùng và tiền tệ vì khoản thừa ở nhóm này có thể bù khoản thiếu ở nhóm khác. Ca `hold` ghi O-1042 là 240.000 VND ở Silver và 480.000 VND ở ứng viên, chênh 240.000 VND, nên giữ `gold-prev`. [Kết quả chất lượng](../results/quality.json) · [Kết quả Gold](../results/gate.json)

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Dòng Q01 có `ingest_id = orders:2:369` dẫn tới `order_events.jsonl#L370`. Đơn `O-01136` ở `source_seq = 2` ghi 256.500 VND và `paid`, nên đủ điều kiện Q04 về kiểu số nguyên, giá trị không âm và miền trạng thái. Ledger tại cùng khóa ghi 256.000 VND, nên Q01 bắt được chênh lệch 500 VND. Trong hệ thực tế, kiểm accuracy cần sổ thanh toán có thẩm quyền và khóa liên kết ổn định để đối chiếu đúng phiên bản giao dịch. [Quarantine](../results/quarantine.jsonl) · [Sự kiện tích hợp](../data/integration/order_events.jsonl) · [Ledger](../data/integration/payments_ledger.csv)

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

Đổi `status` thành `order_status` làm hỏng truy vấn đang dùng tên cũ, nên phiên bản bỏ cột cũ được đề xuất là `2.0.0`. JUnit ghi `BREAKING_REQUIRES_MAJOR` cho bản đổi tên `1.5.0`, `MISSING_CONSUMER_APPROVAL` cho major thiếu duyệt và `MIGRATION_VERIFIED` cho major có đủ duyệt và qua fixture migration. Phê duyệt gắn với phiên bản và SHA-256 của candidate để một tệp đã sửa cần được duyệt lại. Trong giai đoạn tương thích, đề xuất giữ song song hai cột tối thiểu một chu kỳ vận hành 7 ngày và chỉ bỏ cột cũ khi `revenue_dashboard`, `cancel_training_set` và `orders_agent` đã xác nhận chuyển đổi và duyệt đúng candidate. RACI cho đổi cột gồm `orders_owner` (A), `orders_steward` và `platform_custodian` (R), `privacy_officer` và ba consumer (C). [JUnit](../results/ci/results.xml) · [Kết quả CI](../results/ci/summary.json) · [Registry ownership](../contracts/ownership.yaml)

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Trong ca `deck`, `normalize_orders` có run ID `7924f02e-8cad-5692-bb04-7b3993fccb16`. Đường tác động đi từ `source.orders/status` qua `bronze.order_events/after.status` và `silver.orders/status` đến `serving.orders_agent/order_status`. Ca `deck` quan sát được hai cạnh cuối, nên độ phủ là 2/3 và tác động từ cột nguồn tới view là `POSSIBLE_IMPACT`. Ca `full` có thêm cặp sự kiện `START` và `COMPLETE` của `ingest_orders`, trong đó `COMPLETE` ghi cạnh nguồn đến Bronze. Độ phủ khi đó là 3/3 và tác động được xác nhận. [Sự kiện deck](../results/lineage/deck/events.jsonl) · [Tác động deck](../results/lineage/deck/impact.json) · [Tác động full](../results/lineage/full/impact.json)

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

`req-01` được `ALLOW_REGION` vì agent có quyền đọc view ở `NORTH`, trả 1 hàng qua 1 lượt SQL. Cùng agent, `req-03` yêu cầu `SOUTH` nên nhận `REGION_DENIED`, trả 0 hàng và thực hiện 0 lượt SQL. Detector nhận đúng 78 span với 0 báo nhầm và 0 bỏ sót trên fixture công khai, còn nhãn hợp đồng cho phép hạn chế các cột định danh kể cả khi detector bỏ sót trong mẫu mới. Theo ghi chú của lab về Điều 2 khoản 1 và 11 Luật 91/2025/QH15 và Điều 3 khoản 1, 7 và 11 Nghị định 356/2025/NĐ-CP, họ tên, điện thoại, số định danh, email và mã khách có khả năng liên kết cần được bảo vệ. View hạn chế truy cập theo vùng, che email và xử lý span trong ghi chú, còn các trường đã che vẫn có khả năng liên kết với dữ liệu khác. Theo đề xuất vận hành trong lab và nguyên tắc tại Điều 3 khoản 4, Điều 14 của Luật, giữ quarantine tối đa 30 ngày để đối soát hoặc phát lại, xóa sớm khi xong mục đích và ghi lý do, người duyệt nếu có ngoại lệ lưu giữ. [Audit](../results/audit.jsonl) · [Số lượt SQL](../results/access.json) · [Số liệu PII](../results/pii.json) · [Ghi chú pháp lý của lab](../docs/LEGAL_NOTES.md)
