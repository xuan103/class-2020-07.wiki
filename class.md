1 
mkdir -p ~/cnt/bin

*bin 里放要執行的程式

2
nano .bashrc

在最後方打上 `export PATH=/home/bigred/cnt/bin:$PATH`

PATH 為環境變數

3
exit

須離開重新登入才會生效

4
env

_=/usr/bin/env

看到此行表示成功

5
sudo nano /etc/hosts

127.0.0.1 localhost
192.168.40.254 gw
192.168.40.10 mas01
192.168.40.20 wka01
192.168.40.21 wka02
192.168.40.22 wka03
192.168.40.23 wka04
192.168.40.30 ds01

(原檔案里的資料全部清除)

6
scp /etc/hosts mas01:~

7
ssh mas01 sudo cp hosts /etc/hosts

`ssh blue@mas03`

`sudo nano /etc/group`
sudo:x:27:blue,bigred

`sudo nano /etc/sudoers`
%sudo   ALL=(ALL:ALL) NOPASSWD:ALL

驗證：
bigred@gw:~$ `ssh mas01 sudo cat /etc/shadow`

blue@WKA03:~$ ping wka01
PING wka01 (192.168.51.20) 56(84) bytes of data.
64 bytes from wka01 (192.168.51.20): icmp_seq=1 ttl=64 time=0.458 ms
64 bytes from wka01 (192.168.51.20): icmp_seq=2 ttl=64 time=0.234 ms

8
`nano cnt/bin/sysinfo`

#!/bin/bash

#!/bin/bash

for x in mas01 wka01 wka02 wka03 wka04 ds01

do
 ssh $x free -mh
done

`chmod +x cnt/bin/sysinfo`


9
`nano cnt/bin/sysprep`

#!/bin/bash

for x in mas01 wka01 wka02 wka03 wka04 ds01

do
 ssh $x sudo apt-get update
 ssh $x sudo apt-get upgrade -y
 ssh $x sudo apt-get install openjdk-8-jdk
done

`chmod +x cnt/bin/sysprep`







