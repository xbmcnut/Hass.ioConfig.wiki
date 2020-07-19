**Example:**
```
## Shelly Window/Door Sensor
  - platform: mqtt
    name: "Garage Door Sensor Battery"
    state_topic: "shellies/shellydw-123456/sensor/battery"
    value_template: '{{ value|round(0) }}'
    qos: 0
    device_class: battery
    unit_of_measurement: '%'

  - platform: mqtt
    state_topic: "shellies/shellydw-123456/sensor/lux"
    name: "Garage Door Sensor Lux"
    value_template: '{{ value|round(0) }}'
    qos: 0
    device_class: illuminance
    unit_of_measurement: 'lux'
```