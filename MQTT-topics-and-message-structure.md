# MQTT topics and message structure
The MQTT base topic is structured as follows:`<device_type>/<device_serial>/command `
So for example for a type 475 air purifier: `475/NN2-EU-XXXXXXXX/`

## Commands
### Subscribe
`<device_type>/<device_serial>/status/current`

### command message
`<device_type>/<device_serial>/command` 

### Available command messages
`{"msg":"REQUEST-CURRENT-STATE", "time": "2019-03-08T16:26:23Z"}`<br>
returns CURRENT-STATE and ENVIRONMENTAL-CURRENT-SENSOR-DATA

`{"msg": "STATE-SET", "mode-reason": "LAPP", "data": {"<attribute>": "<value>"}, "time": "2019-03-08T16:35:13Z"}')`
Where the following values are possible:


## Replies
## Meaning of status fields
As a reply to a REQUEST-CURRENT-STATE request, the machine will reply with the following 2 messages

## Machine state
This message describes the state of the machine. The following attributes are communicated:

## Sensor data
This message provides a read-out of the machine's sensors. The following attributes are communicated: