# Kế hoạch kiểm thử

Danh sách kịch bản để chạy lại khi sửa firmware, Gateway hoặc CoreIOT. Xem [giải thích firmware](../../firmware/yolouno-door/GIAI_THICH_FIRMWARE.md) để đối chiếu chu trình cửa và [test mạch thật](yolouno-board-test.md) để biết cách thao tác.

| Mốc | Kịch bản | Tiêu chí / minh chứng |
|---|---|---|
| M1 | Status, xác thực, input sai | HTTP/JSON nhất quán; từ chối lệnh sai hoặc không có quyền |
| M1 | Unlock có hạn, reset, mất Gateway | Timer local hoạt động; kiểm tra servo khi boot thực tế |
| M1/M3 | Gửi trùng command ID | Không tái mở hoặc gia hạn; log kết quả nhất quán |
| M3 | Board nhận lệnh nhưng mất phản hồi | Kết quả UNKNOWN, không ghi thành công giả; đối soát trạng thái |
| M2 | Người hợp lệ/lạ, nhiều mặt, camera lỗi | Policy đúng; không cấp quyền khi nhiều mặt hoặc lỗi |
| M2 | Đánh giá threshold | Tách mẫu enrollment/đánh giá; ghi số lần thử, false accept/reject, latency và ánh sáng |
| M3 | Nhận diện đến servo và SQLite | Quyết định quyền và kết quả lệnh riêng, truy vết bằng ID |
| M3/M4 | Mất Internet rồi kết nối lại | Local tiếp tục chạy; event được đồng bộ có giới hạn retry; không phát lại unlock cũ |
| M4 | Remote unlock, sai quyền, hết hạn | CoreIOT → Gateway → board → ACK; từ chối sai quyền/hết hạn |
| M4/M5 | Giữ cửa mở trên 60 giây rồi khép lại | Kiểm tra còi GPIO8, door_held_open, alarm, thông báo và thời điểm Cleared |
| M5 | Người lạ xuất hiện liên tục | Không đếm mỗi frame thành một lượt thử |
| M5 | Dashboard, xóa người dùng | Truy vấn log thật, trạng thái stale rõ ràng; xóa embedding tương ứng |
| T14 | Cập nhật phiên bản mới qua web YoloUNO hoặc thử thêm luồng CoreIOT | Quay phiên bản trước và sau khi mạch khởi động lại. Với CoreIOT, ghi cả `target_fw_version` và `fw_state=UPDATED` của lượt thử mới. |

Ưu tiên mock HTTP/cloud cho lỗi timeout, duplicate và expiry; các test GPIO, nguồn, cảm biến và camera phải được chạy với thiết bị thật. Mỗi bằng chứng lưu cấu hình, phiên bản, bước tái hiện, kết quả mong đợi/thực tế; không chứa token hoặc dữ liệu sinh trắc học không cần thiết.

## Kiểm tra Gateway hai chiều

1. Đóng Serial Monitor, chạy `scripts/start.cmd` và mở dashboard CoreIOT. Xem terminal Gateway để thấy cả USB và MQTT. Tệp `gateway/data/coreiot.log` chỉ ghi phần CoreIOT.
2. Khi cửa khép, chốt khóa và cảm biến ổn định, đối chiếu dòng `[Gateway -> CoreIOT] telemetry` với Latest telemetry. Gateway gửi trạng thái và thống kê khoảng 5 giây một lần.
3. Bấm mở trên CoreIOT. Kiểm tra lần lượt RPC `unlock`, USB `source=COREIOT action=UNLOCK`, phản hồi từ YoloUNO và kết quả RPC cùng ID. Quan sát servo thực tế. MQTT ACK chỉ xác nhận broker nhận thông điệp.
4. Thử FaceID bằng webcam thật. Đối chiếu sự kiện cấp quyền và kết quả lệnh theo `command_id` trong SQLite. Trên CoreIOT kiểm tra lịch sử `event_type` vì giá trị mới nhất có thể đã chuyển sang sự kiện tiếp theo.
5. Dùng tài khoản nhận thật để xác minh thông báo. Lưu thời điểm và kết quả thực tế theo [bảng tiêu chí](../requirements/rubric-evidence.md).

## Nghiệm thu chu trình khóa

| Kịch bản | Kết quả kỳ vọng |
|---|---|
| Mở chốt → kéo cửa → khép đúng hạn | Chỉ khóa sau CLOSED ổn định |
| Mở chốt nhưng không kéo cửa | Hết thời gian chờ, CLOSED ổn định thì khóa |
| Đã mở, quá hạn chưa khép | Cảnh báo; chốt vẫn mở |
| Khép sau cảnh báo | Khóa sau xác nhận; kết thúc cảnh báo |
| Mất Echo sau khi đã xác nhận cửa mở hoặc đóng | Web giữ vị trí gần nhất. Chưa gửi lệnh tự khóa khi thiếu xác nhận khép |
| Một mẫu 5 cm rồi mất Echo | Không xác nhận cửa khép từ một mẫu đơn lẻ |
| Vật cản cố định trong vùng đo | Nếu số đo từ 2 cm đến dưới 7 cm liên tục đủ 1 giây, firmware có thể nhận nhầm cửa đã khép. Kiểm tra vùng đo trên mô hình khi đã tách cơ cấu chốt. |
| Lệnh khóa khi OPEN/UNKNOWN | Từ chối, không phát PWM khóa |
| Lệnh mở lặp trong chu trình | Không reset timer hoặc mở lại |
| Reboot khi cửa mở hoặc thiếu số đo | Không tự gửi PWM khóa/mở. Web hiện dấu gạch ngang đến khi xác định được vị trí |
| Mất Gateway/Wi-Fi | Chu trình local vẫn hoạt động |
