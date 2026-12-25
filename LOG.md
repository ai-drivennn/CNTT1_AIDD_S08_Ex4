# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Nam
- Lớp: Nhóm chị Linh
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 16/12/2026

## 1. Nhật ký brainstorm

Phần này Nam đã ghi trong lúc hỏi đáp với agent (bản minh họa do người soạn viết, không phải phiên Antigravity ghi lại).

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đọc `AGENTS.md`, `src/routes/tasks.js`, `src/utils/`, `data/tasks.json`, `docs/api.md`; nêu `GET /tasks` đã lọc `done`, trả 400 `INVALID_QUERY`. Hỏi: "Hà và chị Linh cần tìm và lọc để làm gì trên app?" | Câu mở | "Hà: App sắp có màn hình Việc của nhóm với một ô tìm việc và mấy nút lọc." | Lời Hà |
| 2 | Đề xuất ô tìm chỉ trong tên việc, lọc theo người phụ trách, `done`, khoảng hạn, bật nhiều thì thỏa hết. Hỏi: "Khi so tên việc, 'dang nhap' có nên khớp 'đăng nhập' không? Mình đề xuất bỏ dấu, không phân biệt hoa thường." | Lựa chọn | "Hà: Người dùng gõ trên điện thoại nên hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." | Lời Hà |
| 3 | Hỏi: "Ô tìm rỗng thì trả gì, và app gửi tham số server không biết thì sao? Mình đề xuất rỗng là không tìm, tham số lạ bỏ qua như hiện nay." | Lựa chọn | "Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. Gửi tham số mà server không hiểu thì báo lỗi giúp mình." | Lời Hà |
| 4 | Ba cách làm: thêm tham số vào `GET /tasks` (đề xuất), endpoint mới `/tasks/search`, app tự lọc. Hỏi: "Bạn chọn cách nào?" | Cách làm | "Cách 1." | Đồng ý đề xuất |
| 5 | Trình bày phần 1: năm tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`, quy tắc tìm, phác kết quả `q=dang nhap` ra #1, #5. "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Đúng rồi." | Đồng ý đề xuất |
| 6 | Trình bày phần 2: lỗi 400 khi giá trị sai, `assignee_id=9` trả `[]`, `due_from` sau `due_to` lỗi 400, lọc theo hạn vẫn giữ việc chưa có hạn. "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Chị Linh: Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. Thêm: assignee_id rỗng thì báo lỗi như done= hiện nay." | Lời chị Linh |
| 7 | Báo đã ghi `docs/specs/task-search-filter.md`, mời đọc và duyệt. | Khác | Chưa trả lời: đang duyệt spec (mục 3). | Mình quyết (duyệt trước khi trả lời) |

## 2. Quyết định đã chốt

- Ô tìm chỉ tìm trong tên việc, gõ một phần tên là ra (lời Hà, lời chị Linh).
- So tên không phân biệt hoa thường, dấu, khoảng trắng thừa ở đầu, cuối, giữa; đ gõ thành d vẫn khớp (lời Hà; "đ thành d" là đề xuất của agent mình đồng ý).
- Bộ lọc: người phụ trách, xong hay chưa (`done` có sẵn), khoảng hạn tính cả hai đầu; bật nhiều thì thỏa hết (lời Hà).
- Lọc theo hạn bỏ việc chưa đặt hạn (lời chị Linh).
- Ô tìm rỗng là không tìm; tham số lạ trả 400 `INVALID_QUERY` (lời Hà); tham số lọc khác mà rỗng trả 400 (mình quyết, như `done=` hiện nay).
- `assignee_id` không có trong nhóm trả `[]`; `due_from` sau `due_to` trả 400 (đề xuất của agent mình đồng ý).
- Thêm tham số vào `GET /tasks`, không thêm endpoint, phản hồi giữ dạng mảng việc (cách 1, đề xuất của agent; lời Hà về dạng phản hồi).
- Ngoài phạm vi: sắp xếp, chia trang, tìm theo tên người (lời chị Linh).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 6/7 mục đạt (tiêu chí 7 không có các việc; đang có 6 loại trường hợp biên, thiếu khoảng trắng thừa)
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): tự sửa tay. Thêm tiêu chí khoảng trắng thừa (lời Hà); tiêu chí người phụ trách ghi đúng #1, #5 (đếm trên data/tasks.json); khoảng hạn bỏ việc #4 chưa có hạn (lời chị Linh); tham số lạ trả 400 INVALID_QUERY (lời Hà); sửa hai dòng tương ứng ở mục Cách tìm và lọc đã chốt
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: Kết quả: 7/7 mục đạt (6 task, đánh số liên tiếp 1..6, phủ 19/19 tiêu chí của spec).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Đã duyệt kỹ 6 task: mỗi task tách riêng một việc nhỏ (`foldText`, `parseTaskFilter`, `filterTasks`, nối `handleListTasks`, tạo tệp test mới `test/task-search-filter.test.js`, cập nhật `docs/api.md`), `Consumes` chỉ tham chiếu hàm có sẵn và task đứng trước, mọi `Expected:` đều có kết quả cụ thể so được (mã HTTP, danh sách `#id`, `INVALID_QUERY`, `Kiểm tên: 0 lỗi.`, `# fail 0`), không có bước commit tự động (dừng để Nam đọc diff và tự commit đúng `AGENTS.md`). Không cần sửa thêm sau khi kiểm.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 7 | 0 | Không |
| Plan | 1 | 0 | Không |
