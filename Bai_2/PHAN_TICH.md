# Phân tích và thiết kế: chế độ "Phát ngược"

## 1. Input / Output

| Hàm                          | Đầu vào (kiểu dữ liệu)                               | Trả về                                                | Danh sách gốc sau khi gọi                                                                      | Trong các bẫy                                                                                             |
| ---------------------------- | ---------------------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `reversed_copy(playlist)`    | Một đối tượng `Playlist`, gồm `head`, `tail`, `size` | Một đối tượng `Playlist` mới có thứ tự node ngược lại | Không thay đổi node, thứ tự và số lượng phần tử                                                | Danh sách mới không dùng chung node với danh sách gốc; xử lý được danh sách rỗng, một bài và bài trùng mã |
| `reverse_in_place(playlist)` | Một đối tượng `Playlist`                             | `None`                                                | Các node cũ được giữ nguyên nhưng liên kết `next` bị đảo chiều; `head` và `tail` được cập nhật | Không tạo node mới; cập nhật đúng `tail`; xử lý danh sách rỗng, một bài và đảo hai lần liên tiếp          |

## 2. Giải pháp 1: Tạo danh sách mới bằng cách chèn node vào đầu

**Ý tưởng:**

Duyệt danh sách gốc từ đầu đến cuối. Với mỗi node, tạo một node mới chứa cùng giá trị rồi chèn node đó vào đầu danh sách kết quả. Vì các node lần lượt được đưa lên đầu nên thứ tự của danh sách mới sẽ ngược với danh sách ban đầu.

Danh sách gốc không bị thay đổi và hai danh sách không dùng chung node.

**Hình minh họa:**

Danh sách gốc:

```text
ZM001 -> ZM002 -> ZM003 -> ZM004 -> None
```

Thực hiện lần lượt:

```text
Lần 1: ZM001 -> None

Lần 2: ZM002 -> ZM001 -> None

Lần 3: ZM003 -> ZM002 -> ZM001 -> None

Lần 4: ZM004 -> ZM003 -> ZM002 -> ZM001 -> None
```

Kết quả:

```text
Danh sách mới: ZM004 -> ZM003 -> ZM002 -> ZM001 -> None
Danh sách gốc: ZM001 -> ZM002 -> ZM003 -> ZM004 -> None
```

**Mã giả:**

```text
Tạo danh sách kết quả rỗng
current = head của danh sách gốc

Trong khi current khác None:
    Tạo node mới chứa giá trị của current
    next của node mới = head danh sách kết quả
    head danh sách kết quả = node mới

    Nếu tail danh sách kết quả đang rỗng:
        tail = node mới

    Tăng size danh sách kết quả
    current = current.next

Trả về danh sách kết quả
```

## 3. Giải pháp 2: Đảo liên kết trực tiếp tại chỗ

**Ý tưởng:**

Không tạo danh sách mới mà thay đổi trực tiếp hướng liên kết `next` của từng node. Sử dụng ba biến `previous`, `current`, `next_node` để lần lượt đảo liên kết mà không làm mất phần còn lại của danh sách.

Sau khi duyệt xong, node cuối cũ trở thành `head`, node đầu cũ trở thành `tail`.

**Hình minh họa:**

Ban đầu:

```text
ZM001 -> ZM002 -> ZM003 -> ZM004 -> None
```

Sau khi đảo:

```text
ZM004 -> ZM003 -> ZM002 -> ZM001 -> None
```

Các node ban đầu vẫn được giữ nguyên, chỉ thay đổi liên kết giữa chúng.

**Mã giả:**

```text
previous = None
current = head
old_head = head

Trong khi current khác None:
    next_node = current.next
    current.next = previous
    previous = current
    current = next_node

head = previous
tail = old_head
```

## 4. So sánh

| Tiêu chí                  | Giải pháp 1: Tạo bản sao             | Giải pháp 2: Đảo tại chỗ                   |
| ------------------------- | ------------------------------------ | ------------------------------------------ |
| Thời gian (Big-O)         | O(n)                                 | O(n)                                       |
| Bộ nhớ dùng thêm (Big-O)  | O(n)                                 | O(1)                                       |
| Giữ nguyên danh sách gốc? | Có                                   | Không                                      |
| Dễ đọc, dễ bảo trì        | Dễ hiểu, thao tác trên danh sách mới | Cần hiểu rõ cách hoạt động của các con trỏ |
| Phù hợp với bối cảnh      | Phù hợp nút "Xem trước"              | Phù hợp nút "Áp dụng"                      |

**Giải pháp cho nút "Xem trước" và lý do:**

Sử dụng giải pháp 1 (`reversed_copy`). Nút "Xem trước" chỉ cần hiển thị một bản đảo để người nghe kiểm tra thứ tự bài hát. Danh sách đang sử dụng phải được giữ nguyên nên cần tạo một danh sách mới với các node độc lập.

**Giải pháp cho nút "Áp dụng" và lý do:**

Sử dụng giải pháp 2 (`reverse_in_place`). Nút "Áp dụng" cần thay đổi thứ tự của danh sách hiện tại. Đảo trực tiếp các liên kết giúp giữ nguyên toàn bộ node, không cần cấp phát thêm node mới và chỉ sử dụng bộ nhớ phụ O(1).

**Với 10.000 bài, số node tạo thêm của từng giải pháp:**

- Giải pháp 1: tạo thêm 10.000 node mới để xây dựng danh sách đảo.
- Giải pháp 2: tạo thêm 0 node vì chỉ thay đổi các liên kết `next`, `head` và `tail`.

## 5. Chạy tay: đảo tại chỗ ZM001 -> ZM002 -> ZM003

Ban đầu:

```text
ZM001 -> ZM002 -> ZM003 -> None
```

| Sau vòng lặp   | Các biến con trỏ                                           | Các liên kết lúc này                                       |
| -------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| Trước vòng lặp | `previous = None`, `current = ZM001`, `next_node = None`   | `ZM001 -> ZM002 -> ZM003 -> None`                          |
| 1              | `next_node = ZM002`, `previous = ZM001`, `current = ZM002` | `ZM001 -> None`; phần chưa xử lý: `ZM002 -> ZM003 -> None` |
| 2              | `next_node = ZM003`, `previous = ZM002`, `current = ZM003` | `ZM002 -> ZM001 -> None`; phần chưa xử lý: `ZM003 -> None` |
| 3              | `next_node = None`, `previous = ZM003`, `current = None`   | `ZM003 -> ZM002 -> ZM001 -> None`                          |

Sau khi kết thúc vòng lặp:

```text
head = previous = ZM003
tail = old_head = ZM001
```

Kết quả cuối cùng:

```text
ZM003 -> ZM002 -> ZM001 -> None
```

## 6. Kết luận

Hai giải pháp đều có thời gian thực hiện O(n), nhưng khác nhau về bộ nhớ và trạng thái của danh sách gốc.

Giải pháp tạo bản sao phù hợp với chức năng xem trước vì không làm thay đổi danh sách đang sử dụng. Giải pháp đảo tại chỗ phù hợp với chức năng áp dụng vì không tạo node mới và chỉ sử dụng O(1) bộ nhớ phụ.

Việc sử dụng đúng hai giải pháp giúp xử lý được danh sách rỗng, danh sách có một bài, các bài trùng mã và thao tác đảo nhiều lần liên tiếp. Đồng thời, việc cập nhật chính xác `head`, `tail`, `size` giúp các thao tác thêm bài sau khi đảo vẫn hoạt động bình thường.
