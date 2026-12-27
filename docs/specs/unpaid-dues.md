# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (đã được Nam duyệt và sửa) · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn chạy `node src/app.js unpaid <YYYY-MM>` để in danh sách thành viên đang trong nhóm chưa nộp đủ quỹ tháng kèm số tiền còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau mà không ghi gì vào sổ quỹ.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu là `data/ledger.json` và `data/members.json` hiện có (`MONTHLY_DUES = 100000`). Mỗi tiêu chí: lệnh → các dòng in ra đúng từng chữ → mã thoát.
1. Tháng có người chưa nộp đủ (cộng dồn nhiều lần nộp, so tên bằng `samePerson`, không tính khoản chi và bỏ qua người `active: false`): `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Tháng mọi thành viên đang hoạt động đã nộp đủ (khoản chi không trừ vào phần đã nộp): `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. Tháng chưa có khoản nộp nào trong sổ quỹ: `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. Tháng sai dạng: `node src/app.js unpaid 2026-13` → `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
5. Thiếu tham số tháng: `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
6. Không ảnh hưởng phần cũ và không ghi dữ liệu: `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0; `npm test` → qua hết, mã thoát 0; `git status --short data/` → không in gì.

## Ngoài phạm vi
- Tự động gửi tin nhắn nhắc cho thành viên.
- Ghi hoặc sửa dữ liệu trong `data/ledger.json` hay `data/members.json`.
- Chuyển tiền nộp dư tháng trước sang tháng sau.
- Tính thành viên theo ngày vào hoặc ngày rời nhóm (chỉ xét `active` lúc chạy lệnh).
- Giao diện web.
