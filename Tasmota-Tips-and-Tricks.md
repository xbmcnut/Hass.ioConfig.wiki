# Programming Tasmota Devices using MQTT commands

## Set grouptopic for old Sonoff devices
`cmnd/sonoffs/GroupTopic` with the payload `tasmotas`

## Use grouptopic to set Dark Mode supported in version 7.x >?
`cmnd/tasmotas/WebColor` with payload `0`

## Use grouptopic to send a backlog file
`cmnd/tasmotas/backlog` with the backlog command/s as the payload

## Send new WiFi credentials to multiple devices in a defined group using MQTT and grouptopic
`cmnd/garage/backlog` with the backlog payload e.g. SSID1 yourSSID; password1 yourpassword1; SSID2 your2ndSSID; password2 your2ndpassword

## Send a new update URL to all devices
`cmnd/tasmotas/backlog` with the backlog command as the payload which will either be something like `OtaUrl http://thehackbox.org/tasmota/release/tasmota.bin` or `OtaUrl 1` [to use the firmware default]

## [Update](https://tasmota.github.io/docs/Upgrading/) all devices in one go
`cmnd/tasmotas/backlog` with the backlog command as the payload e.g. `Upgrade 1` [to use the defaults]

# Adjust the Sensor update period
`TelePeriod 60` [value in seconds]. This can also be set in the GUI under logging.

# Settings Time, Daylight Savings and NTP info
**Examples given are for Auckland/Pacific**

**VIA SERIAL:**
```
Backlog Timezone 99; TimeDST 1,0,9,1,2,780; TimeSTD 1,1,4,1,3,720; latitude -36.somerandomnumber; longitude 174.somerandomnumber; NtpServer 0.oceania.pool.ntp.org;
NtpServer2 1.oceania.pool.ntp.org; NtpServer3 2.oceania.pool.ntp.org
```
**VIA MQTT:**
`cmnd/tasmotas/backlog` [for all devices using the default grouptopic] or
`cmnd/device_name/backlog`

Then use the following as the payload:
```
Timezone 99; TimeDST 1,0,9,1,2,780; TimeSTD 1,1,4,1,3,720; latitude -36.somerandomnumber; longitude 174.somerandomnumber; NtpServer 0.oceania.pool.ntp.org;
NtpServer2 1.oceania.pool.ntp.org; NtpServer3 2.oceania.pool.ntp.org
```

Test with `status 7` in the console

# Print out the rules that have been programmed:
**VIA SERIAL:**
`Backlog Rule1; Rule2; Rule3`

**VIA MQTT:**
`cmnd/tasmotas/backlog` [for all devices using the default grouptopic] or
`cmnd/device_name/backlog`

Then use the following as the payload:
`Rule1; Rule2; Rule3`

**Also easily seen in the [Tasmota Device Manager](https://github.com/jziolkowski/tdm)**

# Display the template, module and GPIO assignments:
**VIA SERIAL:**
`Backlog Template; Module; GPIO 255`

**VIA MQTT:**
`cmnd/tasmotas/backlog` [for all devices using the default grouptopic] or
`cmnd/device_name/backlog`

Then use the following as the payload:
`Template; Module; GPIO 255`