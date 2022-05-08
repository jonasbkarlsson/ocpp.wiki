
Link to [manual, firmware and driver to Windows](https://www.ctek.com/uk/e-mobility-software).
# Configure the charging box
* Open to charging box.
[[images/ConnectToCCU.jpg]]
* If the configuration laptop runs Microsoft Windows, download the control board drivers from the CTEK website. For Linux, Android and Mac OSX, the USB driver is part of the operating system.
* Connect the USB cable between the computer and the mini USB port on the controller board.
* Open the web browser and log in to the local web interface at [http://192.168.7.2](http://192.168.7.2). The user name and password are both “ccu”.

Add picture of Configuration->Backend->Backend settings

Add picture of Configuration->Backend->Metering settings


# Configure the OCPP integration

# Changing the LED intensity
* Create a Number helper in HA. (Assumed below to be named `input_number.ctek_light_intensity`.)
* Automation to change the LED intensity
```
alias: CTEK Light Intensity
description: ''
trigger:
  - platform: state
    entity_id: input_number.ctek_light_intensity
condition: []
action:
  - service: ocpp.configure
    data:
      ocpp_key: LightIntensity
      value: '{{ states(''input_number.ctek_light_intensity'') | int }}'
mode: single
```

# Locking the charging cable
* Create a Toggle helper in HA. (Assumed below to be named `input_boolean.ctek_lock_cable`.)
* Automation to lock the cable of outlet 1
```
alias: CTEK Lock cable
description: ''
trigger:
  - platform: state
    `entity_id: input_boolean.ctek_lock_cable`
    `from: 'off'`
    `to: 'on'`
condition: []
action:
  - service: ocpp.configure
    data:
      ocpp_key: outlet/1/keep_cable_locked
      value: 1
mode: single
```
* Automation to unlock the cable of outlet 1
```
alias: CTEK Unlock cable
description: ''
trigger:
  - platform: state
    entity_id: input_boolean.ctek_lock_cable
    from: 'on'
    to: 'off'
condition: []
action:
  - service: ocpp.configure
    data:
      ocpp_key: outlet/1/keep_cable_locked
      value: 0
mode: single
```
* NOTE: The charging box needs to be restarted for the change to take effect.

# Updating the firmware
