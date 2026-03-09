## Preface

This enhanced version of the integration described here will be available soon!

After the release of the first version, several opportunities for improvement became apparent, along with some features that turned out to be unnecessary. Following a very productive exchange with **EarlSneedSinclair** and a few development iterations, the integration has been significantly refined. In essence, `ha_shared_config` still functions as before, but the integration now consists of three components:

1. **homeassistant_poll_list.py** – a combined definition of Home Assistant entities and all Optolink-Splitter `poll_items`
2. **homeassistant_adapter.py** – handles integration with the Optolink-Splitter
3. **homeassistant_publish.py** – generates the Home Assistant discovery messages

The integration is automatically activated when a file named `homeassistant_poll_list.py` is present at Optolink-Splitter startup. You can simply copy the provided template `homeassistant_poll_list.py.example` and adjust it as needed. The example configuration is based on a geothermal heat pump.

## Intention 

As Optolink-Splitter makes use of MQTT it is relatively easy to integrate it with Home Assistant or any other Smart Home system for that matter. Determining which datapoints are most relevant, and accessible, for your use is the most difficult part.

Integrating with Home Assistant can be done by defining the sensors and controls in the configuration file under the mqtt: heading and the binary_sensor:, sensor:, switch: and climate: sub-headings. This is the most basic way, but not very user friendly, as YAML formatting is quit strict and access to the configuration folder .homeassistant is not always guaranteed.

A more user-friendly way is by MQTT Discovery: describing the entities in the json payload of a homeassistant/domain/id/config message. Main disadvantage of this way is that you get no feedback whatsoever. A faulty json payload will just be ignored. Also manually describing each entity in the payload section of an mqtt client is a sure way of making typos.

# Structure of the homeassistant_poll_list.py "_poll_list_"
## poll arrays
The "poll" arrays contained within the poll_list consists of the well known poll_items. For this configuration, the poll_cycle must always be specified:

`(<poll_cycle>, <name>, <address>, <length> [, <scale/type> [, <signed>]])`

The name `<name>` of the poll_items is used to generate the HA entity **unique_id** {name}. The HA **name** is created from the `<name>` by replacing underscores with spaces and converting the result to title case using the Python function _title()_ (see **beautifiers**).

## device
The HA MQTT device is identified by name, model, and manufacturer

```
"device": {
    "identifiers": ["Vitotronic_WO1C"],
    "name": "Vitocal",
    "model": "Vitocal 200-G, BWC 201.B08",
    "manufacturer": "Viessmann",
    "serial_number": "7970995401085123",    # from label  / Device-ID, 0x00F8
    "hw_version": "204b014700000510"        # polled once / HWHerstellNrKessel, 0xF010
},
```
<img width="969" height="64" alt="grafik" src="https://github.com/user-attachments/assets/b6b41aa6-1c0c-4485-bdc0-b63748fdb84b" />
<img width="257" height="219" alt="grafik" src="https://github.com/user-attachments/assets/6e80dd08-fa6d-4ac8-beef-4754bcdea59d" />

## discovery_prefix and node_id
The discovery_prefix and node_id are parts of the HA discovery topic "{**discovery_prefix**}/(sensor|number|...)/{**node_id**}/[unique_id]/config"

discovery_prefix is optional and defaults to "homeassistant" 

```
"discovery_prefix": "homeassistant"
"node_id": "vitocal"
```

## poll_interval, poll_groups and mqtt_delay
All three settings are optional.
`poll_interval` overrides Optolink-Splitter's global poll interval setting. `poll_groups` can be used to define named groups of poll cycles, which can also be changed on the fly. More details on both can be found in the [010 Command Syntax](https://github.com/philippoo66/optolink-splitter/wiki/010-Command-Syntax#poll_cycle) wiki page. `mqtt_delay` is only used by `homeassistant_publish.py` to throttle discovery message generation; its default is 0.2 seconds.

```python
"poll_interval": 4,   # base polling interval [seconds], 0 for continuous, -1 to disable (default: 30)
"poll_groups" : {
         "ONCEONLY" :  0,  # polled only once on start-up and on reception of forcepoll command
    "ALWAYS"  :  1,   # on each polling, same as omitted
    "OFTEN"   :  5,
    "SOMETIMES": 60,
    "RARELY"  : 1000,
    "DEBUG"   : -1,   # < 0 for never
},
"mqtt_delay" : 0.2,   # short delay to allow Home Assistant to process each discovery message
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

<img width="1260" height="865" alt="grafik" src="https://github.com/user-attachments/assets/ee92ff58-d6de-4fe9-ba72-ed79b696ffe6" />

The optional `"units"` element allows to define different detail attributes. All parent attributes are inherited by the units. If attributes are identical, the parent attribute is overwritten. Whether to use units or define attributes exclusively at the domain level is purely a matter of preference.

## datapoint references

In order to be able to group multiple poll_items for read/write entities as well, placeholders for **DpAddr** and **Length** can be used in all HA attributes. The placeholders will be replaced by `<DpAddr>` and `<Length>` of the poll_item:

<img width="634" height="124" alt="grafik" src="https://github.com/user-attachments/assets/d4dd904d-58c9-4eeb-8013-f21436c22396" />

For more complex components like `climate` or `water_heater`, referencing a single data point is insufficient. In this case, the name of the poll item must be used:

<img width="1202" height="448" alt="grafik" src="https://github.com/user-attachments/assets/8afcb2f0-0ff5-4331-b6da-0fb8c884a65d" />

The same features are used to define HA button controls:

<img width="411" height="107" alt="grafik" src="https://github.com/user-attachments/assets/96323167-0528-40ee-856f-eabb4542456a" />


## nopoll domains
Any MQTT topics (currently only energy) that are not generated via the poll_items can be defined through a nopoll array. They will then only be transmitted to HA. Currently, the nopoll entry must also have the attributes `(<poll_cycle>, <name>, <address>,)`

<img width="1124" height="186" alt="nopoll" src="https://github.com/user-attachments/assets/57442943-20c3-4e21-8c3a-1a318d139634" />


# Home Assistant Discovery

## publish
To publish all entities to HA, the script _homeassistant_publish.py_ must be run.

<img width="769" height="421" alt="grafik" src="https://github.com/user-attachments/assets/68ff760b-3830-4666-98da-01dabeb3a288" />

If you want to eliminate failed attempts in HA, you can (based on my experience so far) completely delete the MQTT device in Home Assistant at any time and call _homeassistant_publish.py_ again. The generated unique_id remains the same.

If new entities are added (or not), _homeassistant_publish.py_ can be called again at any time.

<img width="793" height="744" alt="grafik" src="https://github.com/user-attachments/assets/7c95d454-1032-4e3f-baa8-51364157ae39" />

## console output
The script _homeassistant_publish.py_ accepts the command-line argument _--console_ (short _-c_), which causes all data to be output to the console instead of actually sending it to the Home Assistant via MQTT.

<img width="873" height="949" alt="grafik" src="https://github.com/user-attachments/assets/4d4f7545-c117-4200-9eb1-df6f5ef006d7" />

For users less familiar with Unix, here's a hint for useful usage:

Output the current version of the _homeassistant_poll_list.py_ to a file:

`python homeassistant_publish.py --console > publish_V1.txt`

After making changes to _homeassistant_poll_list.py_, you can check the result before publishing by comparing it to the output of a previous version.

`python homeassistant_publish.py --console | diff  publish_V1.txt - `
