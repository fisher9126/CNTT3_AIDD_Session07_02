# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đối chiếu `ex06/docs/specs/room-search.md` với `ex06/docs/plans/room-search.md`, trả lời 4 câu duyệt plan (Lesson 04) và lập lại plan mới trên bản sao `starter-booking-app` (`ex06/app`), không viết code. | Trả về bảng đối chiếu 7 dòng, câu trả lời 4 câu duyệt plan, plan mới gồm 4 task nhỏ trong `ex06/app/docs/plans/room-search.md` và kịch bản tự kiểm Task 1 trong `ex06/review-plan.md`. | Đối chiếu từng hành vi và 4 tiêu chí nghiệm thu trong spec với 4 task mới; kiểm tra không còn task thừa (tầng/thiết bị, làm đẹp). |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Cách tách task cho tính năng tìm phòng trống | Tách thành 4 task độc lập: (1) API `GET /api/rooms/available`, (2) Form 4 ô + validation giờ ở `Rooms.jsx`, (3) Hiển thị kết quả & `"Không còn phòng phù hợp"`, (4) Nối nút `"Đặt phòng này"` sang `BookingForm.jsx`. | Mỗi task sửa rõ file cụ thể, đủ nhỏ để kiểm từng phần (API riêng, UI riêng) và phủ hết 4 hành vi + 4 tiêu chí trong spec. |
| Xử lý Task 2 (lọc tầng/thiết bị) và Task 3 (làm đẹp) của plan cũ | Loại bỏ hoàn toàn khỏi plan mới. | Spec không yêu cầu và bảng `rooms` trong `server/db.js` không có cột tầng/thiết bị. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Không có chỗ lệch so với yêu cầu (agent giữ nguyên code `starter-booking-app` trong `ex06/app` đúng yêu cầu "Không viết code").
- Phát hiện bằng cách nào: Kiểm tra danh sách file trong `ex06/app/server` và `ex06/app/src` không bị chỉnh sửa, chỉ thêm `docs/specs/room-search.md` và `docs/plans/room-search.md`.
- Đã xử lý và kiểm lại ra sao: Đã đối chiếu các đường dẫn file (`server/index.js`, `src/Rooms.jsx`, `src/BookingForm.jsx`, `src/main.jsx`, `src/styles.css`) và dữ liệu seed trong `server/db.js` khớp với kịch bản kiểm của Task 1.
