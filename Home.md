# Xây dựng HomeLAB | Phục vụ media, smarthome, automation
<p align="center">
    <img src="https://user-images.githubusercontent.com/3979615/78016493-9b89a800-7396-11ea-9442-414ad9ffcdf2.png" width="250">
</p>

## Thiết lập các ứng dụng cơ bản với Docker Compose
Kết nối ssh qua Terminal và thiết hành past script này vào và ngồi đợi
```
curl -sk https://raw.githubusercontent.com/leolionart/smarthome/main/HomeLab_basic_setup.sh | sudo bash -
```
### Chỉ thiết lập môi trường, các tiện ích khác thực hiện cài đặt thủ công bằng Stack qua Portainer Web
| Serices | Description
|--------------|-------
| Docker | Dễ dàng cài đặt các dịch vụ được đóng gói sẵn
| Portainer | Quản lý trực quan trên nền tảng web  
| Watchtower |  Tự cập nhật phiên bản cho các dịch vụ trong portainer
| Homebridge | Kết nối thiết bị vào HomeKit
| Scryted | Đưa các camera không hỗ trợ HomeKit lên nền tảng Apple Home

## Thiết lập nâng cao tất cả dịch vụ
Kết nối ssh qua Terminal và thiết hành past script này vào và ngồi đợi
```
Đang lập trình script mới
```

![](https://egg.d.pr/i/TuTrWz.jpg)


### Chứa toàn bộ dịch vụ cho HomeKit và giải trí
| Serices | Description
|--------------|-------
| Docker | Dễ dàng cài đặt các dịch vụ được đóng gói sẵn
| Portainer | Quản lý trực quan trên nền tảng web  
| Watchtower |  Tự cập nhật phiên bản cho các dịch vụ trong portainer
| Homebridge | Kết nối thiết bị vào HomeKit
| Scryted | Đưa các camera không hỗ trợ HomeKit lên nền tảng Apple Home
| Plex | Tự tạo server xem phim ở nhà
| qBittorrent | Tải phim
| Radarr | Quản lí phim lẻ
| Sonarr | Quản lí phim bộ
| Prowlarr | Sẽ tìm nguồn tải phim cho 2 cái trên
| Bazarr | Tự động tải sub việt, sub anh theo tên phim
| Heimdall | Shortcut truy cập các ứng dụng chứ nhiều port quá không nhớ
| Prometheus | Đóng vai trò trigger để collect dữ liệu từ các service lấy dữ liệu. Lưu tạm trên RAM
| Node-RED | Thiết lập các automation flows, tuỳ biến thêm kịch bản mới
| InfluxDB | Chứa dữ liệu log từ Node-RED gửi về
| Node_exporter | Đọc các chỉ số hệ thống linux (CPU, RAM, Nhiệt độ...)
| SNMP_exporter | Đọc các chỉ số trên Mikrotik (tốc độ mạng, số thiết bị đang kết nối)
| Grafana | Đóng vai trò visually các dữ liệu trên dưới dạng dashboard

## Thiết lập HUB chạy Zigbee
```
curl -sk https://raw.githubusercontent.com/leolionart/smarthome/main/Z2M-RPI/ZigbeeHub_setup.sh | sudo bash -
```

---

<img align="left" src="https://egg.d.pr/i/kpmlm3.jpg" alt="HomeKit" height="120" width="120" />


### HomeKit
[HUB Zigbee đa năng](https://github.com/leolionart/smarthome/wiki/L%C3%A0m-HUB-Zigbee-%C4%91a-n%C4%83ng)  <br> [HomeBridge](https://github.com/leolionart/smarthome/wiki/%C4%90%C6%B0a-thi%E1%BA%BFt-b%E1%BB%8B,-camera-l%C3%AAn-Apple-Homekit#thi%E1%BA%BFt-l%E1%BA%ADp-homebridge) | [Scryted Camera](https://github.com/leolionart/smarthome/wiki/%C4%90%C6%B0a-thi%E1%BA%BFt-b%E1%BB%8B,-camera-l%C3%AAn-Apple-Homekit#thi%E1%BA%BFt-l%E1%BA%ADp-scryted)

---

<img align="left" src="https://egg.d.pr/i/mODiov.jpg" alt="Movie" height="120" width="120"/>

### MovieHub
[Server Giải trí](https://github.com/leolionart/smarthome/wiki/MovieHUB) <br> [Grafana + NodeRED + InfluxDB + Prometheus](https://github.com/leolionart/smarthome/wiki/Monitor-system-HomeLab)
