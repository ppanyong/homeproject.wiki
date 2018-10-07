https://segmentfault.com/a/1190000008540404

sudo apt-get install aria2 
默认配置

开机启动（有冲突 todo）

sudo nano /etc/rc.local

手动启动 sudo aria2c --conf-path=/root/aria2_config

//sudo aria2c --enable-rpc --rpc-listen-all=true --rpc-allow-origin-all -c -D

