### serial transmission wifi probe

产品图片如下：

![](https://img.alicdn.com/imgextra/i1/116050204/TB2VXvskStYBeNjSspkXXbU8VXa_!!116050204.jpg)

淘宝商城：[购买](https://szdoit.taobao.com/category-1369066270.htm?spm=2013.1.w5842-18262659628.12.ca2d32bbstlqT1&search=y&parentCatId=1369066269&parentCatName=WiFi%CC%BD%D5%EB&catName=%B4%AE%BF%DAWiFi%CC%BD%D5%EB#bd)

纯串口传输使用起来比较简单，可参考以下步骤：

#### 1. 安装驱动

在使用该探针模块时，需要使用TTL转串口的模块，比如，[CP2102模块](https://item.taobao.com/item.htm?spm=a1z10.3-c.w4002-16902819260.40.3571335dRMPozR&id=567392205241), [PL2303](https://item.taobao.com/item.htm?spm=a1z10.3-c.w4002-16902819260.43.3571335dRMPozR&id=567467254445)，点击[驱动下载](https://github.com/SmartArduino/DOITWiKi/wiki/%E9%A9%B1%E5%8A%A8%E4%B8%8B%E8%BD%BD)下载相应的驱动；按下图对应位置连接好。

![](https://img.alicdn.com/imgextra/i3/116050204/TB2Dgtqc_CWBKNjSZFtXXaC3FXa_!!116050204.jpg)

#### 2. 打开软件

直接通过串口即可读取数据，串口波特率设置为 115200,其它选项默认。在[使用说明和软件](https://pan.baidu.com/s/1dFmXZgP)下载并打开目**探针PC调试工具- 四博智联-WiFi探测上位机-设置工具.ex**软件名为**四博智联-WiFi探测上位机-设置工具**，然后点击**打开串口**，可得如下图所示的结果。
![https://img.alicdn.com/imgextra/i3/116050204/TB2fbH_cQZmBKNjSZPiXXXFNVXa_!!116050204.jpg](https://img.alicdn.com/imgextra/i3/116050204/TB2fbH_cQZmBKNjSZPiXXXFNVXa_!!116050204.jpg)

#### 3. 采集到的探针数据格式

A8:15:4D:5F:BD:36|00:08:22:29:11:4F|02|04|1|-94
其中：
* 第一列：08:00:23:6F:58:CE代表手机MAC
* 第二列：12:F8:56:FF:6F:56 代表路由MAC
* 第三列：00 代表Frame的大类
* 第四列：08 代表Frame的小类
* 第五列：3 代表Channel
* 第六列：信号强度，据此可算出大概的距离，距离公式联系QQ 114209716购买。

通常情况下，只需要关注第一列即可，详细介绍请看”WiFi探针原理教程.pdf” (压缩包中)。
输出本机MAC,见本文档AT指令9中详细介绍。有效范围，在空旷区域达到 50-100米。

### 4. AT指令

首先下载[串口调试工具](https://github.com/SmartArduino/ESPboard/blob/master/DoitSerialCOM.exe);

对于探针也可以采用AT指令来采集数据，如指定频道采集数据：
默认是全频道(1---13)扫描，可以通过AT指令固定在一个或多个频道上
* AT+CHANNEL=1,3,5\r\n
![](https://img.alicdn.com/imgextra/i4/116050204/TB2NILykH9YBuNjy0FgXXcxcXXa_!!116050204.jpg)
* 控制读取的信号强度范围
AT+RSSI=信号强度\r\n
比如 AT+RSSI=-70\r\n
* 控制串口输出波特率,默认是 115200,可以通过AT指令进行更改
AT+BAUD=9600\r\n
* 设定信道采集周期（默认是250ms）,可以通过AT指令进行更改
AT+TIME=500\r\n,其中500代表每一个channel的采集时间，单位为毫秒
* 设定输出周期，可以通过
AT+PERIOD=4\r\n，设置输出周期，默认为4，单位为在每个channel时间。
* 查看固件版本
  AT+VERSION=?\r\n
* 采集控制
AT+SEND=0\r\n,开始采集AT+SEND=1\r\n
* 输出更多信息
开始AT+ALL=1\r\n 停止更多输出AT+ALL=0\r\n
包括路由名称或探测包的路由名称，和目前手机是否黑屏，此功能为高级功能，非专业分析不需要开启。
* 是否输出本机mac
开启AT+MAC=1\r\n 停止更多输出AT+MAC=0\r\n
* 是否过滤苹果虚假mac,默认过滤
开启过滤AT+IOS=1\r\n 停止过滤AT+IOS=0\r\n
* 是否统计从路由到手机的包
开启AT+AP=1\r\n 停止AT+AP=0\r\n

### 数据分析
Doit探针固件已经内置分析系统，通过串口传出的数据为已经处理过的数据，处理算法默认是1秒内去重，第一行是手机等STA 的MAC地址，第二行是路由器地址，

### WiFi定位
根据路由MAC定位：http://dingwei.doit.am/d.php?mac=BC:D1:77:55:17:FA

### MAC地址手机厂商查询
http://mac.doit.am

### 应用案例
![](https://img.alicdn.com/imgextra/i2/116050204/TB209lvk_tYBeNjy1XdXXXXyVXa_!!116050204.jpg)
![](https://img.alicdn.com/imgextra/i1/116050204/TB2vmlvk_tYBeNjy1XdXXXXyVXa_!!116050204.jpg)

### 带芯片串口WiFi
带芯片串口WiFi探针，是指探针本身带有cp2102串口芯片，不需要串口工具了。直接安装驱动下载即可。他们两使用方法一样。没有区别
* [串口探针文档汇总资料下载](https://pan.baidu.com/s/1CqhAk0ry2Wx_knaGQybFGQ)
* 上述文档资料以及包含探针原理，产品手册，使用说明，驱动，app，软件，工具等。
