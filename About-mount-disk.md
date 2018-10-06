手动挂载
需要声明 hfsplus 否则会只读不能写入
sudo mount -t hfsplus -o force,rw /dev/sda1 /mnt/1TDisk/

自动开机挂载：
编辑 sudo nano /etc/samba/smb.conf 

/dev/sda1       /mnt/1TDisk     hfsplus force,rw          0       0

支持hfsplus
sudo apt-get install hfsplus hfsutils hfsprogs