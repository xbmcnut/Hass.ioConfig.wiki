# Programming Tasmota Devices using MQTT commands

## Set grouptopic for old Sonoff devices
`cmnd/sonoffs/GroupTopic` with the payload `tasmotas`

## Use grouptopic to set Dark Mode supported in version 7.x >?
`cmnd/tasmotas/WebColor` with payload `0`

## Use grouptopic to send a backlog file
`cmnd/tasmotas/backlog` with the backlog command/s as the payload

## Send new WiFi credentials to multiple devices in a defined group using MQTT and grouptopic
`cmnd/garage/backlog` with the backlog payload e.g. SSID1 yourSSID; password1 yourpassword1; SSID2 your2ndSSID; password2 your2ndpassword

## Adjust the Sensor update period
`TelePeriod 60` [value in seconds]. This can also be set in the GUI under logging.

FYI, the new OTA URL is http://thehackbox.org/tasmota