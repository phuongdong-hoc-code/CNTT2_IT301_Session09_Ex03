# Phân tích lỗi: hoàn tác, làm lại trong trình soạn mô tả

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | `parts` | `undo_stack` | `redo_stack` |
|---|---|---|---|
| Khởi tạo `ed = DescriptionEditor()` | `[]` | `[]` | `[]` |
| `write("Tai nghe")` | `["Tai nghe"]` | `["Tai nghe"]` | `[]` |
| `write("không dây")` | `["Tai nghe", "không dây"]` | `["Tai nghe", "không dây"]` | `[]` |
| `write("chống ồn")` | `["Tai nghe", "không dây", "chống ồn"]` | `["Tai nghe", "không dây", "chống ồn"]` | `[]` |
| `undo()` (lần 1) | `["Tai nghe", "không dây"]` | `["Tai nghe", "không dây"]` | `["chống ồn"]` |
| `redo()` (lần 1) | `["Tai nghe", "không dây", "chống ồn"]` | `["Tai nghe", "không dây"]` | `[]` |
| `undo()` (lần 2) | `["Tai nghe", "không dây"]` | `["Tai nghe"]` | `["chống ồn"]` |
| `redo()` (lần 2) | `["Tai nghe", "không dây", "chống ồn"]` | `["Tai nghe"]` | `[]` |
| `undo()` (lần 3) | `["Tai nghe", "không dây"]` | `[]` | `["chống ồn"]` |
| `redo()` (lần 3) | `["Tai nghe", "không dây", "chống ồn"]` | `[]` | `[]` |
| `undo()` (lần 4 — gây lỗi) | `["Tai nghe", "không dây"]` | `[]` -> `IndexError` | `[]` |

**Vì sao `undo_stack` rỗng dù mô tả còn hai cụm?**
- Trong mã cũ, phương thức `redo()` chỉ `pop` từ `redo_stack` và `append` vào `parts`, nhưng **không `append` phần tử được làm lại trở về `undo_stack`**.
- Mỗi lần gọi `redo()` rồi `undo()` tiếp theo, `undo()` lại `pop` thêm một phần tử khỏi `undo_stack` (vốn chưa được khôi phục lại sau `redo()`). Sau 3 cặp `redo()` -> `undo()`, `undo_stack` bị rút cạn về `[]` dù `parts` vẫn còn `["Tai nghe", "không dây"]`.

## 2. Sửa redo; kiểm tra lại

- **Cách sửa `redo`:** Khi `self.redo_stack` không rỗng, lấy `part = self.redo_stack.pop()`, thêm `part` vào `self.parts` **đồng thời đẩy `part` trở lại `self.undo_stack`** (`self.undo_stack.append(part)`).
- **Kiểm tra tay chuỗi `"viết A, B; hoàn tác; làm lại; hoàn tác"`:**
  1. `write("A")`: `parts = ["A"]`, `undo_stack = ["A"]`, `redo_stack = []`
  2. `write("B")`: `parts = ["A", "B"]`, `undo_stack = ["A", "B"]`, `redo_stack = []`
  3. `undo()`: `parts = ["A"]`, `undo_stack = ["A"]`, `redo_stack = ["B"]`
  4. `redo()`: `parts = ["A", "B"]`, `undo_stack = ["A", "B"]`, `redo_stack = []`
  5. `undo()`: `parts = ["A"]`, `undo_stack = ["A"]`, `redo_stack = ["B"]`
  - Kết quả mô tả cuối cùng là `"A"` — đúng như kỳ vọng.

## 3. Viết mới rồi làm lại; sửa write

- **Chạy tay `"viết A, B; hoàn tác; viết X; làm lại"` (sau khi sửa `redo`, chưa sửa `write`):**
  1. `write("A")`: `parts = ["A"]`, `undo_stack = ["A"]`, `redo_stack = []`
  2. `write("B")`: `parts = ["A", "B"]`, `undo_stack = ["A", "B"]`, `redo_stack = []`
  3. `undo()`: `parts = ["A"]`, `undo_stack = ["A"]`, `redo_stack = ["B"]`
  4. `write("X")` (chưa xóa `redo_stack`): `parts = ["A", "X"]`, `undo_stack = ["A", "X"]`, `redo_stack = ["B"]`
  5. `redo()`: lấy `"B"` từ `redo_stack` nối vào `parts` -> `parts = ["A", "X", "B"]` (`"A X B"`).
- **Kết quả sai thế nào:** Nhánh lịch sử làm lại cũ (`"B"`) không bị hủy khi bắt đầu nhánh chỉnh sửa mới (`"X"`), làm cụm `"B"` đã bị hoàn tác xuất hiện lại sau `"X"`.
- **Cách sửa `write`:** Thêm cụm mới vào `self.parts`, đẩy vào `self.undo_stack`, và **xóa sạch `self.redo_stack`** (`self.redo_stack.clear()`).

## 4. Sửa undo; vì sao không bao try/except

- **Cách sửa `undo`:** Kiểm tra điều kiện `if self.undo_stack:` trước khi thực hiện `pop` và cập nhật `self.parts`, `self.redo_stack`. Nếu `self.undo_stack` rỗng thì không làm gì và không báo lỗi.
- **Vì sao không nên dùng `try/except` bao quanh toàn bộ hàm:**
  - Dùng `if self.undo_stack:` kiểm tra trạng thái rỗng tường minh, rõ ý định, nhẹ chi phí hơn việc tạo/bắt ngoại lệ `IndexError`.
  - Nếu bao `try/except` toàn bộ hàm (đặc biệt là `except Exception:` hoặc bắt quá rộng), có thể vô tình che giấu các lỗi lập trình thực sự (như lỗi thuộc tính, lỗi kiểu dữ liệu) xảy ra ở các dòng khác trong hàm.

## 5. Big-O

Gọi $n$ là số cụm từ hiện có trong mô tả (`len(self.parts)`):

- `write(part)`: **$O(1)$** (thời gian khấu hao/trung bình cho `list.append` và `list.clear`).
- `undo()`: **$O(1)$** (thao tác `pop` và `append` ở cuối danh sách).
- `redo()`: **$O(1)$** (thao tác `pop` và `append` ở cuối danh sách).
- `text()`: **$O(n)$** (phải duyệt qua toàn bộ $n$ cụm và nối chuỗi bằng `" ".join(self.parts)`).

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hoàn tác khi chưa viết (`ed = DescriptionEditor(); ed.undo()`) | `""` (không báo lỗi) | `""` — Đạt |
| Làm lại khi chưa hoàn tác (`write("A"); write("B"); ed.redo()`) | `"A B"` (không báo lỗi) | `"A B"` — Đạt |
| Hoàn tác hết rồi làm lại hết (`write("A"); write("B"); undo() x 2; redo() x 2`) | `"A B"` | `"A B"` — Đạt |
| Viết mới xen giữa (`write("A"); write("B"); undo(); write("X"); redo()`) | `"A X"` | `"A X"` — Đạt |

## 7. So sánh hai ngăn xếp và một hàng đợi

- Hai ngăn xếp tuân theo cơ chế **LIFO** (*Last-In, First-Out* — vào sau, ra trước), rất khớp với thao tác hoàn tác/làm lại: cụm từ được viết gần nhất phải được **gỡ trước** (`undo`), và cụm vừa bị gỡ gần nhất phải được **khôi phục trước** (`redo`).
- Nếu chỉ dùng **một hàng đợi (FIFO — vào trước, ra trước)**, thao tác lấy ra sẽ rơi vào cụm viết đầu tiên thay vì cụm viết mới nhất, làm sai hoàn toàn logic hoàn tác và làm lại.