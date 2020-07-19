TBC...

```
      - service: script.syno_notify_engine
        data_template:
          message: "The Pool Gate just opened"
          image: pool_gate.jpg
```

```
# syno_notify_engine.yaml:
  alias: 'Syno Notifier'
  sequence:
    - service: notify.hass_synochat
      data_template:
        message: '{{message}}'
        data:
          file_url: 'http://ipofhass:8123/local/images/{{image}}'
```