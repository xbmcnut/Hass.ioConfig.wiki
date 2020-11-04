When used directly in an Action sequence:
```
- service_template: "{% if is_state('media_player.sony_bravia_tv' , 'on')
         %} rest_command.androidtv_doorbell
         {% endif %}"
```