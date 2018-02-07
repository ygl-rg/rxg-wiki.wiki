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
> if there is no device with stauts ON, this function will return an empty array

#### &nbsp; FindRelaySwitch

> format: {"method": "FindRelaySwitch", "params": [sessionid, {"serial_deviceids": [device id,...], "status_only": boolean}, "id": 1]

> if status_only is true, only switch status will be returned.
> return: {"relay_switch_tbls": [RelaySwitch obj,...], "serial_device_tbls": [SerialDevice obj,...]}

> RelaySwitch contains extra fields such as remaining_seconds & scheduleid

> remaining_seconds is available when switch status is ON.

> SerialDevice contains mode & uts. 


#### &nbsp; FindLatestSensorData

> format: {"method": "FindLatestSensorData", "params": [sessionid, {"ownerids": [owner id,...]}, "id": 1]

> return: {"ownerids": [owner id,...], "data_tbl": {ownerid:[sensor data,...]}}


#### &nbsp; FindSensorMinsAvgLog

> format: {"method": "FindSensorMinsAvgLog", "params": [sessionid, {"sensorids": [sensor id,...], "start_ts": utc timestamp, "stop_ts": utc timestamp}, "id": 1]

> return: {"sensorids": [sensor id,...], "log_tbl": {sensorid:[sensor mins data,...]}}

> this method is to fetch sensor average value per minute.


#### &nbsp; SwitchSerialDeviceMode

> format: {"method": "SwitchSerialDeviceMode", "params": [sessionid, {"deviceid", "mode"}, "id": 1]

> return: {"deviceid", "mode"}

> mode can be AUTO or MANUAL
 