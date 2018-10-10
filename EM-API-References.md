Function References
===================

### Elastic Monitoring API

##### &nbsp; url: http://localhost:8000/rxg/api/em for http, "id" is always 1

#### &nbsp; ListDevice

format: {"method": "ListDevice", "params":[{"list_no": switch, sensor or all}], "id": 1}

return: array of device

|list_no|type|remark|
|-|-|-|
|switch|string|list all switches|
|sensor|string|list all sensors|
|all|string|list all devices|
 
```python
resp = requests.post(url, json={"method": "ListDevice", "params": [{"list_no": "all"}], "id": 1})

res = resp.json()

print(res['result'])
```

#### &nbsp; OpenSwitch

format: {"method": "OpenSwitch", "params": [{"arg":{"deviceid": "xxxx"}, "pwd"}, "id": 1]

return: device info

|name|type|remark|
|-|-|-|
|pwd|string|password|
|arg|json object|{"deviceid":device id} device id is a string|

example: 

```python
resp = requests.post(url, json={"method": "OpenSwitch", "params": [{"arg":{"deviceid": "01235"}, "pwd": "test"}], "id": 1})

res = resp.json()

print(res['result'])
```

#### &nbsp; CloseSwitch

> format: {"method": "CloseSwitch", "params": [{"deviceids": [], "uid", "pwd"}, "id": 1]

> return: "ok"

> caller need to provide uid and password by which OpenSwitch is authorized. 
> user must be root or operator.

> example (python): 

> resp = requests.post(url, json={"method": "CloseSwitch", "params": [{"deviceids": ["0121221","1212111"], "uid": "operator", "pwd": "test"}], "id": 1})

> res = resp.json()

> print res['result'], res['error']


#### &nbsp; EnableScan

> format: {"method": "EnableScan", "params": [{"deviceids": [], "scan_enabled": boolean, "uid", "pwd"}, "id": 1]

> return: "ok"

> this function is to enable/disable scanning devices. By default, all devices are scanned however
> if you want to temporarily disable some devices, this function will be used. 
> Caution: it will affect switch auto off detection and fetching sensor values.


#### &nbsp; FindSensorMinsAvgLog

> format: {"method": "FindSensorMinsAvgLog", "params": [{"deviceids":[], "hours": integer, "mins_interval": integer}, "id": 1]

> return: {"sensorids":[], "log_tbl": {sensorid->[mins data,...]},
           "sensors_tbl": {sensorid->sensor tbl}, "ts_series": [series of timestamp]}

> this function returns last specified hours sensor average record with sepecified minutes interval.
> sensor id herein refers to device id.

> example (python): 

> resp = requests.post(url, json={"method": "FindSensorMinsAvgLog", "params": [{"deviceids": ["0121221","1212111"], "hours": 24, "mins_interval": 5}], "id": 1})

> res = resp.json()

> print res['result'], res['error']

> in this example, We are asking for system returning last 24 hours data with 5 minutes interval.