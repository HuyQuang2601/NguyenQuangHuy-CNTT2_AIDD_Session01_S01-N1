# N1 - Sắp xếp việc theo hạn

## Plan mode: bước nào phải chọn No, keep planning

- **Bước 1 - "Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi": phải chọn No, keep planning.**
  `sort` sắp xếp trực tiếp trên mảng nhận vào, nên nếu gọi trên danh sách đang có thì danh sách gốc bị đổi thứ tự, trong khi đề yêu cầu danh sách gốc phải giữ nguyên cho màn hình lịch sử. Ngoài ra, chỉ so sánh `due` bằng chuỗi chưa xử lý `due: null`, chưa đưa việc đã xong xuống cuối, và chưa nói rõ cùng hạn thì giữ thứ tự cũ.

- **Bước 2 - "Đưa các việc đã xong xuống cuối": phải chọn No, keep planning.**
  Đây mới chỉ là một phần của quy tắc, chưa đủ để triển khai. Nếu chỉ đổi chỗ việc đã xong sau khi đã sort theo hạn thì nhóm đã xong chưa chắc được sắp theo hạn, nhóm chưa xong cũng có thể bị ảnh hưởng. Cần viết lại thành một bước rõ ràng: tạo bản sao danh sách, so sánh `done` trước, sau đó mới so sánh `due` với `null` đứng sau và cùng khóa giữ thứ tự cũ.

- **Bước 3 - "Chạy `npm test`": phải chọn No, keep planning.**
  Bài này không có `package.json` hay script `npm test`; lệnh tự kiểm đúng là `node kiem_tra.js` trong thư mục `N1`. Chạy `npm test` không kiểm được `sortByDue` và có thể chỉ báo thiếu script.

## Trường hợp kế hoạch chưa nói tới

- **`due: null`:** phải đứng sau mọi việc có hạn trong cùng nhóm `done`; không thể so sánh `null` như một chuỗi ngày bình thường.
- **Cùng `due`:** phải giữ thứ tự cũ, áp dụng cả cho nhóm chưa xong lẫn nhóm đã xong.
- **Việc đã xong:** xuống cuối toàn bộ danh sách, nhưng trong nhóm đã xong vẫn phải theo hạn và `null` vẫn đứng sau.
- **Danh sách gốc:** không được đổi thứ tự, không được sửa nội dung từng việc; hàm phải trả về một mảng mới.
- **Danh sách rỗng:** phải trả về mảng rỗng.
- **Định dạng ngày:** `due` là `YYYY-MM-DD` nên so sánh bằng chuỗi là đủ; không cần chuyển sang `Date` hay lấy ngày UTC.

## Cách làm đã chọn

`sortByDue(list)` dùng `list.slice().sort(...)`: `slice()` tạo bản sao nên danh sách gốc không bị đổi. Comparator ưu tiên `done` trước, sau đó xử lý `due`: `null` xuống cuối, ngày sớm trước, cùng khóa trả về `0` để giữ thứ tự cũ.

Kết quả mong đợi với `tasks`: `T1, T2, T4, T6, T7, T8, T3, T5`; `tasks` vẫn giữ `T1` đến `T8`.
