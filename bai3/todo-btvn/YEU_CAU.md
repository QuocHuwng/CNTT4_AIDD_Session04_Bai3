# Yêu cầu: Thêm lệnh `undone` cho app Todo

## 1. Mục tiêu
Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã hoàn thành (`done: true` -> `done: false`).

## 2. Bối cảnh
- Tệp chính: `todo.js` (hiện có các lệnh `add`, `list`, `done`, đọc/ghi `todos.json`).
- Hợp đồng: `HOP_DONG.md`.

## 3. Ràng buộc
- Chỉ sửa duy nhất tệp `todo.js`, không thêm tệp mới, không sửa `HOP_DONG.md` hay `kiem_tra.js`.
- Không thay đổi hành vi hoặc chữ in ra của các lệnh cũ (`add`, `list`, `done`).
- Không in thêm dòng debug hay thông báo ngoài hợp đồng.

## 4. Tiêu chí
- `node todo.js undone 1` (khi việc #1 đang xong): đổi `done` thành `false`, lưu `todos.json`, in `Đã mở lại #1: <tên việc>`, thoát mã 0.
- `node todo.js list` sau khi `undone`: việc #1 hiện `[ ]`.
- Lỗi (số không tồn tại, không phải số, thiếu số, hoặc việc chưa xong): in một dòng lý do ra stderr, thoát mã 1, giữ nguyên `todos.json`.
- `node kiem_tra.js` đạt 8/8 tình huống.
