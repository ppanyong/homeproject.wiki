配置详情

###Samba 配置

安装samba

`sudo apt-get install samba samba-common-bin`

配置samba

`sudo nano /etc/samba/smb.conf` 

[My1TDisk]

path=/mnt/1TDisk

valid users=pi

public=yes

writable=yes

create mask = 0755

read only = no



重启服务
`sudo service smbd restart`