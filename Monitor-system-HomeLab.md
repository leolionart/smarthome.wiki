## Thiết lập hệ thống theo dõi Home LAB
![](https://egg.d.pr/i/zRDjAi.jpg)

### Sử dụng Prometheus và InfluxDB để show hiển thị dữ liệu bằng grafana
Tôi muốn theo dõi trực quan các dữ liệu thu thập từ cảm biến, tốc độ mạng hiện tại, tiền điện sử dụng hàng tháng. Tập trung tất cả trên một dashboard
| Serices | Description
|--------------|-------
| Node-RED | Thiết lập các automation flows, tuỳ biến thêm kịch bản mới
| InfluxDB | Chứa dữ liệu log từ Node-RED gửi về
| Prometheus | Đóng vai trò trigger để collect dữ liệu từ các service lấy dữ liệu. Lưu tạm trên RAM
| Node_exporter | Đọc các chỉ số hệ thống linux (CPU, RAM, Nhiệt độ...)
| SNMP_exporter | Đọc các chỉ số trên Mikrotik (tốc độ mạng, số thiết bị đang kết nối)
| Grafana | Đóng vai trò visually các dữ liệu trên dưới dạng dashboard


**NodeRED-Flow**
1. Cài thêm các Palette sau: 
    - node-red-contrib-homebridge-automation
    - node-red-contrib-influxdb
2. Import Flow lấy log sensors từ Homebridge: https://raw.githubusercontent.com/leolionart/smarthome/main/Monitoring/node-red-flow.json
![](https://egg.d.pr/i/FbA9oe.jpg)

### Theo dõi bằng widget & nhận thông báo trên IOS
![](https://egg.d.pr/i/kUYfiu.jpg)

Làm thế nào để biết khi nào cần cập nhật, hệ thống đang bị quá tải hay không, bị sụp nguồn hay không?
1. Cài app [Scriptable](https://scriptable.app/)
2. Tạo mới scripts
3. Sử dụng config: https://raw.githubusercontent.com/leolionart/smarthome/main/Monitoring/homebridgeStatusWidget.js
