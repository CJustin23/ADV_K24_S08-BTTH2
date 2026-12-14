# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt (`docs/specs/unpaid-dues.md`). Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff, agent không tự commit.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách thành viên đang trong nhóm chưa nộp đủ quỹ của một tháng (kèm số tiền còn thiếu) để chị Linh nhắn nhắc.

**Architecture:** Tạo mô-đun tính toán riêng `src/dues.js` (xuất `unpaidMembers` và `unpaidLines`) tái sử dụng các hàm có sẵn trong `src/ledger.js`, `src/month.js`, `src/format.js`, `src/people.js`; viết unit test trong `test/dues.test.js`. `src/app.js` chỉ đọc đối số, kiểm tra tháng bằng `parseMonth`, gọi `unpaidLines`, in kết quả và đặt mã thoát. Dữ liệu `data/` chỉ đọc.

**Tech Stack:** Node 22, CommonJS (`require`, `module.exports`), `node:test` và `node:assert` (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`); không cài thêm gói npm.
- Phần tính toán nằm riêng trong `src/dues.js`; `src/app.js` chỉ nối lệnh, in kết quả và đặt mã thoát.
- Tái sử dụng `parseMonth`, `monthLabel` (`src/month.js`), `loadEntries`, `loadMembers`, `entriesOfMonth`, `MONTHLY_DUES` (`src/ledger.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`); không viết hàm thay thế.
- Lỗi in bằng `console.error`, mã thoát 1.
- Không sửa `data/` (sổ quỹ thật của nhóm), kể cả khi chạy thử.
- `npm test` phải qua hết sau mỗi task trước khi báo xong.
- Agent không tự commit: xong mỗi task thì dừng để Nam đọc diff, Nam tự quyết định việc lưu thay đổi.

---

### Task 1: Tạo `src/dues.js` tính người đang trong nhóm còn thiếu quỹ và viết unit test

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` (`src/ledger.js`); `monthLabel` (`src/month.js`); `vnd` (`src/format.js`); `samePerson` (`src/people.js`).
- Produces: `unpaidMembers(entries, members, month)` trả mảng `{ name, paid, missing }` theo đúng thứ tự `members` cho thành viên đang hoạt động còn thiếu; `unpaidLines(entries, members, month) -> string[]` trả các dòng cần in.

- [ ] **Step 1: Viết `unpaidMembers` và `unpaidLines` trong `src/dues.js`**

Dùng CommonJS (`require`, `module.exports`). Trong `unpaidMembers(entries, members, month)`:
- Lấy các khoản của tháng bằng `entriesOfMonth(entries, month)` và chỉ giữ khoản nộp quỹ (`amount > 0`); bỏ qua mọi khoản chi (`amount <= 0`).
- Duyệt `members` theo đúng thứ tự trong `data/members.json`, bỏ qua thành viên có `active !== true`.
- Với mỗi thành viên đang hoạt động, cộng dồn `amount` các khoản nộp có tên khớp bằng `samePerson(entry.name, member.name)`.
- Nếu `paid < MONTHLY_DUES`, thêm `{ name: member.name, paid, missing: MONTHLY_DUES - paid }` vào kết quả (giữ đúng tên gốc trong `data/members.json`).

Trong `unpaidLines(entries, members, month)`:
- Gọi `unpaidMembers(entries, members, month)` lấy danh sách còn thiếu `owing`.
- Trả về mảng dòng gồm dòng đầu `` `Tháng ${monthLabel(month)}: ${owing.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})` `` theo sau là từng dòng `` `- ${item.name}: còn thiếu ${vnd(item.missing)}` ``.

- [ ] **Step 2: Viết unit test trong `test/dues.test.js`**

Dùng `node:test` và `node:assert` theo đúng kiểu của `test/report.test.js`:
- Kiểm `unpaidLines(loadEntries(), loadMembers(), parseMonth('2026-11'))` trả đúng 3 dòng: `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ`.
- Qua dữ liệu tháng 11 xác nhận: cộng dồn hai lần nộp của Bình (`"bình "` và `"Bình"`), khoản chi `-120000` của Linh không làm giảm phần đã nộp, thành viên đã rời nhóm (`An`, `active: false`) không xuất hiện.

- [ ] **Step 3: Chạy kiểm thử**

Run: `npm test`
Expected (mã thoát 0): toàn bộ bài kiểm thử hiện có và bài kiểm thử mới đều qua (fail 0).

- [ ] **Step 4: Dừng để Nam đọc diff**

Báo kết quả `npm test` và dừng tại đây để Nam kiểm tra diff của `src/dues.js` và `test/dues.test.js` trước khi sang Task 2.

---

### Task 2: Nối lệnh `unpaid` vào `src/app.js` cho tháng hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`); `loadEntries`, `loadMembers` (`src/ledger.js`); `unpaidLines` (`src/dues.js`).
- Produces: nhánh lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách người còn thiếu ra stdout và trả mã thoát 0.

- [ ] **Step 1: Thêm nhánh `command === 'unpaid'` trong `src/app.js`**

Nạp thêm `loadMembers` từ `./ledger` và `unpaidLines` từ `./dues`. Trong `main(args)`, thêm nhánh `if (command === 'unpaid')` đọc tháng bằng `parseMonth(monthText)`, gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng bằng `console.log` và trả về `0`. Không viết tính toán trong `src/app.js`; giữ nguyên nhánh `total`.

- [ ] **Step 2: Kiểm lệnh `unpaid` trên tháng có người còn thiếu và chạy test**

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0):
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

Run: `npm test`
Expected (mã thoát 0): toàn bộ bài kiểm thử đều qua (fail 0).

- [ ] **Step 3: Dừng để Nam đọc diff**

Báo kết quả các lệnh kiểm tra và dừng tại đây để Nam kiểm tra diff của `src/app.js` trước khi sang Task 3.

---

### Task 3: Xử lý hai trường hợp biên dữ liệu trong `src/dues.js` (đã nộp đủ và chưa có khoản nộp)

**Files:**
- Modify: `src/dues.js`
- Modify: `test/dues.test.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `MONTHLY_DUES` (`src/ledger.js`); `monthLabel` (`src/month.js`).
- Produces: `unpaidLines(entries, members, month) -> string[]` trả một dòng báo riêng khi tháng chưa có khoản nộp dương nào hoặc khi mọi thành viên đang hoạt động đều đã nộp đủ.

- [ ] **Step 1: Bổ sung hai nhánh biên trong `unpaidLines` ở `src/dues.js`**

- Lọc các khoản nộp quỹ của tháng: `const payments = entriesOfMonth(entries, month).filter((e) => e.amount > 0)`.
- Nếu `payments.length === 0` (tháng chưa ghi khoản nào hoặc chỉ có khoản chi âm): trả mảng một phần tử `` `Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.` ``.
- Gọi `unpaidMembers(entries, members, month)`; nếu `owing.length === 0`: trả mảng một phần tử `` `Tháng ${monthLabel(month)}: mọi người đã nộp đủ.` ``.
- Giữ nguyên định dạng in khi `owing.length > 0`.

- [ ] **Step 2: Bổ sung unit test trong `test/dues.test.js`**

Thêm các bài kiểm thử:
- Tháng `2026-10` trên sổ thật (mọi người đang trong nhóm đã nộp đủ dù Linh có khoản chi `-80000`) trả `['Tháng 10/2026: mọi người đã nộp đủ.']`.
- Tháng `2026-12` trên sổ thật (chưa có khoản nộp nào) trả `['Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.']`.
- Dữ liệu mẫu chỉ có khoản chi âm trong tháng vẫn trả `['Tháng <MM/YYYY> chưa có khoản nộp nào trong sổ quỹ.']`.

- [ ] **Step 3: Kiểm lệnh `unpaid` với hai trường hợp biên và chạy test**

Run: `node src/app.js unpaid 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: mọi người đã nộp đủ.`

Run: `node src/app.js unpaid 2026-12`
Expected (mã thoát 0): `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

Run: `npm test`
Expected (mã thoát 0): toàn bộ bài kiểm thử đều qua (fail 0).

- [ ] **Step 4: Dừng để Nam đọc diff**

Báo kết quả các lệnh kiểm tra và dừng tại đây để Nam kiểm tra diff của `src/dues.js` và `test/dues.test.js` trước khi sang Task 4.

---

### Task 4: Bổ sung báo lỗi thiếu tháng, sai dạng trong `src/app.js` và kiểm hồi quy

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`).
- Produces: xử lý lỗi đối số cho `node src/app.js unpaid` và `node src/app.js unpaid <sai dạng>` in qua `console.error`, mã thoát 1.

- [ ] **Step 1: Thêm kiểm tra đối số tháng cho nhánh `unpaid` trong `src/app.js`**

Trong nhánh `command === 'unpaid'`, trước khi gọi `unpaidLines`, bổ sung hai kiểm tra giống hệt lệnh `total`:
- Nếu `monthText === undefined`: gọi `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` và trả về `1`.
- Gọi `const month = parseMonth(monthText);`. Nếu `!month`: gọi `console.error` với chuỗi `` `Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)` `` và trả về `1`.
- Giữ nguyên toàn bộ nhánh `total` hiện có; không sửa `data/`.

- [ ] **Step 2: Kiểm báo lỗi đối số, phần cũ không đổi và sổ `data/`**

Run: `node src/app.js unpaid 2026-13`
Expected (mã thoát 1): `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `node src/app.js unpaid`
Expected (mã thoát 1): `Cách dùng: node src/app.js unpaid <YYYY-MM>`

Run: `node src/app.js total 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`

Run: `npm test`
Expected (mã thoát 0): toàn bộ bài kiểm thử đều qua (fail 0).

Run: `git status --short data/`
Expected (mã thoát 0): không in dòng nào (rỗng).

- [ ] **Step 3: Dừng để Nam đọc diff cuối cùng**

Báo kết quả toàn bộ các lệnh kiểm tra để Nam kiểm tra diff cuối cùng và tự quyết định việc lưu thay đổi.
