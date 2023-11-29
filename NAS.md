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