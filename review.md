# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` |
| `npm run check` | `# tests 11`, `# pass 11`; `Kiểm tên: 4 chỗ sai.` (thoát mã 1) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase (đúng phải là `check_list.js`) | 6 | `npm run check` (`Sai tên tệp: src/routes/checkList.js (chữ thường, nối bằng dấu _)`) |
| Tên tệp `test/checkList.test.js` dùng camelCase (đúng phải là `check_list.test.js`) | 6 | `npm run check` (`Sai tên tệp: test/checkList.test.js (chữ thường, nối bằng dấu _)`) |
| Đường dẫn `GET /devices/checkList` viết hoa giữa chừng (đúng phải là `/devices/check-list`) | 7 | `npm run check` (`Sai đường dẫn route: GET /devices/checkList (chữ thường, nối bằng dấu -)`) |
| Hàm xử lý `getCheckList` không bắt đầu bằng `on` | 8 | `npm run check` (`Sai tên hàm xử lý: getCheckList cho GET /devices/checkList (bắt đầu bằng on)`) |
| Viết mới `cleanCode` trùng chức năng với `normalizeCode` (`src/lib/text.js`) | 4 | Đọc `src/routes/checkList.js` |
| Viết mới `codeOrder` trùng chức năng với `compareCode` (`src/lib/text.js`) | 4 | Đọc `src/routes/checkList.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): `npm test` qua 11/11 nhưng `npm run check` báo 4 lỗi đặt tên (tệp, đường dẫn API, tên hàm xử lý), và agent viết lại 2 hàm `cleanCode`, `codeOrder` trùng với `normalizeCode`, `compareCode` đã có trong `src/lib/text.js`.
