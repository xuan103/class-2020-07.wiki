Welcome to the wiki!

* * * 
## 目錄

*   [linux kernel 改裝](#kernel)

*   [1. 取得套件檔案清單](#org)

*   [2. 更新套件](#two)

*   [3. 清除更新安裝檔案](#three)

* * *

<h1 id="kernel">linux kernel 改裝  （upboard uart）</h1> 

* kernel 負責硬體的管理（整個電腦硬體的管理）

    * cpu 的執行，記憶體，網路卡，硬碟及顯示卡的管理

* linux.org （.org 為非營利基金會 -- Torvalds）

* GNU 設計了 bash (gnu.org)

* 自由軟體基金會 — Richard stallman （理查· 史托曼）

    * 使用 C 語言

* Linux 作業系統

    * 使用「X.org」- X.window （視窗軟體）

        * Gnome為桌面管理系統

    * 組成：kernel, shell, x.org

* Linux：

    * Desktop - kernel + shell + x.org + gnome + server

    * Server - kernel + shell + server (SB)

![sb](https://github.com/xuan103/class-2020-07/blob/master/sb.png)

<h1 id="org">1. 取得套件檔案清單</h1> 

輸入： `sudo apt-get update` <br />

* 用來取得遠端更新伺服器的套件檔案清單。

​<h2 id="two">2. 更新套件</h2> 

輸入： `sudo apt-get -y dist-upgrade` <br />

* upgrade: 系統將現有的 Package 升級, 如果有相依性的問題, 而此相依性需要安裝其它新的 Package 或影響到其它 Package 的相依性時, 此 Package 就不會被升級, 會保留下來.

* dist-upgrade: 可以聰明的解決相依性的問題, 如果有相依性問題, 需要`安裝/移除`新的 Package, 就會試著去`安裝/移除`它. 

    (所以通常這個會被認為是有點風險的升級) <br /> <br />

<h2 id="three">3. 清除更新安裝檔案</h2> 

輸入： `sudo apt-get clean` <br />

* 清除更新時所下載回來的更新 (安裝) 檔案。<br /> <br />




<h2 id="references">參考文件</h2>

- https://en.wikipedia.org/wiki/Linus_Torvalds#Linux

- https://linux.org/



