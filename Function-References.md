API References
===================

### Elastic Monitoring API

##### &nbsp; url: http://localhost:8000/rxg/api/em for http, "id" is always 1

#### &nbsp; ListDevice

> format: {"method": "ListDevice", "params":[{"list_no": switch, sensor or all}], "id": 1}

> return: array of device

>  1. list_no "switch" return all switches
>   2. list_no "sensor" return all sensors
>   3. list_no "all" return all devices except XY_GW

> example (python): 

> resp = requests.post(url, json={"method": "ListDevice", "params": [{"list_no": "all"}], "id": 1})

> res = resp.json()

> print res['result'], res['error']


#### &nbsp; FindDevice

> format: {"method": "FindDevice", "params":[{"deviceids": []}], "id": 1}

> return: array of devices

> example (python): 

> resp = requests.post(url, json={"method": "FindDevice", "params": [{"deviceids": ["0121221","1212111"]}], "id": 1})

> res = resp.json()

> print res['result'], res['error']


#### &nbsp; GetSwitchOnInfo

> format: {"method": "GetSwitchOnInfo", "params": [{"deviceids": []}], "id": 1}

> return: array of devices

> this function will return XY_SWITCH type devices with status ON. There is an extra field called 
> remaining_seconds which indicates the remaining ON seconds.
> if there is no device with status ON, this function will return an empty array

> example (python): 

> resp = requests.post(url, json={"method": "GetSwitchOnInfo", "params": [{"deviceids": ["0121221","1212111"]}], "id": 1})

> res = resp.json()

> print res['result'], res['error']

#### &nbsp; OpenSwitch

> format: {"method": "OpenSwitch", "params": [{"deviceids": [], "working_seconds": integer, "uid", "pwd"}, "id": 1]

> return: "ok"

> caller need to provide uid and password by which OpenSwitch is authorized. 
> user must be root or operator.

> example (python): 

> resp = requests.post(url, json={"method": "OpenSwitch", "params": [{"deviceids": ["0121221","1212111"], "working_seconds": 60, "uid": "operator", "pwd": "test"}], "id": 1})

> res = resp.json()

> print res['result'], res['error']


#### &nbsp; CloseSwitch

> format: {"method": "CloseSwitch", "params": [{"deviceids": [], "uid", "pwd"}, "id": 1]

> return: "ok"

> caller need to provide uid and password by which OpenSwitch is authorized. 
> user must be root or operator.

> example (python): 

> resp = requests.post(url, json={"method": "CloseSwitch", "params": [{"deviceids": ["0121221","1212111"], "uid": "operator", "pwd": "test"}], "id": 1})

> res = resp.json()

> print res['result'], res['error']

#### &nbsp; FindLatestSensorData

> format: {"method": "FindLatestSensorData", "params": [sessionid, {"ownerids": [owner id,...]}, "id": 1]

> return: {"ownerids": [owner id,...], "data_tbl": {ownerid:[sensor data,...]}}


#### &nbsp; EnableScan

> format: {"method": "EnableScan", "params": [{"deviceids": [], "scan_enabled": boolean}, "id": 1]

> return: "ok"

> this function is to enable/disable scanning devices. By default, all devices are scanned however
> if you want to temporarily disable some devices, this function will be used. 
> Caution: it will affect switch auto off detection and fetching sensor values.


#### &nbsp; SwitchSerialDeviceMode

> format: {"method": "SwitchSerialDeviceMode", "params": [sessionid, {"deviceid", "mode"}, "id": 1]

> return: {"deviceid", "mode"}

> mode can be AUTO or MANUAL
 