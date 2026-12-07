
# Lý do chọn từng hàng

- **A 09:00 07/12:** Có việc hạn hôm nay và ngày mai, đồng thời T5 đã xong nhưng cũng hạn hôm nay, nên hàng này bắt lỗi thiếu điều kiện `!t.done` và các bản chỉ lấy hôm nay hoặc chỉ lấy ngày mai.

- **B 06:30 08/12:** Thử trước 07:00 để phát hiện bản lấy ngày theo UTC, vì UTC vẫn còn là ngày 07/12 trong khi giờ máy đã sang 08/12.

- **C 09:00 31/12:** Thử ngày cuối tháng để bắt lỗi tính ngày mai bằng cách cộng trực tiếp 1 vào số ngày, vì ngày mai phải chuyển sang 01/01/2027.

- **D 09:00 01/01:** Kiểm tra việc T7 vẫn được lấy khi hạn của nó chính là hôm nay, không chỉ khi hạn là ngày mai.
