API References
===================

### Tenant API

##### &nbsp; url: http://server-url/y/a7/api/agri for http, "id" is always 1

#### &nbsp; Login

> format: {"method": "Login", "params":[{"uid": user id, "pwd": password}], "id": 1}

> return: {"uid": user id, "sessionid": session id, "expiry": expiry timestamp}

> if either user id  or password is invalid, following error msgs might be returned

> {"error": {"declaredType": "NoUser"}} or {"error": {"declaredType": "PwdErr"}}

#### &nbsp; GetGroupInfo

> format: {"method": "GetGroupInfo", "params":[sessionid], "id": 1}

> return: GroupInfo object

#### &nbsp; GetSerialDevicesByGroup

> format: {"method": "GetSerialDevicesByGroup", "params": [sessionid, {"groupids": [group id,...]}], "id": 1}

> return: [SerialDevice obj, ...]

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
 