Tạo NAS server với Samba
$ sudo apt install samba samba-common-bin -y

$ sudo nano /etc/samba/smb.conf

# Cấu hình theo mẫu như sau ở dưới cùng (nhớ chỉnh path đúng thực tế)
```
[NAS]
path = /mnt/sda1
writeable = yes
guest ok = yes
create mask = 0777
directory mask = 0777
NASpath = /mnt/sda1
```

$ sudo /etc/init.d/smbd restart


Setup mount ổ đĩa tự động

1. Allow the Raspberry Pi to read and interpret exFAT drives
sudo apt install exfat-fuse | sudo apt install exfat-utils -ys
2. Mounting the Drive to the Raspberry Pi
- Kiểm tra danh sách ổ đĩa: $ lsblk
- Tạo điểm mount: $ sudo mkdir -p /mnt/sda1
- Mount: $ sudo mount /dev/sda1 /mnt/sda1
- Cấp quyền: $ sudo chown -R pi:pi /mnt/sda1


# Cấp riêng quyền đọc ghi cho pi trong folder bất kỳ
$ sudo chown -R pi:pi /mnt/sda1/Film
# Kiểm tra phân quyền
$ ls -l /mnt/sda1
# Thêm user vào nhóm đã được phân quyền
$ sudo usermod -aG pi leolion

Thêm user khác 
 $ sudo useradd leolion
Tạo mật khẩu cho user SMB
 $ sudo smbpasswd -a leolion

3. Cấu hình tự mount
	$ sudo nano /etc/fstab
UUID=a63e1694-79fe-4d7d-9e69-a9d4f67ce28a /mnt/sda1 ext4 defaults,auto,users,rw,nofail,noatime 0 0
