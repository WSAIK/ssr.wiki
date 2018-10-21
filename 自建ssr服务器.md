**国内、外有许多好用的vps和服务器主机产品：比如 Vultr、SugarHosts、BandwagonHost（搬瓦工VPS）、RAKSmart、Linode等......这里我比较推荐的是_Vultr_，因为vultr是按小时计费，且可以随时删除和开通新的服务器（不同的服务器就是不同的IP）。新开一个服务器只要0.01美元，如果你运气不好开出来被墙的IP，没有关系你可以删除它重新开一个服务器，因为是按小时计费所以总费用也只有0.01美元。**

***

**购买服务器（vultr）**

vultr注册地址： [vultr注册](https://www.vultr.com/?ref=7369394) （日本、洛杉矶、英国、法国、德国、荷兰、澳大利亚等15个机房，kvm框架，最低2.5美元/月。）

**最近官方修改了产品价格，最低2.5美元/月（仅ipv6），用不了ipv6的可以选择3.5美元/月的**

付款方式支持信用卡、PayPal、比特币、支付宝和微信支付，新用户使用信用卡或PayPal支付会有一定的金额赠送（不定期活动）

![充值](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021193749.png)

一旦部署好服务器就开始计费，不管有没有使用，即使处于关机状态仍然会继续计费。不同位置的服务器的速度不同，即使是相同位置的服务器速度也会有区别，会因为通信公司和线路的不同而受到影响，是具体情况而定。

**vultr全球机房测试用ip：**

`德国-108.61.210.117` `巴黎-108.61.209.127` `荷兰-108.61.198.102` `伦敦-108.61.196.101` `新加坡-45.32.100.168`
`纽约-108.61.149.182` 

`日本-108.61.201.151` `芝加哥-107.191.51.12` `亚特兰大-108.61.193.166` `迈阿密-104.156.244.232`
`西雅图-108.61.194.105` 

`达拉斯-108.61.224.175` `加州硅谷-104.156.230.107` `洛杉矶-108.61.219.200` `澳大利亚-108.61.212.117`

测试后可以使用这个网站试试看国内大部分地区是否可以ping通，如果希望其他地区的人可以访问，这一步是有必要的

http://ping.chinaz.com/

**接下来开通服务器**

![选择服务器位置](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021205931.png)

![服务器操作系统](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021212304.png)

![服务器套餐](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021211007.png)
**3.5美元的已经够用了**

![附加功能](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021211312.png)

![开通服务器](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021211504.png)

**开通服务器后可以查看服务器详细信息**

![服务器信息](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021213403.png)

![服务器信息](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021213736.png)

***

**部署服务器**

**记住服务器用户名和密码，下面需要使用[XShell](https://www.netsarang.com/products/xsh_overview.html)工具进行远程连接管理服务器，也可以使用其他终端模拟器进行远程连接，比如：[PuTTY](https://www.putty.org/)、[Termius](http://www.termius.com/)等......这里我将使用XShell做演示**

下载安装好之后打开软件，会弹出这个窗口，点击新建

![部署](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021215541.png)

![部署](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021215759.png)

正常连接的话会弹出这个对话框

![部署](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021215903.png)

![部署](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021215947.png)

![部署](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021220135.png)

![部署](https://raw.githubusercontent.com/wiki/WSAIK/ssr/images/20181021220259.png)

**没有弹出用户名和密码的输入框，那么你开到的可能是一个被墙的IP，这样你需要重新开新的服务器，需要多尝试一下！**

***

复制以下脚本到终端，按顺序来：

1. `yum -y install wget`

2. `wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubi/doubi/master/ssr.sh`

3. `chmod +x ssr.sh`

4. `bash ssr.sh`

备用脚本：

1. `yum -y install wget`

2. `wget -N --no-check-certificate https://softs.wtf/Bash/ssr.sh`

3. `chmod +x ssr.sh`

4. `bash ssr.sh`

***

bash ssr.sh命令是用来执行ssr.sh脚本，以后要管理也可以使用这个命令

