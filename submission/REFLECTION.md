# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Khi so hai cách ghép trên fixture chẩn đoán Q02, ghép chỉ theo `order_id` bỏ sót `q02-cutoff`. Tôi dùng `(order_id, cutoff_utc)` để bắt cả sai mốc chốt và trạng thái khác snapshot. Phép kiểm công khai `test_diagnostic_bad_ids_and_denominators[Q02]` sau đó đạt với 2/3 đơn vị lỗi. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Detector span dựa trên mẫu định dạng. Ghi chú có tên người hoặc số điện thoại viết bằng chữ vẫn có thể lọt qua dù fixture công khai đạt precision và recall 100%. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Tôi dùng Codex để gợi ý cách viết mã, triển khai các checkpoint và hỗ trợ soạn báo cáo. Mã được kiểm bằng `make check` cho từng checkpoint và `run.py test`. Số liệu báo cáo được đối chiếu với kết quả sinh từ `run.py all`, trong đó ca hold ghi chênh lệch 240.000 VND của O-1042. |
