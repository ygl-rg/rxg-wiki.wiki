Data Type References
===============

### &nbsp; Group
> {
> "id": string,
> "name": string
> }

### &nbsp; SerialDevice
> {

> "deviceid": string,

> "ownerid": a.k.a tracker id,

> "name": string,

> "mode": string, "manual" or "auto"

> "loc": GeoJson Object

> "groupid": string

> "nid": integer, internal use only

> "uts": latest updated timestamp

> }

### &nbsp; LoginInfo
> {
> "uid": user id/account,
> "sessionid"
> "expiry": timestamp 
> }

### &nbsp; GroupInfo

> {

> "groupids": [groupid,...],

> "groups": [group object,...],

> }

### &nbsp; RelaySwitch

> {

> "switchid": string, unique

> "ownerid": serial device id,

> "nid": integer, internal use only

> "status": string, "ON" "OFF" "WAIT_FOR_OFF"

> }

### &nbsp; SensorData

> {

> "sensorid": string,

> "val": floating,

> "sensor_no": sensor type,

> "name": string,

> "val_unit": value unit name

> "ownerid": serial device id

> }
