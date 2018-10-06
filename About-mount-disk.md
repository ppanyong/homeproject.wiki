手动挂载

需要声明 hfsplus 否则会只读不能写入

`sudo mount -t hfsplus -o force,rw /dev/sda1 /mnt/1TDisk/`

自动开机挂载：
编辑 sudo nano /etc/samba/smb.conf 

`/dev/sda1       /mnt/1TDisk     hfsplus force,rw          0       0`

支持hfsplus

`sudo apt-get install hfsplus hfsutils hfsprogs`

###多次失败后的解决方法：
`sudo fsck.hfsplus -f /dev/sda1 （这里要加-f 强制关闭日志）`

`sudo umount /mnt/1TDisk/`

`sudo mount -t hfsplus -o force,rw /dev/sdb1 /mnt/1TDisk/`


还有一种情况是
`dmesg | tail. `


https://askubuntu.com/questions/332315/how-to-read-and-write-hfs-journaled-external-hdd-in-ubuntu-without-access-to-os
