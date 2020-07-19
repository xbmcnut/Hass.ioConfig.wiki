**Example:**
````
# alarm_light_flash_blue:
  alias: 'Blue Light using Flash'
  sequence:      
    - service: mqtt.publish
      data:
        topic: "cmnd/office_rgb/backlog"
        payload: "color 0,0,255,0; power 3" # color R,G,B,White Level; #
        retain: false
    - delay: 00:00:07
    - service: light.turn_off
      entity_id: light.rgb_w_light
```

## Fix for HEX error
## https://github.com/arendst/Tasmota/issues/3916#issuecomment-627876089

## Commands for Tasmota https://tasmota.github.io/docs/Commands/ ##

## Power<x>
## Control the corresponding power state (1..8) (also restarts PulseTime)<x>
# 0 / off / false = turn OFF
# 1 / on / true = turn ON
# 2 / toggle = if power state is ON switch to OFF and vice versa
# 3 / blink = toggle power for BlinkCount times each BlinkTime duration (at the end of blink, power state is returned to pre-blink state)
# 4 / blinkoff = stop blink sequence and return power state to pre-blink state

## BlinkTime
## 2..3600 set duration, in 0.1 second increments, to blink aka toggle Power (does not control the status LED)

## BlinkCount
## Number of relay toggles (blinks) (does not control the status LED)
## 0 = blink many times before restoring power state
## 1..32000 = set number of blinks (default = 10)
## color 1 (red)
## color 2 (green)
## color 3 (blue)