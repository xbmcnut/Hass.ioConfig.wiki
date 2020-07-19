More info here https://www.home-assistant.io/docs/automation/action/ 

**Example:**
```
    action:
      - service: rest_command.move_to_preset_02_07s
      - service: rest_command.trigger_pool_deck_15s ## Records camera for 15s ##
      - delay: '00:00:03'
      - service: camera.snapshot
        data:
            entity_id: camera.proxy_deck_720_2fps
            filename: '/config/www/images/pool_gate.jpg'
      - service: notify.kodi
        data:
          title: "Home Assistant"
          message: "The Pool Gate opened at {{states('sensor.time')}}"
          data:
            displaytime: 5000
            icon: "info"
      - condition: state
        entity_id: device_tracker.nokia_7_1
        state: 'not_home'
      - service: script.syno_notify_engine
        data_template:
          message: "The Pool Gate just opened"
          image: pool_gate.jpg
```