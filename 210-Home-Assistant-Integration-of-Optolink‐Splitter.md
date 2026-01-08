## Preface

Since version 1.9 there are two ways to create entities:

1. Define the desired entities in `homeassistant_entities.json` and run `homeassistant_create_entities.py`. This is described in this chapter. It requires `homeassistant_entities.json` built more or less 'in parallel' to the poll items list, taken from poll_list.py or settings_ini.py. 
There are some 'pairs' of poll_list.py/homeassistant_entities.json available in [350 Poll Configuration Samples](https://github.com/philippoo66/optolink-splitter/wiki/350-Poll-Configuration-Samples).

2. Entities and poll items list together defined in `ha_shared_config.py` and run `ha_publish.py`. This is described in [211 Alternative Home Assistant Integration](https://github.com/philippoo66/optolink-splitter/wiki/211-Alternative-Home-Assistant-Integration)


## Home Assistant Integration

As Optolink-Splitter makes use of MQTT it is relatively easy to integrate it with Home Assistant or any other Smart Home system for that matter. Determining which datapoints are most relevant, and accessible, for your use is the most difficult part.

Integrating with Home Assistant can be done by defining the sensors and controls in the configuration file under the mqtt: heading and the binary_sensor:, sensor:, switch: and climate: sub-headings. This is the most basic way, but not very user friendly, as YAML formatting is quit strict and access to the configuration folder .homeassistant is not always guaranteed.
A more user-friendly way is by MQTT Discovery: describing the entities in the json payload of a homeassistant/domain/id/config message. Main disadvantage of this way is that you get no feedback whatsoever. A faulty json payload will just be ignored. Also manually describing each entity in the payload section of an mqtt client is a sure way of making typos.

A better approach is to describe the entities in a file and use a program to generate the discovery messages from it. A small Python program for this purpose is provided as [`homeassistant_create_entities.py`](https://github.com/philippoo66/optolink-splitter/blob/main/homeassistant_create_entities.py).

This program can be executed in the source directory of Optolink-Splitter (it uses `mqtt_util.py` to send the discovery messages to the MQTT broker). It requires the file [`homeassistant_entities.json`](https://github.com/philippoo66/optolink-splitter/blob/main/homeassistant_entities.json), which contains the description of the entities. The included file is an example for a Vitocal 300-G heat pump. More examples can be found at [350 Poll Configuration Samples](https://github.com/philippoo66/optolink-splitter/wiki/350-Poll-Configuration-Samples).

Executing the program with this file will create a device and associated entities in Home Assistant. Subsequently executing the program will update the device, there is no need to delete the device in order to change an entity. With these entities, a representation of the heat pump can be defined (see example below).

![image](https://github.com/user-attachments/assets/3a1dc3e1-ede7-4e0b-9ec8-133c15ebd795)

For most entities the description is straightforward. The climate entities however are more complex. Also, the way the Vitotronic thermostats are defined cannot be mapped one-on-one to the Home Assistant Climate entity. Most notable is the fact that changing the temperature setting in the climate entity will affect the setting of the then current profile. Temporarily changing the temperature in the Vitotronic way is by selecting either the Party or the Spar (Comfort or Eco in HA terms) preset. Also, the presets and the modes are in the Vitotronic interface accessed in the same byte. As Optolink-Splitter cannot change an individual bit, it is not possible to independently set the mode of operation and select a preset.
