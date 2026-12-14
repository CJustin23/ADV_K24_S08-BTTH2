# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn in danh sách người chưa nộp đủ quỹ của một tháng, kèm số còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, trên dữ liệu `data/ledger.json` và `data/members.json` hiện có. Mỗi tiêu chí: lệnh → kết quả in ra đúng từng chữ → mã thoát.

1. Tháng có người chưa nộp đủ (chỉ tính người đang trong nhóm, cộng dồn nhiều lần nộp, so tên bỏ khoảng trắng và không phân biệt hoa thường, không tính khoản chi vào phần đã nộp, giữ thứ tự và tên trong danh sách thành viên): `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Tháng mọi người đang trong nhóm đã nộp đủ: `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. Tháng chưa có khoản nộp nào trong sổ quỹ: `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. Tháng gõ sai dạng (báo lỗi qua stderr như lệnh total): `node src/app.js unpaid 2026-13` → `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
5. Thiếu tháng (báo lỗi qua stderr như lệnh total): `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
6. Phần cũ không đổi: `npm test` qua hết mọi bài kiểm thử (mã thoát 0); `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0.
7. Sổ quỹ không bị sửa sau khi chạy các lệnh trên: `git status --short data/` → không in dòng nào (rỗng) → mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc tự động (chỉ in ra màn hình, chị Linh tự nhắn).
- Ghi hay sửa sổ quỹ trong `data/` (lệnh chỉ đọc dữ liệu).
- Chuyển tiền nộp dư sang tháng sau (ví dụ phần nộp dư tháng trước không cộng sang tháng sau).
- Tính theo ngày vào nhóm hay ngày rời nhóm (chỉ xét trạng thái `active` lúc chạy lệnh).
- Giao diện web.

## Quy tắc tính toán (đã chốt)
- Mức quỹ mỗi người mỗi tháng lấy từ `MONTHLY_DUES` (100.000 đ).
- Chỉ xét thành viên đang trong nhóm (`active: true` trong `data/members.json` tại thời điểm chạy lệnh); giữ đúng thứ tự và tên gốc trong `data/members.json`.
- Chỉ cộng các khoản nộp quỹ (`amount > 0`) thuộc tháng cần xem; nộp nhiều lần trong tháng thì cộng dồn; so tên bằng `samePerson`; khoản chi (`amount < 0`) không tính vào phần đã nộp của người chi.
- Tháng chưa có khoản nộp quỹ (`amount > 0`) nào trong sổ thì in một dòng `Tháng <MM/YYYY> chưa có khoản nộp nào trong sổ quỹ.`, mã thoát 0.
- Tháng có khoản nộp nhưng mọi thành viên đang hoạt động đều đã nộp đủ (`>= MONTHLY_DUES`) thì in một dòng `Tháng <MM/YYYY>: mọi người đã nộp đủ.`, mã thoát 0.
- Tháng có người còn thiếu thì in dòng đầu `Tháng <MM/YYYY>: <số người> người chưa nộp đủ (mức 100.000 đ)` và mỗi người một dòng `- <tên>: còn thiếu <số tiền>` (số tiền in bằng `vnd`), mã thoát 0.
- Thiếu tháng hoặc tháng sai dạng: đọc bằng `parseMonth`, báo lỗi bằng `console.error` như lệnh `total` (câu cách dùng đổi `total` thành `unpaid`), mã thoát 1.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính trong tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm; agent không tự commit.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `unpaid <YYYY-MM>` in ra màn hình. Nhỏ nhất, đúng việc nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/`.
