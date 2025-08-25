国内直接访问github不太稳定，一般都要使用其他加速工具，但加速工具本身也有稳定性问题，在安全上还会有风险。这些问题，我们可以在海外购买一台云主机，安装一个访问网关去解决。

注意：【1】该方案需要使用洋葱头浏览器，并且只能使用洋葱头浏览器。【2】由于chatGPT的限制，不建议使用香港的云主机

第一步：购买云主机
Windows, linux操作系统的云主机都可以，如果你手头恰好有云厂商打折时购买的海外云主机可以直接使用。如果没有，可以参考下面的流程购买。以下，以购买阿里支新加坡云主机为例。

登录阿里云控制台在ECS产品中，创建实例。

![alt](https://i.imgur.com/eos5klB.png)

地域选择“新加坡”，如果你选择的是ubuntu操作系统，硬件配置方面可以低一些，比如1vCPU 0.5GB内存完全可以满足要求。如果是Windows操作系统，则要内在大一些，至少1C2GB

![alt](https://i.imgur.com/rGyGDFT.png)

建议选择Ubuntu2404镜像并确保选择了“分配公网IPv4地址”，为了保证体验，建议使用按流量付费。新加坡的流量费为0.53RMB/GB，带宽可以拉到100Mbps。由于是个人使用，不对外服务，不用担心受到攻击导致流量损失。

![alt](https://i.imgur.com/AUfFLYO.png)

在云主机的“登录凭证”项，建议选择“自定义密码”，选择“root”用户后，输入两次密码。
![alt](https://i.imgur.com/EcAwaKs.png)

选择购买时长，确认费用后下单购买即可。

![alt](https://i.imgur.com/Jdyo8Xv.png)

稍等几分钟后，系统在线后便可进行下方的步骤。

第二步：下载安装贝锐洋葱头并登录

访问https://yct.oray.com/download ，根据操作系统的版本下载洋葱头PC版浏览器，安装后登录。建议使用微信扫码登录，建议选择“企业用途”，这样功能更多。并且可以组团使用。

![alt](https://i.imgur.com/jSXvUGo.png)

第二步：在内网电脑上安装访问网关
在内网找一台电脑，它需要【1】能访问互联网【2】能访问内网应用【3】它可以一直开机。这有点类似于内网穿透或组网客户端。可以使用闲置的设备，或者在自己的工作电脑上安装，也可以使用VMWare虚拟机。只要满足上面三个条件就可以。

在新标签页中，点击“管理团队”按钮，进入团队控制台。

![alt](https://i.imgur.com/xFxV0Z8.png)

在访问网关菜单中，根据操作系统下载并在内网选定的电脑上安装访问网关。本示例中安装的是Ubuntu操作系统，需要选择Linux版访问网关。点击复制安装命令。

![alt](https://i.imgur.com/2HnN7FW.png)

在阿里云控制台，远程访问刚刚购买的云主机，点击“登录”按钮。

![alt](https://i.imgur.com/a2RPNuV.png)

复制了洋葱头网关的安装命令之后，在web terminal中，右键选择粘贴。

![alt](https://i.imgur.com/LWrm3AQ.png)

浏览器访问粘贴板时会弹框时确认，选择“允许”。

![alt](https://i.imgur.com/iwsEkN5.png)

回车即可完成安装。

![alt](https://i.imgur.com/DSKkasv.png)

第三步：配置网关使其可以被用户自由选择
如下图所示，在“用户自由选择”列中，打开“允许”开关。

![alt](https://i.imgur.com/Aa5Tw3I.png)


第四步：通过网关访问内网网站
在洋葱头打开新标签页，点击右上角的“网关助手”插件

![alt](https://i.imgur.com/3Ot6g1A.png)

选择“指定代理”，并选择刚刚在新加坡安装的那台访问网关，正常访问github和chatGPT即可。

![alt](https://i.imgur.com/KpR7aMa.png)

此时，洋葱头浏览器将自动使用刚刚安装的网关访问目标网站。

![alt](https://i.imgur.com/gUTpvJ8.png)