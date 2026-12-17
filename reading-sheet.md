# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Trần Đăng Việt
Lớp: CNTT1

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh | Mã HTTP | Các việc trả về hoặc mã lỗi |
|---|---|---|
| `node scripts/try-request.js GET /tasks` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=false"` | 200 | #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=maybe"` | 400 | INVALID_QUERY |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?assignee=3"` | 200 | #1, #2, #3, #4, #5, #6 |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server hiện tại bỏ qua (lờ đi) các tham số truy vấn mà nó không biết và vẫn trả về HTTP 200 kèm đầy đủ cả 6 việc như chưa lọc.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Tiêu chí kiểm tra tìm gần đúng (chuỗi con) trong tên việc trả về đúng các việc khớp. |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Các tiêu chí trường hợp biên cho ô tìm: tìm không dấu, không phân biệt hoa thường và bỏ khoảng trắng thừa đầu, cuối, giữa hai chữ. |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau | Chị Linh | Ngoài phạm vi | Một dòng trong mục Ngoài phạm vi (chưa hỗ trợ tìm theo tên người phụ trách) và quy định ô tìm chỉ so trên trường title. |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Các tiêu chí lọc theo từng tiêu chí (người phụ trách, trạng thái done, khoảng ngày hạn) và tiêu chí kết hợp nhiều bộ lọc cùng lúc theo điều kiện AND. |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Tiêu chí trường hợp biên xác nhận khi lọc theo khoảng ngày hạn thì việc có due_date là null (#4) không nằm trong kết quả. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Tiêu chí trường hợp biên kiểm tra khi truyền tham số tìm với giá trị rỗng thì trả HTTP 200 và đủ cả danh sách 6 việc. |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Tiêu chí trường hợp biên xác nhận khi không có việc nào khớp thì trả về HTTP 200 kèm mảng rỗng `[]`. |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | Tiêu chí kiểm tra khi truyền tham số lạ không được hỗ trợ thì trả về HTTP 400 với mã lỗi `INVALID_QUERY`. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Quy định và tiêu chí xác nhận dữ liệu trả về giữ nguyên dạng mảng JSON các đối tượng việc đủ trường như `GET /tasks` cũ. |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Một dòng trong mục Ngoài phạm vi (chưa làm sắp xếp và phân trang; giữ nguyên thứ tự danh sách hiện tại). |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Bỏ qua, không đưa vào spec vì là tin nhắn sinh hoạt nội bộ không liên quan đến yêu cầu tính năng. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- Tên chính xác của các tham số truy vấn cho tìm kiếm và lọc (ví dụ `q`, `assignee_id`, `due_from`, `due_to`) sẽ đặt là gì?
- Khi lọc theo khoảng ngày hạn mà người dùng chỉ gửi một đầu (chỉ ngày bắt đầu hoặc chỉ ngày kết thúc), hoặc ngày bắt đầu lớn hơn ngày kết thúc, hoặc ngày sai định dạng (`2026-02-30`), server xử lý ra sao (báo lỗi 400 hay trả mảng rỗng)?
- Khi truyền mã người phụ trách không phải số nguyên dương (ví dụ `abc`, `-1`) hoặc là số hợp lệ nhưng không có trong danh sách thành viên (ví dụ `999`), server trả lỗi 400 `INVALID_QUERY` hay trả về 200 với mảng rỗng `[]`?
- Khoảng lọc hạn "từ ngày ... đến ngày ..." có tính cả hai ngày biên (`>=` và `<=`) không, và khi các tham số lọc khác gửi giá trị rỗng (ví dụ `done=`, `due_from=`) thì bỏ qua hay báo lỗi 400?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): Request Review

## Tự kiểm trước khi nộp

- [x] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [x] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [x] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [x] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.
