docs/specs/task-search-filter.md

# Plan: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

**Mục tiêu:** Mở rộng `GET /tasks` để hỗ trợ các tham số truy vấn `q`, `done`, `assignee_id`, `due_from`, `due_to` theo đúng 19 tiêu chí trong `docs/specs/task-search-filter.md`, giữ nguyên dạng phản hồi mảng việc và mọi hành vi cũ.

**Kiến trúc:** Tách hai module tiện ích mới trong `src/utils/` — `src/utils/text.js` (chuẩn hóa chữ tiếng Việt để so khớp) và `src/utils/task-filter.js` (đọc, kiểm tham số và lọc danh sách việc). `handleListTasks` trong `src/routes/tasks.js` gọi hai hàm này và trả lỗi qua `sendError(..., 400, 'INVALID_QUERY', ...)`. Test tự động đặt trong tệp mới `test/task-search-filter.test.js` (không sửa `test/tasks.test.js` có sẵn), cập nhật bảng hợp đồng ở `docs/api.md`.

**Công nghệ:** Node 22, CommonJS, `node:http`, `node:test`, không cài thêm gói npm.

---

### Task 1: Thêm hàm chuẩn hóa chữ `foldText`

**Files:**
- Create: `src/utils/text.js`

**Interfaces:**
- Consumes: `cleanTitle` (`src/utils/input.js`, đang có).
- Produces: `foldText(text) -> string` — bỏ khoảng trắng thừa ở đầu, cuối và giữa các từ; chuyển về chữ thường; bỏ dấu tiếng Việt (`normalize('NFD')` và xóa dấu kết hợp); đổi `đ`/`Đ` thành `d`; chuỗi rỗng, toàn khoảng trắng hoặc không phải chuỗi thì trả `""`.

- [ ] **Step 1:** Tạo `src/utils/text.js`, viết `foldText(text)` gọi `cleanTitle(text)` (nếu `null` thì trả `""`), chuyển chữ thường, đổi `đ` thành `d`, chuẩn hóa NFD và xóa `/[\u0300-\u036f]/g`. Xuất `{ foldText }`.
- [ ] **Step 2:** Chạy lệnh kiểm các trường hợp chữ hoa, dấu tiếng Việt, chữ `đ`, khoảng trắng thừa và chuỗi rỗng.

Run: `node -e "const { foldText } = require('./src/utils/text'); console.log(JSON.stringify([foldText('  ĐĂNG   Nhập '), foldText('Đặt phòng họp'), foldText('Gửi báo cáo tuần'), foldText('   '), foldText('')]))"`
Expected: `["dang nhap","dat phong hop","gui bao cao tuan","",""]`

---

### Task 2: Thêm hàm đọc và kiểm tham số `parseTaskFilter`

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` (`src/utils/input.js`, đang có); `isValidDate` (`src/utils/date.js`, đang có); `foldText` (Task 1).
- Produces: `parseTaskFilter(query: URLSearchParams) -> { filter } | { error: string }`, trong đó `filter` gồm `{ q: string | null, done: boolean | null, assigneeId: number | null, dueFrom: string | null, dueTo: string | null }`.

- [ ] **Step 1:** Tạo `src/utils/task-filter.js`, định nghĩa tập tên tham số hợp lệ `ALLOWED_PARAMS = new Set(['q', 'done', 'assignee_id', 'due_from', 'due_to'])`. Nếu `query` chứa khóa nào ngoài tập này, trả `{ error: ... }`.
- [ ] **Step 2:** Xử lý từng tham số trong `parseTaskFilter(query)`:
  - `q`: nếu có, chuẩn hóa bằng `foldText(query.get('q'))`; nếu kết quả `""` thì đặt `q = null` (ô tìm rỗng coi như không tìm).
  - `done`: nếu có, gọi `parseFlag(query.get('done'))`; nếu `undefined` (kể cả rỗng) trả `{ error }`.
  - `assignee_id`: nếu có, gọi `parseId(query.get('assignee_id'))`; nếu `null` (kể cả rỗng hay chữ `abc`) trả `{ error }`.
  - `due_from`, `due_to`: nếu có, kiểm bằng `isValidDate(...)`; nếu `false` (kể cả rỗng hay `2026-02-30`) trả `{ error }`.
  - Nếu có cả `dueFrom` và `dueTo` mà `dueFrom > dueTo` thì trả `{ error }`.
  - Xuất `{ parseTaskFilter }`.
- [ ] **Step 3:** Chạy lệnh kiểm các đầu vào sai và đầu vào hợp lệ.

Run: `node -e "const { parseTaskFilter } = require('./src/utils/task-filter'); for (const s of ['assignee_id=abc', 'assignee_id=', 'due_from=2026-02-30', 'due_from=2026-12-14&due_to=2026-12-10', 'assignee=3', 'done=maybe', 'q=', 'q=  ĐĂNG   Nhập &assignee_id=3&done=false']) { const r = parseTaskFilter(new URLSearchParams(s)); console.log(s, '=>', r.error ? 'ERR' : JSON.stringify(r.filter)); }"`
Expected:
```text
assignee_id=abc => ERR
assignee_id= => ERR
due_from=2026-02-30 => ERR
due_from=2026-12-14&due_to=2026-12-10 => ERR
assignee=3 => ERR
done=maybe => ERR
q= => {"q":null,"done":null,"assigneeId":null,"dueFrom":null,"dueTo":null}
q=  ĐĂNG   Nhập &assignee_id=3&done=false => {"q":"dang nhap","done":false,"assigneeId":3,"dueFrom":null,"dueTo":null}
```

---

### Task 3: Thêm hàm lọc danh sách việc `filterTasks`

**Files:**
- Modify: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `foldText` (Task 1), `parseTaskFilter` (Task 2).
- Produces: `filterTasks(tasks, filter) -> Task[]` — giữ nguyên thứ tự gốc của `tasks`, chỉ giữ các việc thỏa đồng thời tất cả điều kiện khác `null` trong `filter` (`foldText(t.title).includes(filter.q)`, `t.done === filter.done`, `t.assignee_id === filter.assigneeId`, và khi có `dueFrom` hoặc `dueTo` thì loại việc có `t.due_date === null`, đồng thời kiểm `t.due_date >= filter.dueFrom` và `t.due_date <= filter.dueTo`).

- [ ] **Step 1:** Viết `filterTasks(tasks, filter)` trong `src/utils/task-filter.js` và xuất `{ parseTaskFilter, filterTasks }`.
- [ ] **Step 2:** Chạy lệnh kiểm trực tiếp trên `data/tasks.json` với các trường hợp tìm tên, lọc đơn, lọc kết hợp, khoảng hạn và không có kết quả.

Run: `node -e "const tasks = require('./data/tasks.json'); const { parseTaskFilter, filterTasks } = require('./src/utils/task-filter'); const ids = s => filterTasks(tasks, parseTaskFilter(new URLSearchParams(s)).filter).map(t => t.id); console.log(JSON.stringify({ q: ids('q=dang nhap'), dd: ids('q=dat phong'), emptyQ: ids('q='), miss: ids('q=thanh toán'), combo: ids('q=bao cao&assignee_id=2&done=false'), range: ids('due_from=2026-12-10&due_to=2026-12-14'), toOnly: ids('due_to=2026-12-31'), noMember: ids('assignee_id=9') }));"`
Expected: `{"q":[1,5],"dd":[4],"emptyQ":[1,2,3,4,5,6],"miss":[],"combo":[3],"range":[2,3,5],"toOnly":[1,2,3,5,6],"noMember":[]}`

---

### Task 4: Nối bộ lọc vào `handleListTasks` và kiểm 19 tiêu chí spec qua HTTP

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseTaskFilter` (Task 2), `filterTasks` (Task 3), `sendJson` và `sendError` (`src/utils/http.js`, đang có), `readTasks` (`src/store.js`, đang có).
- Produces: `handleListTasks(req, res, params, query)` phục vụ `GET /tasks` với các tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`, trả HTTP 200 mảng việc hoặc HTTP 400 với mã lỗi `INVALID_QUERY`.

- [ ] **Step 1:** Trong `src/routes/tasks.js`, import `{ parseTaskFilter, filterTasks }` từ `../utils/task-filter` và cập nhật `handleListTasks`: gọi `const parsed = parseTaskFilter(query)`; nếu `parsed.error` thì `return sendError(res, 400, 'INVALID_QUERY', parsed.error)`; ngược lại `sendJson(res, 200, filterTasks(readTasks(), parsed.filter))`.
- [ ] **Step 2:** Kiểm các tiêu chí tìm kiếm 1–7 trên bản sao `data/tasks.json` qua `scripts/try-request.js`.

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: HTTP 200, mảng gồm việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"`
Expected: HTTP 200, mảng gồm việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, mảng gồm việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=dat phong"`
Expected: HTTP 200, mảng gồm việc #4.

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập "`
Expected: HTTP 200, mảng gồm việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, đủ 6 việc #1, #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?q=thanh toán"`
Expected: HTTP 200, `[]`.

- [ ] **Step 3:** Kiểm các tiêu chí lọc và kết hợp 8–13.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`
Expected: HTTP 200, mảng gồm việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"`
Expected: HTTP 200, mảng gồm việc #5.

Run: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"`
Expected: HTTP 200, mảng gồm việc #3.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, mảng gồm việc #2, #3, #5.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"`
Expected: HTTP 200, mảng gồm việc #1, #2, #3, #5, #6 (không có việc #4 vì `due_date: null`).

Run: `node scripts/try-request.js GET "/tasks?assignee_id=9"`
Expected: HTTP 200, `[]`.

- [ ] **Step 4:** Kiểm các tiêu chí đầu vào lỗi và giữ phần cũ 14–19.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, `error.code` là `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, `error.code` là `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"`
Expected: HTTP 400, `error.code` là `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`
Expected: HTTP 400, `error.code` là `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee=3"`
Expected: HTTP 400, `error.code` là `INVALID_QUERY`.

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, đủ 6 việc #1, #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, `error.code` là `INVALID_QUERY`.

---

### Task 5: Thêm bộ test tự động cho tìm kiếm và lọc `GET /tasks`

**Files:**
- Create: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: `startApp` (`test/test-helpers.js`, đang có), `handleListTasks` (Task 4).
- Produces: Tệp test mới `test/task-search-filter.test.js` kiểm tự động đủ 19 tiêu chí của `docs/specs/task-search-filter.md` mà không sửa `test/tasks.test.js`.

- [ ] **Step 1:** Tạo `test/task-search-filter.test.js` dùng `node:test`, `node:assert/strict` và `startApp` với 6 việc mẫu giống `data/tasks.json`. Viết các test kiểm:
  - Tìm `q`: một phần tên, hoa thường, không dấu, `đ`→`d`, khoảng trắng thừa, `q=` rỗng, không khớp `[]`.
  - Lọc `assignee_id`, `done`, kết hợp `q` + `assignee_id` + `done`, khoảng hạn `due_from` + `due_to`, một đầu `due_to` bỏ việc `due_date: null`, thành viên không tồn tại `assignee_id=9` trả `[]`.
  - Lỗi 400 `INVALID_QUERY`: `assignee_id=abc`, `due_from=2026-02-30`, `due_from=2026-12-14&due_to=2026-12-10`, `assignee_id=`, `assignee=3`, `done=maybe`.
- [ ] **Step 2:** Chạy riêng tệp test mới.

Run: `node --test test/task-search-filter.test.js`
Expected: toàn bộ test trong `test/task-search-filter.test.js` qua (`# fail 0`), mã thoát 0.

---

### Task 6: Cập nhật `docs/api.md` và chạy kiểm tra cuối

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `handleListTasks` (Task 4), `test/task-search-filter.test.js` (Task 5).
- Produces: Dòng `GET /tasks` trong `docs/api.md` mô tả đầy đủ các tham số truy vấn `q`, `done`, `assignee_id`, `due_from`, `due_to` và lỗi `400 INVALID_QUERY`.

- [ ] **Step 1:** Cập nhật dòng `GET /tasks` trong bảng ở `docs/api.md` ghi rõ các tham số `?q=`, `done=true|false`, `assignee_id=`, `due_from=YYYY-MM-DD`, `due_to=YYYY-MM-DD` (kết hợp AND, `q=` rỗng bỏ qua, lọc hạn bỏ việc chưa có hạn), trả về 200 mảng việc, lỗi 400 `INVALID_QUERY`.
- [ ] **Step 2:** Chạy lệnh kiểm đủ của nhóm.

Run: `npm run check`
Expected: in `Kiểm tên: 0 lỗi.`, tất cả test (test cũ và `test/task-search-filter.test.js`) qua hết (`# fail 0`), mã thoát 0.

- [ ] **Step 3:** Xác nhận `data/` không bị thay đổi, sau đó dừng để Nam đọc diff và tự thực hiện bước commit (không tự commit theo `AGENTS.md`).

Run: `git status --short data/`
Expected: không in gì (đầu ra rỗng), mã thoát 0.
