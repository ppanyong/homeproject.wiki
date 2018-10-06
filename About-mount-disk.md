手动挂载
需要声明 hfsplus 否则会只读不能写入
sudo mount -t hfsplus -o force,rw /dev/sda1 /mnt/1TDisk/

自动开机挂载：
编辑 sudo nano /etc/samba/smb.conf 

/dev/sda1       /mnt/1TDisk     hfsplus force,rw          0       0

支持hfsplus
sudo apt-get install hfsplus hfsutils hfsprogs

还有一种情况是
dmesg | tail. 
 it said that fylesystem was not cleanly unmounted. So I took the drive to my mac, plugged it in, waited for 1 min, then pushed the "eject" button beside the drive's name so that it's cleanly unmounted, went to pogoplug and voila, it mounted readwrite. 

https://askubuntu.com/questions/332315/how-to-read-and-write-hfs-journaled-external-hdd-in-ubuntu-without-access-to-os
sudo fsck.hfsplus /dev/sdXY 