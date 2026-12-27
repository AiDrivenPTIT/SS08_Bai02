# Chưa nộp quỹ Implementation Plan

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách thành viên đang hoạt động chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Thêm `src/dues.js` với hàm tính toán `unpaidLines(entries, members, month)` dùng lại `entriesOfMonth`, `MONTHLY_DUES` (`src/ledger.js`), `monthLabel` (`src/month.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`). Sau đó nối lệnh `unpaid` trong `src/app.js` và thêm test trong `test/dues.test.js`. Dữ liệu `data/` chỉ đọc.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

---

### Task 1: Viết hàm tính danh sách chưa nộp quỹ trong `src/dues.js`

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: `entriesOfMonth`, `MONTHLY_DUES` (`src/ledger.js`), `monthLabel` (`src/month.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`).
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Viết `unpaidLines(entries, members, month)` trong `src/dues.js`**

Lọc các khoản của `month` bằng `entriesOfMonth`; chỉ lấy các khoản nộp (`amount > 0`). Nếu chưa có khoản nộp nào thì trả về `['Tháng ' + monthLabel(month) + ' chưa có khoản nộp nào trong sổ quỹ.']`. Ngược lại, lọc thành viên `active === true`, cộng dồn số tiền nộp theo `samePerson`, tính phần còn thiếu so với `MONTHLY_DUES`, và trả về các dòng đúng định dạng của spec.

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { loadEntries, loadMembers } = require('./src/ledger'); const { unpaidLines } = require('./src/dues'); for (const m of ['2026-11', '2026-10', '2026-12']) console.log(unpaidLines(loadEntries(), loadMembers(), m).join('\n'));"`
Expected:
```
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
Tháng 10/2026: mọi người đã nộp đủ.
Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.
```

---

### Task 2: Nối lệnh `unpaid` vào `src/app.js` và thêm test

**Files:**
- Modify: `src/app.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `unpaidLines` (`src/dues.js`, Task 1), `loadEntries`, `loadMembers` (`src/ledger.js`), `parseMonth` (`src/month.js`).
- Produces: lệnh `node src/app.js unpaid <YYYY-MM>` và bộ test `test/dues.test.js`.

- [ ] **Step 1: Sửa `src/app.js` để hỗ trợ lệnh `unpaid` và viết `test/dues.test.js`**

Nếu thiếu tháng in `Cách dùng: node src/app.js unpaid <YYYY-MM>` ra `console.error` và thoát mã 1; nếu `parseMonth` trả `null` in `Tháng không hợp lệ: <arg> (cần dạng YYYY-MM, ví dụ 2026-11)` ra `console.error` và thoát mã 1; hợp lệ thì in từng dòng của `unpaidLines(...)` và thoát mã 0.

- [ ] **Step 2: Kiểm từng tiêu chí của spec và phần cũ**

Run: `node src/app.js unpaid 2026-11`
Expected:
```
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

Run: `node src/app.js unpaid 2026-10`
Expected: `Tháng 10/2026: mọi người đã nộp đủ.`

Run: `node src/app.js unpaid 2026-12`
Expected: `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

Run: `node src/app.js unpaid 2026-13`
Expected: `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` (mã thoát 1)

Run: `node src/app.js unpaid`
Expected: `Cách dùng: node src/app.js unpaid <YYYY-MM>` (mã thoát 1)

Run: `node src/app.js total 2026-11`
Expected: `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`

Run: `npm test`
Expected: mọi test cũ và mới đều qua (`# fail 0`).
