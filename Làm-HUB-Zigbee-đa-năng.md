## PI-III sử dụng làm HUB Zigbee đa năng
Thiết lập bằng homebridge firmware qua Raspberry Pi Imager để đơn giản quá trình setup
Hoạt động với toàn bộ thiết bị sử dụng sóng Zigbee không kể hãng nào. Lệnh cài đặt tự động để chạy các dịch vụ liên quan

`curl -sk https://raw.githubusercontent.com/leolionart/smarthome/main/Z2M/ZigbeeHub.sh | sudo bash -`
<br>
<br>
<img src="https://egg.d.pr/i/IBIEzi.jpg" width="300">
<br>
<br>
Ở đây tôi sử dụng một RaspberryPI cũ gắn thiết bị bắt sóng Zigbee và đặt ở gần khu vực cảm biến bên thứ 3 cần đưa lên homebridge. Thiết bị này cấu hình yếu nên tôi không đưa nhiều chức năng lên, chỉ phục vụ làm hệ thống khởi động dự phòng khi HUB chính có vấn đề.

**Các dịch vụ đi kèm bao gồm**
1. Docker
2. Hombridge
3. Portainer
4. Mqtt Brocker
5. Zigbee to Mqtt

Lưu ý: Cần USB Dongle để bắt sóng Zigbee. [Hướng dẫn chi tiết tham khảo của bác Mr. Old](https://youtu.be/eTe0UU9oxPE?si=Pccp5agdG_qfdiX8)