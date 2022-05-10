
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
* See general instructions [here](https://github.com/lbbrhzn/ocpp/wiki/installation).
* In the OCPP Configuration dialog window, change the `Charger point identity` to the XXX above and set the `Maximum charging current` to the relevant value.
* In the OCPP Measurands dialog window, select the measurands according to the picture below.
[[images/ocpp_configuration.jpg]]
[[images/ocpp_measurands_ctek.jpg]]

# Changing the LED intensity
* Create a Number helper in Home Assistant. Assumed below to be named `input_number.ctek_light_intensity`.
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
* For variants of the charging box that has outlets, it is possible to lock the cable to the charging box.
* NOTE: The charging box needs to be restarted for the change to take effect.
* Create a Toggle helper in Home Assistant. Assumed below to be named `input_boolean.ctek_lock_cable`.
* Automation to lock the cable of outlet 1. For outlet 2, replace `outlet/1/keep_cable_locked` with `outlet/2/keep_cable_locked`.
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
* Automation to unlock the cable of outlet 1. For outlet 2, replace `outlet/1/keep_cable_locked` with `outlet/2/keep_cable_locked`.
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

# Updating the firmware
* Download the [firmware](https://www.ctek.com/se/e-mobility-mjukvara).
* Extract the bin-file, and place it in a location where the charging box can reach it with an URL.
* In Home Assistant, in Developer Tools -> Services, in YAML mode, call the following service:
```
service: ocpp.update_firmware
data:
  firmware_url: URL_TO_THE_BIN_FILE
```
* One way to accomplish this is to run the command `python3 -m http.server 8000` in the folder where the bin-file is stored. Assuming that port 8000 is open.
* NOTE: If CTEK would provide an URL directly to their bin-files, this would have been much easier...
* [Firmware R3.11.20](files/upgrade-ccu-ccu_R3.11.20.bin)