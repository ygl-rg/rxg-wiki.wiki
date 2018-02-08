use browser (google chrome recommended) to access http://localhost:8000/rxg/adm/login

the default user: root

the default password: root

Adm UI has three options:

1. User

2. Zigbee Device

3. Sys Config

User Adm is about to manage users, you can create/remove/update users here.


Zigbee Device Adm is a bit complicated. There are three parts:

1. device registration

2. edit device

3. remove device

Let's start from device registration. 

clicking button "register device", a new UI will be shown. This new UI can be accessed via
(http://localhost:8000/rxg/adm/synczbdevice). There are two buttons:

1. probe new terminal
2. sync terminal

clicking "probe new terminal", Gateway will open network for 60 seconds. Any successful joined network device will be shown on the list. You can click "probe new terminal" several times until all new devices are shown.

Selecting these new devices, clicking "sync terminal" and these devices will be synchronized to Gateway.

Caution: leaving this UI without synchronization will lead to those new joined devices become unreachable. So make sure they have synchronized. Repeated synchronization is safe.

回到 http://localhost:8000/rxg/adm/zbdevice

点击搜索可以显示数据库的设备

勾选设备，点击编辑可以进行对设备名字和类型的修改。

新加入的设备类型预设均为XY_SWITCH, 如果该设备是传感器类型，请在编辑中更改，不然系统无法正确读取数据
设备类型请参看[这里](https://github.com/ygl-rg/rxg-wiki/wiki/Zigbee%E8%AE%BE%E5%A4%87%E7%B1%BB%E5%9E%8B)

http://localhost:8000/rxg/entry 为进入应用界面

设备的打开时间最长为99999秒