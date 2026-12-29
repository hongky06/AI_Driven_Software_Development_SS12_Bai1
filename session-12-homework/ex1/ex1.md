# Bài 1: Đỏ đúng lý do hay sai lý do

Họ tên: ...
Lớp: ...

Hà viết năm bản nháp test cho Task 1 của plan "tìm kiếm và lọc" (hàm `foldText(text)` trong `src/utils/text.js`, chưa có code). Các bản nháp nằm ở `todo-api/draft-tests/`. Đề và tiêu chí: `todo-api/docs/specs/search-and-filter.md` (tiêu chí 2 đến 6), Task 1 trong `todo-api/docs/plans/search-and-filter.md`.

**Chạy từng tệp** (đứng trong thư mục `todo-api`, Git Bash hoặc PowerShell):

```
node --test draft-tests/a-lowercase.test.js
node ../check.mjs red draft-tests/a-lowercase.test.js
```

Làm tương tự với `b-letter-d`, `c-real-titles`, `d-spaces`, `e-no-diacritics`.

## Phần A. Ghi kết quả trước khi sửa, rồi sửa

Cột "Trước khi sửa" ghi đúng một trong ba cụm: `Đỏ đúng lý do`, `Đỏ sai lý do`, `Xanh khi chưa có code`.
Cột "Dòng lỗi hoặc dấu hiệu" chép dòng lỗi thật (ví dụ `Cannot find module ...`) hoặc điều bạn thấy (ví dụ `pass 2` khi chưa có code).
Cột cuối trả lời câu của buổi 11: sau khi sửa, code `foldText` sai chỗ nào thì test này đỏ?

| Tệp | Trước khi sửa | Dòng lỗi hoặc dấu hiệu | Đã sửa gì | Code sai chỗ nào thì test này đỏ |
|---|---|---|---|---|
| a-lowercase | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | giữ nguyên | Không chuyển chữ hoa thành chữ thường, không bỏ dấu, không đổi `Đ` thành `d`, hoặc trả sai khi đầu vào là chuỗi rỗng `''` (ví dụ trả `null`/`undefined`). |
| b-letter-d | Đỏ sai lý do | `SyntaxError: missing ) after argument list` | Thêm dấu `)` bị thiếu cuối dòng 7: `assert.equal(foldText('Đặt phòng họp tầng 3'), 'dat phong hop tang 3');` | Chỉ gọi `normalize('NFD')` mà quên đổi riêng `Đ` hoa hoặc `đ` thường thành `d`, hoặc không bỏ dấu/không hạ chữ thường. |
| c-real-titles | Đỏ sai lý do | `Cannot find module '../data/task.json'` | Sửa đường dẫn sai ở dòng 4 từ `../data/task.json` thành `../data/tasks.json`. | Không bỏ dấu tiếng Việt, không chuyển chữ hoa thành chữ thường, hoặc không đổi `Đ` thành `d` khi xử lý tên việc thật trong `data/tasks.json`. |
| d-spaces | Xanh khi chưa có code | `pass 2`, `fail 0` (chạy xanh dù chưa có `src/utils/text.js`) | Đổi sang import và gọi `foldText` từ `../src/utils/text` thay vì `cleanTitle` từ `../src/utils/input`; sửa kỳ vọng thành `assert.equal(foldText('  đăng   nhập '), 'dang nhap')` và `assert.equal(foldText('   '), '')`. | Không bỏ khoảng trắng đầu/cuối, không gộp nhiều khoảng trắng liên tiếp ở giữa thành một khoảng trắng, không trả `''` cho chuỗi chỉ có khoảng trắng (ví dụ trả `null` hay `'   '`), hoặc không bỏ dấu/đổi `đ` thành `d`. |
| e-no-diacritics | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | Thay `console.log(result)` ở test 1 bằng `assert.equal(foldText('Sửa lỗi đăng nhập'), 'sua loi dang nhap');` và thay `assert.ok(...)` ở test 2 bằng `assert.equal(foldText('VIẾT HƯỚNG DẪN'), 'viet huong dan');`. | Không bỏ dấu tiếng Việt (mũ, móc, râu, thanh điệu), không đổi `đ` thành `d`, hoặc không chuyển chữ hoa có dấu sang chữ thường. |

Tệp nào đã đúng thì cột "Đã sửa gì" ghi `giữ nguyên`.

## Phần B. Một câu

Tệp `e-no-diacritics` đỏ đúng lý do. Vì sao vẫn phải sửa? Vì tệp chỉ đỏ do dòng `require('../src/utils/text')` dừng ngay đầu tệp trước khi chạy thân test; bên trong, test 1 không có lệnh `assert` nào (chỉ `console.log`) còn test 2 chỉ dùng `assert.ok(...)` nên khi có code rồi, dù `foldText` trả sai (thậm chí trả nguyên chuỗi có dấu, chữ hoa) thì hai test này vẫn xanh và không canh được tiêu chí 2, 3.

## Tự kiểm trước khi nộp

- [ ] Không tạo `src/utils/text.js` (bài này chỉ sửa test, code là việc của agent ở buổi sau).
- [ ] Không xóa test nào trong năm tệp; không dùng `skip`, `todo`, `only`.
- [ ] Đứng trong thư mục `ex1`, chạy `node check-ex1.mjs`: mọi dòng là `Đạt`.
