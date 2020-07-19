# Add devices:

1. Go to Developer Tools > Services
2. Under the service drop-down, choose `xiaomi_aqara.add_device`
3. In the Service Data (YAML, optional) field, enter `gw_mac:` and then the MAC address of the gateway you want to add the device to.
```
gw_mac: 34MACOFGATEWAY0B
```
![xiaomi_aqara.add_device](https://user-images.githubusercontent.com/1492137/87875228-ef8eca00-ca23-11ea-847a-2a9803c2ec11.png)

You have 30 seconds to perform the pairing process on the device you want to add.

# Play a ringtone (doorbell):
1. Go to Developer Tools > Services
2. Under the service drop-down, choose `xiaomi_aqara.play_ringtone`
3. In the Service Data (YAML, optional) field, enter `gw_mac:`, the MAC address of the gateway you want to play the tune on and then the ringtone ID and the volume level on their own lines thus.
```
gw_mac: 34MACOFGATEWAY0B
ringtone_id: 10
ringtone_vol: 5
```
More info [here](https://www.home-assistant.io/integrations/xiaomi_aqara/#service-xiaomi_aqaraplay_ringtone) [LINK]