# Xây dựng Home LAB nhu cầu cơ bản
Thông tin cấu hình thiết bị sử dụng trong HomeLABS
| BananaPI | Chi tiết 
|--------------|-------
| CPU | 4 nhân
| RAM | 4G  
| ROM | 32G  
| EMMC | 16G

## 1. Thiết lập môi trường trên BananaPI (BPI M5)


1. Tải image, sử dụng phần mềm Raspberry Pi Imager hoặc BalenaEther để nạp hệ điều hành vào thẻ nhớ
https://wiki.banana-pi.org/Getting_Started_with_M5/M2Pro#Install_Image_to_EMMC
`Chọn Ubuntu để tiện việc cài đặt các service khác`
2. Click vào icon cài đặt để thiết lập sẵn các thông tin tài khoản, ssh, wifi...  
`Hoặc mở boot folder bằng Terminal, gõ lệch sau để tạo truy cập từ xa: touch ssh`
3. Cắm thẻ nhớ và cấp nguồn cho BPi. Truy cập từ xa bằng terminal: ssh pi@192.168.xxx Mật khẩu: bananapi
4. Sử dụng công cụ cài hệ điều hành vào EMMC. Copy file img vào ổ cứng/usb và sử dụng nó để copy (đỡ phải tìm cách copy vào phân vùng hạn hẹp của SD cart). Các bước thực hiện dưới đây
`Nếu dùng SD Card không có nhu cầu dùng bộ nhớ trong thì bỏ qua bước này`
```
 $ sudo apt-get install pv unzip
 $ sudo unzip -p  /mnt/sda1/2023-08-30-ubuntu-20.04-server-bpi-m5-m2pro-aarch64-sd-emmc.img.zip | pv | sudo dd of=/dev/mmcblk0 bs=10M status=noxfer
```

## 2. Setup Docker Compose và Portainer để tiếp tục setup các dịch vụ dưới đây
Sử dụng câu lệnh 
```
$ curl -sk https://raw.githubusercontent.com/leolionart/smarthome/main/Docker_AIO_setup.sh | sudo bash -
```

**Toàn bộ các dịch vụ được sử dụng trên HUB của tôi**
1. qBittorrent: Tải phim
2. Radarr: Quản lí phim lẻ
3. Sonarr: Quản lí phim bộ
4. Prowlarr: Sẽ tìm nguồn tải phim cho 2 cái trên
5. Bazarr: Tự động tải sub việt
6. Homebridge: Kết nối thiết bị vào Homkit
7. Scryted: Camera Homkit
8. Plex: Tự tạo server xem phim ở nhà
9. Watchtower: Tự cập nhật cho các dịch vụ trên
10. Heimdall: Shortcut truy cập tiện ích

> Các config liên quan tới dịch vụ trên đang được lưu trữ ở ổ cứng. Khi setup stack trên docker khai báo đúng volumn sẽ gọi đủ config lên (Restore bằng portainer sẽ có lại toàn bộ config)
> Folder chứa các config file: 

# Thiết lập Nâng cao

Dành cho các nhu cầu theo dõi, thống kê và tuỳ biến sâu dính dáng nhiều tới phần cứng để có thể xài được các cảm biến, thiết bị giá rẻ hoạt động chung với toàn bộ hệ thống hiện tại

## 1. Thiết lập hệ thống theo dõi Home LAB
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

## 2. Với PI-III sử dụng làm HUB Zigbee đa năng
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