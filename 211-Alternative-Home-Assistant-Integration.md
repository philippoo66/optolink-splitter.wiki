## Preface

this enhanced version of the integration discribed here will soon be available! 

After the first version was available, there were some indications of what could possibly be improved and what was rather unnecessary. After a very fruitful exchange with EarlSneedSinclair and a few iterations, the integration was improved. Essentially, ha_shared_config works as before, but the integration now consists of three parts:

1. **homeassistant_poll_list.py** (combined definition of homeassistant entities together with all Optolink-Splitter poll_items
2. **homeassistant_adapter.py** (for integration into the optolink splitter)
3. **homeassistant_publish.py** (for generating the Home Assistant discovery messages)

This integration is activated as soon as a file homeassistant_poll_list.py is present when the Optolink-Splitter starts. For this, the template homeassistant_poll_list.py.example can simply be copied and adjusted as desired. The example comes from a geothermal heat pump.

## Intention 

As Optolink-Splitter makes use of MQTT it is relatively easy to integrate it with Home Assistant or any other Smart Home system for that matter. Determining which datapoints are most relevant, and accessible, for your use is the most difficult part.

Integrating with Home Assistant can be done by defining the sensors and controls in the configuration file under the mqtt: heading and the binary_sensor:, sensor:, switch: and climate: sub-headings. This is the most basic way, but not very user friendly, as YAML formatting is quit strict and access to the configuration folder .homeassistant is not always guaranteed.

A more user-friendly way is by MQTT Discovery: describing the entities in the json payload of a homeassistant/domain/id/config message. Main disadvantage of this way is that you get no feedback whatsoever. A faulty json payload will just be ignored. Also manually describing each entity in the payload section of an mqtt client is a sure way of making typos.
A

# Structure of the homeassistant_poll_list.py "_poll_list_"
## poll arrays
The "poll" arrays contained within the shared_config consist of the well known poll_items. For the shared configuration, the poll_cycle must always be specified:

`(<poll_cycle>, <name>, <address>, <length> [, <scale/type> [, <signed>]])`

The name `<name>` and `<address>` of the poll_items are used to generate the HA entity **unique_id** {name}_{address}, while the HA **name** is created directly from the `<name>` by replacing underscores with spaces and converting the result to title case using the Python function _title()_.

## device
The HA MQTT device is identified by name, model, and manufacturer

```
"device": {
        "identifiers": ["Vitotronic_WO1C"],
        "name": "Vitocal",
        "model": "Vitocal 200-G",
        "manufacturer": "Viessmann"
    }
```
<img width="959" height="65" alt="mqtt" src="https://github.com/user-attachments/assets/f16fffe1-047d-4029-95f2-6592cb2686d2" />
<img width="159" height="115" alt="mqtt-info" src="https://github.com/user-attachments/assets/f99f5c9a-fa0c-44d9-bef3-efd5ab3ed57e" />

## discovery_prefix and node_id
The discovery_prefix and node_id are parts of the HA discovery topic "{**discovery_prefix**}/(sensor|number|...)/{**node_id**}/[unique_id]/config"

discovery_prefix is optional and defaults to "homeassistant" 

```
"discovery_prefix": "homeassistant"
"node_id": "vitocal"
```
## poll_intervall and mqtt_delay
The poll_interval and mqtt_delay are optional. The poll_interval will override Optolink-Splitters poll_intervall setting, while mqtt_delay is only used in homeassistant_publish.py to slow down the discovery message generation. It default to 0.s seconds

```
"poll_interval" :4, # Optolink Splitter poll interval
"mqtt_delay" : 0.2, # Short delay to allow Home Assistant to process each discovery message
```

## beautifier
The beautifier element is optional. it consists of two equally long arrays to replace substrings of the poll_item `<name>` to generate the HA entity **name**. The 'fixed' list can be used to fix the case of abreviations.

``` 
"beautifier" : {
        "search"  : ["primaer","sekundaer","rueck","energy"],
        "replace" : ["primär", "sekundär", "rück", "energie"],
        "fixed"   : ["COP", "JAZ"]
    }
```
## domains
The domains contain a list of HA entity types such as **sensor**, **number**, **binary_sensor**, etc. For the same entity types from an HA perspective, an entry can be created with any number of poll_items.

<img width="947" height="124" alt="sensor" src="https://github.com/user-attachments/assets/b5d3eab5-f1b2-4af0-b697-148853269889" />

This allows many temperature sensors to be grouped together as one domain:

<img width="1100" height="422" alt="sensor2" src="https://github.com/user-attachments/assets/2d40d41c-e263-4596-b1b8-fa44e5df55e4" />

All attributes marked in blue are passed on to HA unchanged. See [sensor](https://developers.home-assistant.io/docs/core/entity/sensor), for example.

In order to be able to group multiple poll_items for read/write entities as well, placeholders for **address** and **bytelength** can be used in all HA attributes. The placeholders will be replaced by `<address>` and `<length>` of the poll_item:

<img width="1143" height="271" alt="number" src="https://github.com/user-attachments/assets/6b9dcf3f-6247-48f0-a572-af506e36aab3" />

## nopoll domains
Any MQTT topics (currently only energy) that are not generated via the poll_items can be defined through a nopoll array. They will then only be transmitted to HA. Currently, the nopoll entry must also have the attributes `(<poll_cycle>, <name>, <address>,)`

<img width="1124" height="186" alt="nopoll" src="https://github.com/user-attachments/assets/57442943-20c3-4e21-8c3a-1a318d139634" />


# Home Assistant Discovery
To make all entities known in HA, the script _homeassistant_publish.py_ must be run.

<img width="989" height="367" alt="ha_publish" src="https://github.com/user-attachments/assets/3abef502-b685-4f3b-9fe0-edfedea4f083" /><br>

If you want to eliminate failed attempts in HA, you can (based on my experience so far) completely delete the MQTT device in Home Assistant at any time and call _ha_publish.py_ again. The generated unique_id remains the same.

If new entities are added (or not), _ha_publish.py_ can be called again at any time.

<img width="967" height="770" alt="ha-discovery" src="https://github.com/user-attachments/assets/d694d490-651b-41ef-913a-d7f5672301e3" />
