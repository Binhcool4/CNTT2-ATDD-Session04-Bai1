# Bài 1: Tìm phần còn thiếu trong một yêu cầu

- Họ tên: Triệu Quốc Bình
- Lớp: KS24-CNTT2

Đọc `YEU_CAU_nhap.md` rồi điền vào hai phần dưới. Bài này chủ yếu là đọc và viết.

**Trong thư mục này:** `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác, xem trước khi viết), `todo.js` và `HOP_DONG.md` (app Todo hiện tại, để bạn chạy thử cho biết app in ra gì), `kiem_khung.js` (công cụ kiểm hình thức khung).

**Chạy thử app (không bắt buộc, giúp bạn viết đúng định dạng):** mở terminal trong thư mục này và gõ:
```
node todo.js add "Đặt phòng họp"
node todo.js list
node todo.js done 1
node todo.js list
```

## Phần A. Chấm bốn phần của bản nháp

Với mỗi phần, đánh dấu Đạt hoặc Chưa đạt, và viết **một câu** giải thích: nếu giao đúng bản nháp này cho agent thì agent sẽ phải đoán điều gì?

| Phần | Đạt / Chưa đạt | Agent sẽ phải đoán điều gì? |
|---|---|---|
| Mục tiêu | Chưa đạt | Agent phải đoán lệnh `count` dùng để đếm loại việc nào và cần in kết quả theo định dạng nào. |
| Bối cảnh | Chưa đạt | Agent phải đoán tệp chạy chính, nơi lưu dữ liệu, các lệnh hiện có và cách app biểu diễn trạng thái hoàn thành. |
| Ràng buộc | Chưa đạt | Agent phải đoán những gì không được thay đổi, có được cài gói hay không và lệnh `count` có được ghi dữ liệu không. |
| Tiêu chí hoàn thành | Chưa đạt | Agent phải đoán cần chạy lệnh nào, đầu ra mong đợi là gì và trường hợp nào cần được kiểm tra. |

## Phần B. Viết lại thành bản đủ bốn phần

Dùng mục "Thông tin thêm" trong `YEU_CAU_nhap.md`. Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành viết từ 3 đến 5 gạch đầu dòng, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `count` vào app Todo để in số việc chưa xong theo mẫu `Còn <số> việc chưa xong.`
Bối cảnh: App Todo chạy trong terminal bằng Node 22 với lệnh `node todo.js <lệnh>`. Tệp chính là `todo.js`, dữ liệu lưu trong `todos.json` cùng thư mục; các lệnh hiện có là `add`, `list` và `done`. Một việc chưa xong có trạng thái `[ ]`, việc đã xong có trạng thái `[x]`.
Ràng buộc: Lệnh `count` chỉ đọc dữ liệu, không được ghi đè hay thay đổi `todos.json`. Giữ nguyên hành vi của ba lệnh `add`, `list`, `done`. Chỉ dùng mô-đun có sẵn của Node, không cài gói npm.
Tiêu chí hoàn thành:
- Khi `todos.json` có 3 việc chưa xong, chạy `node todo.js count` in đúng `Còn 3 việc chưa xong.`
- Khi `todos.json` chưa có việc nào, chạy `node todo.js count` in đúng `Còn 0 việc chưa xong.`
- Khi mọi việc trong `todos.json` đã xong, chạy `node todo.js count` in đúng `Còn 0 việc chưa xong.`
- Khi `todos.json` có việc chưa xong, chạy `node todo.js count` in đúng số lượng theo mẫu và giữ nguyên nội dung `todos.json`.
- Khi bắt đầu với `todos.json` chưa có việc nào, lần lượt chạy `node todo.js add "Đặt phòng họp"`, `node todo.js list`, `node todo.js done 1`; kết quả lần lượt là `Đã thêm #1: Đặt phòng họp`, `#1 [ ] Đặt phòng họp`, `Đã xong #1: Đặt phòng họp` như hành vi hiện tại.
```

## Tự kiểm trước khi nộp

- [ ] Chạy `node kiem_khung.js bai1.md 3 5`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Có đủ bốn nhãn, đúng thứ tự.
- [ ] Mục tiêu chỉ nói một việc.
- [ ] Ràng buộc nói rõ cái gì không được đụng tới.
- [ ] Mỗi gạch ở Tiêu chí hoàn thành đọc xong biết ngay gõ lệnh gì, thấy gì thì đạt.
