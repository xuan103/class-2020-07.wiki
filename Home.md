Welcome to the wiki!

ssh bigred@118.163.47.126 -p 22163

* 建立 Linux 使用著

帳號： `sudo useradd -m -s /bin/sh rbean`

密碼： `sudo passwd rbean`

修改帳號： `sudo nano /etc/passwd`

更改使用著集群組： `sudo chown zbean:zbean /home/zbean`

刪除帳號： `sudo userdel -r zbean`

* 建立 協同作業 目錄

`nano kong.conf`

    export PROJECT_NAME="Kong"
    export PROJECT_USER_NAME="k101 k102 k103"
    export PROJECT_DIR="/kong"


`echo ‘export PROJECT_NAME="Kong"`

    export PROJECT_USER_NAME="k101 k102 k103"
    export PROJECT_DIR="/kong"’ > kong.conf














