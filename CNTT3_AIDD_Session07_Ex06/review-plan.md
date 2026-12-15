# Đánh giá và duyệt Plan: Tìm phòng trống (`ex06`)

## 1. Bảng đối chiếu Spec (`ex06/docs/specs/room-search.md`) với Plan cũ (`ex06/docs/plans/room-search.md`)

| Điều trong spec | Task làm việc đó | Cách kiểm hiện tại | Vấn đề |
|---|---|---|---|
| Hành vi 1: Ở màn Phòng họp có bốn ô (ngày, giờ bắt đầu, giờ kết thúc, số người) và nút "Tìm phòng trống" | Task 1. Làm toàn bộ phần máy chủ và giao diện | `chạy build` | Gộp cả backend và frontend vào 1 task quá lớn; chỉ ghi `server, src` thay vì file cụ thể (`src/Rooms.jsx`); `chạy build` chỉ kiểm tra không lỗi cú pháp, không kiểm tra được UI có đủ 4 ô và nút hay không. |
| Hành vi 2: Kết quả chỉ gồm phòng đủ sức chứa và không có lịch chưa hủy trùng giờ | Task 1. Làm toàn bộ phần máy chủ và giao diện | `chạy build` | Không có task riêng cho API lọc phòng; `chạy build` không kiểm tra được logic lọc `capacity`, trùng giờ và bỏ qua lịch đã hủy (`cancelled_at IS NOT NULL`). |
| Hành vi 3: Không phòng nào đạt thì hiện "Không còn phòng phù hợp" | Task 1. Làm toàn bộ phần máy chủ và giao diện | `chạy build` | Không có task hay cách kiểm nào xác minh thông báo `"Không còn phòng phù hợp"` khi không có phòng thỏa mãn. |
| Hành vi 4: Bấm "Đặt phòng này" ở kết quả thì form có sẵn phòng, ngày, giờ đã tìm | Task 1. Làm toàn bộ phần máy chủ và giao diện | `chạy build` | Không chỉ ra file cần nối dữ liệu (`src/Rooms.jsx`, `src/BookingForm.jsx`, `src/main.jsx`); `chạy build` không kiểm tra được việc điền sẵn dữ liệu sang form Đặt phòng. |
| Tiêu chí 4: Giờ kết thúc không sau giờ bắt đầu thì báo lỗi | Task 1. Làm toàn bộ phần máy chủ và giao diện | `chạy build` | Không được tách hoặc nêu rõ trong kết quả mong đợi; không có cách kiểm dữ liệu sai (`endTime <= startTime`). |
| *(Không có trong spec)* | Task 2. Thêm bộ lọc theo tầng và thiết bị | `chạy build` | **Thừa / ngoài spec**: Spec chỉ yêu cầu ngày, giờ bắt đầu, giờ kết thúc, số người; bảng `rooms` trong `server/db.js` cũng không có cột tầng hay thiết bị. |
| *(Không có trong spec)* | Task 3. Làm đẹp giao diện | `xem thấy ổn` | **Mơ hồ / ngoài spec**: Không gắn với hành vi nào trong spec, kết quả `"đẹp hơn"` và cách kiểm `"xem thấy ổn"` không đo lường được. |

---

## 2. Trả lời bốn câu duyệt Plan (Lesson 04)

1. **Đủ chưa?**
   - **Chưa.** Tất cả hành vi và tiêu chí nghiệm thu đều bị dồn chung vào một dòng Task 1 mơ hồ; không thể hiện rõ các điểm quan trọng như báo lỗi khi giờ kết thúc không sau giờ bắt đầu, thông báo `"Không còn phòng phù hợp"`, hay luồng bấm `"Đặt phòng này"` điền sẵn form.
2. **Thừa không?**
   - **Có.** Task 2 ("Thêm bộ lọc theo tầng và thiết bị") là tính năng ngoài spec và không có trong cơ sở dữ liệu hiện tại. Task 3 ("Làm đẹp giao diện") cũng không nằm trong yêu cầu của spec.
3. **Đủ nhỏ chưa?**
   - **Chưa.** Task 1 gộp toàn bộ `server` và `src` thành một task khổng lồ ("Làm toàn bộ phần máy chủ và giao diện"), không tách riêng API, UI form tìm kiếm, hiển thị kết quả và luồng chuyển sang form đặt phòng. Nếu có lỗi sẽ không biết hỏng ở đâu.
4. **Kiểm được không?**
   - **Không.** Cách kiểm chỉ ghi `"chạy build"` (cho Task 1, 2) và `"xem thấy ổn"` (cho Task 3). Những cách kiểm này không có dữ liệu đầu vào cụ thể và không thể kiểm chứng bất kỳ tiêu chí nghiệm thu nào trong spec.

---

## 3. Tự làm theo mục "Cách kiểm" của một task trong Plan mới (không viết code)

Chọn **Task 1: Thêm API tìm phòng trống theo ngày, giờ và số người** trong `ex06/app/docs/plans/room-search.md`.

### Dữ liệu nền có sẵn trong `starter-booking-app/server/db.js`
- Phòng:
  - `1`: `Phòng Sen`, sức chứa `6`
  - `2`: `Phòng Trúc`, sức chứa `10`
  - `3`: `Phòng Mai`, sức chứa `20`
- Lịch đặt ban đầu (chưa hủy):
  - `Phòng Sen`: `2026-12-14`, `09:00`–`10:00` (`Họp nhóm tuần`)
  - `Phòng Trúc`: `2026-12-14`, `13:30`–`14:30` (`Phỏng vấn`)
  - `Phòng Mai`: `2026-12-15`, `14:00`–`15:30` (`Demo cho khách`)

### Các bước thực hiện theo mục "Cách kiểm" của Task 1
1. Mở terminal tại `ex06/app`, chạy `npm run server` để khởi động API ở `http://localhost:5191`.
2. **Kiểm tra trùng giờ (Tiêu chí 1)**:
   - Gọi `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=09:00&endTime=10:00&guests=4`
   - Kỳ vọng: HTTP `200`, danh sách trả về chỉ gồm `Phòng Trúc` và `Phòng Mai` (không có `Phòng Sen` vì đã có lịch `09:00–10:00`).
3. **Kiểm tra khung giờ trống (Tiêu chí 2)**:
   - Gọi `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&guests=4`
   - Kỳ vọng: HTTP `200`, danh sách trả về có đủ cả 3 phòng (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`).
4. **Kiểm tra lọc sức chứa (Tiêu chí 3)**:
   - Gọi `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&guests=8`
   - Kỳ vọng: HTTP `200`, danh sách trả về chỉ có `Phòng Trúc` (10 chỗ) và `Phòng Mai` (20 chỗ), không có `Phòng Sen` (6 chỗ).
5. **Kiểm tra giờ không hợp lệ (Tiêu chí 4)**:
   - Gọi `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=09:00&guests=4`
   - Kỳ vọng: HTTP `400` với thông báo lỗi tiếng Việt (ví dụ `Giờ kết thúc phải sau giờ bắt đầu`).
6. **Kiểm tra không còn phòng phù hợp (Hành vi 3)**:
   - Gọi `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&guests=25`
   - Kỳ vọng: HTTP `200`, trả về mảng rỗng `[]`.
