# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

- Họ tên: Quốc Hưng
- Lớp: CNTT4
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (hỏi trước khi chạy lệnh terminal và sửa tệp)
- Ngày làm: 2026-12-10

## 1. Các lệnh đã chạy, kết quả đọc được

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp`, `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: bản sau | `node todo.js list > ../ban_sau.txt` | `#1 [x] Đặt phòng họp`, `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js \| 16 ++++++++++++++--` |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` | Đạt 8/8 tình huống, cả lệnh cũ và các trường hợp lỗi của `undone`. |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có `todo.js` bị sửa (+14/-2 dòng), không có tệp thừa hay dòng debug. |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 99` | In `Đã mở lại #1: Đặt phòng họp`, `list` hiện `#1 [ ]`, lỗi `#99` in `Không có việc #99.` và thoát mã 1. |

## 3. Quyết định

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ sửa `todo.js`, thêm hàm `undone` đúng mẫu `done`, không có tệp thừa hay dòng in thừa | Giữ | Đạt 8/8 test, đúng hợp đồng `HOP_DONG.md`, không làm hỏng lệnh cũ. |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không
