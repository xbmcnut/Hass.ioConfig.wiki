**Example:** Checks to see if the season is either spring or summer
```
  - alias: 'Turn off towel rails after 4hrs twice a day in spring or summer'
    trigger:
      - platform: time
        at: '10:00:00'
      - platform: time
        at: '22:00:00'
    condition:
      condition: template
      value_template: >-
        {% set season = states('sensor.season') %}
        {{ season == 'spring' or season == 'summer' }}
    action:
      - service: switch.turn_off
        entity_id:
          - switch.ensuite_towel_rail
          - switch.bathroom_towel_rail
```