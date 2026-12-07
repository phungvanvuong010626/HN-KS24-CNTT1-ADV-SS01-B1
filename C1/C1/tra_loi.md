# C1. Việc đến hạn hôm nay — trả lời

## Các dòng sai trong diff

| Dòng | Sai ở đâu | Hậu quả |
|---|---|---|
| `const today = now.toISOString().slice(0, 10);` | `toISOString()` đổi thời điểm sang giờ UTC rồi mới cắt ngày, không phải ngày theo giờ máy. | Ở Việt Nam (UTC+7), từ 00:00 đến 06:59 sáng, ngày UTC vẫn là hôm qua: lúc 06:30 ngày 08/12 hàm coi "hôm nay" là 07/12 nên hiện T2 thay vì T4, T6. Ở múi giờ âm (ví dụ UTC-5) thì sai vào buổi tối, ngày bị nhảy sang mai. |
| `return tasks.filter(t => t.due === today);` | Chỉ so hạn, bỏ mất điều kiện "chưa xong" trong định nghĩa. | Việc đã xong mà hạn hôm nay vẫn bị hiện, ví dụ lúc 09:00 ngày 07/12 hàm sai sẽ trả T2 và T5 (T5 đã xong). |

Hai dòng `function ...{` và `}` không sai.

Nam bấm thử lúc 09:00 ngày 07/12 thấy có T2 vì 09:00 giờ VN = 02:00 UTC cùng ngày, ngày UTC trùng ngày máy nên lỗi múi giờ không lộ. Nhưng bản agent trả về cả T5 (đã xong); Nam chỉ nhìn "có T2" mà không đối chiếu đủ kết quả mong đợi nên bỏ sót.

## Bản sửa

```js
function dueToday(tasks, now) {
  const today = todayLocal(now);
  return tasks.filter(t => !t.done && t.due === today);
}
```

- Dùng `todayLocal` của mã nền (lấy năm/tháng/ngày theo giờ máy) nên đúng ở mọi múi giờ.
- Thêm `!t.done` cho đúng định nghĩa. Việc không có hạn (`due: null`) không bằng chuỗi ngày nên tự bị loại.
- `filter` tạo mảng mới, không đổi `tasks`, giữ thứ tự.

## Bảng kiểm

| Thời điểm (giờ máy) | Mong đợi | Bản agent (máy UTC+7) |
|---|---|---|
| 09:00 ngày 07/12 | T2 | T2, T5 |
| 06:30 ngày 08/12 | T4, T6 | T2, T5 |
| 23:30 ngày 06/12 | T1 | T1, T3 |
| 00:00 ngày 01/01/2027 | T7 | (trống — ngày UTC là 31/12) |
