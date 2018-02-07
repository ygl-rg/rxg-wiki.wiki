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

clicking button "register device", a new UI will be shown.
点击注册设备,新的UI上有两个按钮
1. 搜索新设备
2. 同步设备

点击搜索新设备, 协调器会打开60秒，如果有新的设备加入,那么会显示在下列的列表。可以多次点击搜索新设备，直到完成。

勾选搜索的设备，点击同步可以把该设备保存在数据库。

注意: 如果不做同步操作而离开该页面,那么设备将不会被保存, 相同的设备可以重复同步，系统会保留原有的信息。

回到 http://localhost:8000/rxg/adm/zbdevice

点击搜索可以显示数据库的设备

勾选设备，点击编辑可以进行对设备名字和类型的修改。

新加入的设备类型预设均为XY_SWITCH, 如果该设备是传感器类型，请在编辑中更改，不然系统无法正确读取数据
设备类型请参看[这里](https://github.com/ygl-rg/rxg-wiki/wiki/Zigbee%E8%AE%BE%E5%A4%87%E7%B1%BB%E5%9E%8B)

http://localhost:8000/rxg/entry 为进入应用界面

设备的打开时间最长为99999秒