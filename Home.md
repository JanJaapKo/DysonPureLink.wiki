# Welcome to the DysonPureLink wiki!

Attempt to build a Domoticz plugin for the Dyson Pure Link devices, starting with the air purifiers.

# Architecture
The Dyson devices host an MQTT broker to which we can connect. The Dyson app uses the same mechanism. This (should) allow for a publish/subscribe mechanism that lets a client sent a message to control the device or ask for its status.

# MQTT topics and message structure

The MQTT base topic is structured as follows:`<device_type>/<device_serial/command` <br>
So for example for a type 475 air purifier: `475/NN2-EU-XXXXXXXX/command`
