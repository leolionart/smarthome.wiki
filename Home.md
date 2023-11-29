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