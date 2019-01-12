# Welcome to the DysonPureLink wiki!

Attempt to build a Domoticz plugin for the Dyson Pure Link devices, starting with the air purifiers.

# Architecture
The Dyson devices host an MQTT broker to which we can connect. The Dyson app uses the same mechanism. This (should) allow for a publish/subscribe mechanism that lets a client sent a message to control the device or ask for its status.

# MQTT topics and message structure

The MQTT base topic is structured as follows:`<device_type>/<device_serial/command` <br>
So for example for a type 475 air purifier: `475/NN2-EU-XXXXXXXX/command`

# Meaning of status fields
As a reply to a `REQUEST-CURRENT-STATE` request, the machine will reply with the following 2 messages
## Machine state
This message describes the state of the machine. The following attributes are communicated:

## Sensor data
This message provides a read-out of the machine's sensors. The following attributes are communicated:
