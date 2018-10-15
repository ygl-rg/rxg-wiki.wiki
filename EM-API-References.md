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

format: {"method": "CloseSwitch", "params": [{"arg":{"deviceid": "01234"}, "pwd"}, "id": 1]

return: device info

|name|type|remark|
|-|-|-|
|pwd|string|password|
|arg|json object|{"deviceid":device id} device id is a string|


```python
resp = requests.post(url, json={"method": "CloseSwitch", "params": [{"arg": {"deviceid":"0123"}, "pwd": "test"}], "id": 1})

res = resp.json()

print(res['result'])
```


#### &nbsp; SampleSensor

format: {"method": "SampleSensor", "params": [{"deviceids": [], "sample_count": integer}, "id": 1]

return: sample info

parameters


|name|type|remark|
|-|-|-|
|deviceids|array of string|
|sample_count|integer|optional, default is 10|

result:

|name|type|remark|
|-|-|-|
|sensorids|array of string|
|log_tbl|json object|{sensorid: [sampling data,...]}|
|sensors_tbl|json object|{sensorid: sensor info}|


sampling data

|name|type|remark|
|-|-|-|
|sensorid|string|
|sensor_name|string|
|deviceid|string|
|val|double|sensor value|
|cts|integer|created timestamp|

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