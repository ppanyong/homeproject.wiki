手动挂载

sudo mount -t hfsplus -o force,rw /dev/sda1 /mnt/1TDisk/

自动开机挂载：
编辑 sudo nano /etc/samba/smb.conf 

/dev/sda1       /mnt/1TDisk     hfsplus force,rw          0       0