# AGENTS.md

## Lệnh
- Chạy API: `npm start`
- Chạy toàn bộ test: `npm test`
- Kiểm tra test và quy ước đặt tên: `npm run check`

## Cấu trúc thư mục
- `src/server.js`: khởi tạo HTTP server và bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`)
- `src/lib/text.js`: hàm dùng chung `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: hàm trả JSON `reply` và `replyError`
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị
- `scripts/check_names.js`: script kiểm tra đặt tên tệp, route và hàm xử lý
- `data/devices.json`: sổ mượn thiết bị thật của nhóm
- `test/`: chứa các tệp test (`devices.test.js`)

## Quy ước code
- Tên tệp mã nguồn và tệp test viết chữ thường, nối bằng dấu gạch dưới (ví dụ `device_store.js`, `devices.test.js`).
- Đường dẫn API viết chữ thường, nối bằng dấu gạch ngang (ví dụ `/devices/:code/borrow`).
- Hàm xử lý route đặt tên bắt đầu bằng `on` + việc (ví dụ `onListDevices`), khai báo trong bảng `routes` ở `src/server.js`.
- Trả kết quả gọi `reply` (`{ "ok": true, "data": ... }`), trả lỗi gọi `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.
- Dùng lại `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js` khi xử lý mã hoặc tên.

## Không được làm
- Không sửa tay hoặc để code/test ghi vào `data/devices.json`: đây là sổ mượn thật của nhóm (test phải chép ra thư mục tạm).
- Không sửa `scripts/check_names.js` để bỏ qua lỗi: sai tên thì sửa tên cho đúng luật nhóm.
- Không cài thêm gói npm ngoài: dự án dùng Node thuần (`node:http`).
- Không tự ý `git commit` thay người dùng: người dùng cần đọc diff trước khi commit.
