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

retrieving sensor data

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


sampling data format:

|name|type|remark|
|-|-|-|
|sensorid|string|
|sensor_name|string|
|deviceid|string|
|val|double|sensor value|
|cts|integer|created timestamp|

#### &nbsp; ReadDevice

reading latest device status

format: {"method": "ReadDevice", "params": [{"deviceids":[]}, "id": 1]

return: array of device

parameters:

|name|type|remark|
|-|-|-|
|deviceids|array of string|

device status:

|name|type|remark|
|-|-|-|
|id|string|
|nid|integer|network id|
|name|string|
|moduleid|string|
|device_no|string|device type|
|vals|array of number/string|depends upon device type|

only device with valid network id (a.k.a nid > 0) will be returned

```python
resp = requests.post(url, json={"method": "ReadDevice", "params": [{"deviceids": ["0121221","1212111"]}], "id": 1})

res = resp.json()

print(res['result'])
```
