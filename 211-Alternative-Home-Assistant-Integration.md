As a foreword, there is nothing to add to the introduction of EarlSneedSinclairs [Home Assistant Integration](https://github.com/philippoo66/optolink-splitter/wiki/210-Home-Assistant-Integration-of-Optolink%E2%80%90Splitter). However, a different approach is used here, with a shared configuration for both the OptoLink-Splitter itself and HA discovery.

This integration is activated as soon as a file ha_shared_config.py is present when the Optolink-Splitter starts. For this, the template ha_shared_config.py.example can simply be copied and adjusted as desired. The example comes from a geothermal heat pump.

# Structure of the ha_shared_config.py "_shared_config_"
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

## node_id
The node_id is part of the HA discovery topic "homeassistant/(sensor|number|...)/{**node_id**}/[unique_id]/config"

`"node_id": "vitocal"`

## beautifier
The beautifier element is optional. it consists of two equally long arrays to replace substrings of the poll_item `<name>` to generate the HA entity **name**.

``` 
"beautifier" : {
        "search"  : ["primaer","sekundaer","rueck","energy"],
        "replace" : ["primär", "sekundär", "rück", "energie"],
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

## commmands
To send any commands from HA to the Optolink-Splitter, commands can optionally also be defined.

<img width="360" height="105" alt="command" src="https://github.com/user-attachments/assets/2a476a20-f808-4f9f-b850-b88a80188af5" />

# Home Assistant Discovery
To make all entities known in HA, the script _ha_publish.py_ must be run.

<img width="989" height="367" alt="ha_publish" src="https://github.com/user-attachments/assets/3abef502-b685-4f3b-9fe0-edfedea4f083" /><br>

If you want to eliminate failed attempts in HA, you can (based on my experience so far) completely delete the MQTT device in Home Assistant at any time and call _ha_publish.py_ again. The generated unique_id remains the same.

If new entities are added (or not), _ha_publish.py_ can be called again at any time.

<img width="967" height="770" alt="ha-discovery" src="https://github.com/user-attachments/assets/d694d490-651b-41ef-913a-d7f5672301e3" />
