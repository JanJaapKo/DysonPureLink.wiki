# Welcome to the DysonPureLink wiki!

Attempt to build a Domoticz plugin for the Dyson Pure Link devices, starting with the air purifiers.

# Architecture
The Dyson devices host an MQTT broker to which we can connect. The Dyson app uses the same mechanism. This (should) allow for a publish/subscribe mechanism that lets a client sent a message to control the device or ask for its status.

