
Dành cho các nhu cầu theo dõi, thống kê và tuỳ biến sâu dính dáng nhiều tới phần cứng để có thể xài được các cảm biến, thiết bị giá rẻ hoạt động chung với toàn bộ hệ thống hiện tại

## Thiết lập hệ thống theo dõi Home LAB
![](https://egg.d.pr/i/zRDjAi.jpg)

### Sử dụng Prometheus và InluxDB để show hiển thị dữ liệu bằng grafana
Tôi muốn theo dõi trực quan các dữ liệu thu thập từ cảm biến, tốc độ mạng hiện tại, tiền điện sử dụng hàng tháng. Tập trung tất cả trên một dashboard
1. Promehteus: Chứa metrics trong RAM
2. Grafana: Dựng dashboard trực quan
3. SNMP_exporter: Đọc dữ liệu từ Mikrotik Router
4. Node-exporter: Đọc dữ liệu từ linux. Có thể dùng cadvisor có thể xem chi tiết hơn các node đang chiếm dụng tài nguyên
5. Node-RED: Xây dựng flow dữ liệu đưa vào InluxDB. Chi tiết các flow hữu ích


**NodeRED-Flow**
1. Cài thêm các Palette sau: 
    - node-red-contrib-homebridge-automation
    - node-red-contrib-influxdb
2. Import Flow lấy log sensors từ Homebridge: https://raw.githubusercontent.com/leolionart/smarthome/main/Monitoring/node-red-flow.json
![](https://egg.d.pr/i/FbA9oe.jpg)

### Theo dõi bằng widget & nhận thông báo trên IOS
Làm thế nào để biết khi nào cần cập nhật, hệ thống đang bị quá tải hay không, bị sụp nguồn hay không?
1. Cài app [Scriptable](https://scriptable.app/)
2. Tạo mới scripts
3. Sử dụng config: https://raw.githubusercontent.com/leolionart/smarthome/main/Monitoring/homebridgeStatusWidget.js
