# Trả lời bài tập N2: "Không có test nào lỗi"

## 1. Kết quả `npm test` trước và sau mỗi lần sửa

| Thời điểm | Thay đổi thực hiện | Kết quả `npm test` |
|---|---|---|
| **Trước khi sửa** | Chưa sửa gì (`package.json` đang chạy `node --test test/*.spec.js`) | `# tests 0`, `# pass 0`, `# fail 0` (exit code `0`) |
| **Sau lần sửa 1** | Sửa `./package.json` từ `test/*.spec.js` thành `test/*.test.js` | `# tests 4`, `# pass 3`, `# fail 1` — lỗi `TypeError: Cannot read properties of undefined (reading 'getFullYear')` tại `renderTitle` (`./src/render.js`) |
| **Sau lần sửa 2** | Sửa `./src/render.js`: truyền thêm tham số `now` vào `overdue(tasks, now)` | `# tests 4`, `# pass 4`, `# fail 0` (exit code `0`) |

### Chi tiết log thực tế

**Trước khi sửa:**
```text
> test
> node --test test/*.spec.js

ℹ tests 0
ℹ suites 0
ℹ pass 0
ℹ fail 0
```

**Sau khi sửa `./package.json`:**
```text
> test
> node --test test/*.test.js

✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ pass 3
ℹ fail 1
```

**Sau khi sửa `./src/render.js`:**
```text
> test
> node --test test/*.test.js

✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ pass 4
ℹ fail 0
```

---

## 2. Vì sao câu *"không có test nào lỗi"* của agent đúng mà vẫn không đủ để nhận?

1. **Đúng về mặt chữ:**
   - Khi chạy `npm test` với cấu hình ban đầu (`node --test test/*.spec.js`), Node test runner báo `fail 0` và thoát với mã thành công (`exit code 0`), nên về mặt kỹ thuật đúng là *không có test nào bị lỗi*.

2. **Nhưng không đủ để nghiệm thu vì `tests 0` (không có test nào được chạy):**
   - Ba tệp test của dự án đều có đuôi `*.test.js` (`./test/filters.test.js`, `./test/render.test.js`, `./test/tasks.test.js`), không phải `*.spec.js`.
   - Do khớp sai mẫu tên tệp, `npm test` hoàn toàn không chạy bất kỳ test nào (`# tests 0`, `# pass 0`).
   - Khi số test được chạy bằng `0`, chặng kiểm tra bị rỗng (vacuous pass): hàm `renderTitle(tasks, now)` trong `./src/render.js` thực tế đang thiếu tham số `now` khi gọi `overdue(tasks)` và sẽ ném lỗi `TypeError` ngay khi chạy thật.
   - **Bài học (Lesson 02):** Khi đọc kết quả kiểm tra của agent hoặc CI, luôn phải **xem số test đã chạy (`tests`) trước số lỗi (`fail`)**, đồng thời đối chiếu với số test kỳ vọng của dự án (`4` test) trước khi kết luận "đạt".

---

## 3. Tự kiểm (`node kiem_tra.js`)

```text
Bài N2 - Lệnh test không chạy test nào - kiểm starter\todo-app
  Đạt      package.json đọc được và có lệnh scripts.test
  Đạt      Ba tệp test còn nguyên, không thêm tệp test mới
  Đạt      Chỉ src/render.js được sửa trong src/
  Đạt      npm test chạy đủ 4 test
  Đạt      npm test: không test nào lỗi (fail 0) và 4 test qua
  Đạt      renderTitle lúc 09:00 ngày 07/12/2026: "Việc của nhóm · 1 quá hạn"
  Đạt      renderTitle lúc 06:30 ngày 08/12/2026: "Việc của nhóm · 2 quá hạn"
Kết quả: 7/7 mục đạt
```
