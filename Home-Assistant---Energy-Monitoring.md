Ensure you're pushing rtl_433 to your MQTT server.

`-F mqtt://192.168.1.100:1883,user=mqttuser,pass=mqttuserpassword,retain=0,devices=rtl_433[/model][/subtype][/channel][/id]"`

With rtl_433 publishing to your MQTT server, ensure you cover the following attributes:

```
sensor:
  - platform: mqtt
    name: "Power Consumption"
    state_topic: "rtl_433/Blueline_PowerCost_Monitor/12080/gap"
    unit_of_measurement: 'kWh'
    value_template: "{{ '%.2f'%(3600 / (value | float)) | float }}"
    device_class: energy
    state_class: measurement
    last_reset_topic: 'rtl_433/Blueline_PowerCost_Monitor/12080'
    last_reset_value_template: "1970-01-01T00:00:00+00:00"
```

As of HA 2021.8, Energy monitoring is possible but certain attributes must be defined in your `configuration.yaml` file. HA only scans hourly, so it will take up to 1 hour after a restart for the sensor to appear to the Energy module for use.