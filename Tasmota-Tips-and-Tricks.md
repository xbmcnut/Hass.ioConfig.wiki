## Programming Tasmota Devices using MQTT commands

# Set grouptopic for old Sonoff devices
`cmnd/sonoffs/GroupTopic` with the payload `tasmotas`

Use grouptopic to set Dark Mode supported in version 7.x >?
`cmnd/tasmotas/WebColor` with payload `0`

[Use grouptopic to send a backlog file]
cmnd/tasmotas/backlog [with the backlog payload]

FullTopic
FullTopic %prefix%/garage/%topic%/ [For me, garage, downstairs and upstairs make sense as they match the AP locations]

[Defining a 'FullTopic' will allow you to send say new WiFi credentials to a group of Tasmotas that are connected to a specific AP.]

https://tasmota.github.io/docs/#/Commands?id=setoption75 Setoption75 to 1 allows you to keep the default grouptopic even though you've modified the fulltopic!

[Send new WiFi credentials to multiple devices in a defined group using MQTT and grouptopic]
cmnd/garage/backlog [with the backlog payload e.g.] SSID1 IoT; password1 h0meaut0; SSID2 Interim; password2 h0meaut0

New OTA URL is http://thehackbox.org/tasmota

[Sensor update period is defined using]

TelePeriod 60 [in seconds] [This can also be set in the GUI under logging]