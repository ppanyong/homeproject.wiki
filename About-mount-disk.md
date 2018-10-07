由于硬盘是 mac 格式化，是hfsplus类型，所以有些麻烦，修改如下：

安装支持hfsplus的插件

`sudo apt-get install hfsplus hfsutils hfsprogs`

#### 自动开机挂载：

编辑 `sudo nano /etc/fstab` 

`/dev/sda1       /mnt/1TDisk     hfsplus force,rw,user,auto          0       0`


###多次失败后的解决方法：
`sudo fsck.hfsplus -f /dev/sda1 （这里要加-f 强制关闭日志）`


还有一种情况是
`dmesg | tail. ` 可以看到只读的原因

