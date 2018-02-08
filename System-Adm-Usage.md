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

clicking button "register device", a new UI will be shown. This new UI can also be accessed via
(http://localhost:8000/rxg/adm/synczbdevice). There are two buttons:

1. probe new terminal
2. sync terminal

clicking "probe new terminal", Gateway will open network for 60 seconds. Any successful joined network device will be shown on the list. You can click "probe new terminal" several times until all new devices are shown.

Selecting these new devices, clicking "sync terminal" and these devices will be synchronized to Gateway.

Caution: leaving this UI without synchronization will lead to those new joined devices become unreachable. So make sure they have synchronized. Repeated synchronization is safe.

back to http://localhost:8000/rxg/adm/zbdevice

clicking "search" button and you will see all devices.

Now let's edit device by selecting a device and clicking "edit device".

By default, Device Type of new devices is XY_SWITCH, you should change it to a proper type which can be founded on the label.

Caution: Using the correct device type is crucial. For Device Type pleace [check](https://github.com/ygl-rg/rxg-wiki/wiki/Zigbee-Device-Type)

