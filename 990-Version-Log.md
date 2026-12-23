## Version 1.11.7.1
- detect_vs1() slice corrected, thanks to Xander2980 

23.12.2026

## Version 1.11.7.0
based on input by Xander2980 - thank you!

https://github.com/philippoo66/optolink-splitter/issues/261 , https://github.com/philippoo66/optolink-splitter/issues/260 , https://github.com/philippoo66/optolink-splitter/issues/259 , https://github.com/philippoo66/optolink-splitter/issues/258

- reason_code regarded in mqtt.on_connect() and on_disconnect()
- LWT always sent with qos=1
- set topics level generation via loop, min/max_levels as variables
- make all read data getting sent again on_connect
  - therefor made force_poll_flag as event and moved to utils
- addr/len check in VS2 responses, failure cause ret code 0xFC
- reset comm_errors to half threshold to allow some glitch after re-start in case of

17.12.2026

## Version 1.11.6.1
- inbuff crop corrected

24.11.2026

## Version 1.11.6.0
- fixes by CM000n Simon Hoerrle, thank you!!
  
https://github.com/philippoo66/optolink-splitter/pull/250

https://github.com/philippoo66/optolink-splitter/pull/249

https://github.com/philippoo66/optolink-splitter/pull/248

https://github.com/philippoo66/optolink-splitter/pull/247
 
21.10.2026

## Version 1.11.5.0
- improvements of homeassistant integration support

27.02.2026 

## Version 1.11.3.3
minors...
- stats can get requested (as response) by sending `getstats` as command 
- port infos in log

21.02.2026

## Version 1.11.3.2
- TCP verbose logging implemented. set `tcp_verbose = True` in settings_ini to enable

21.02.2026

## Version 1.11.3.0  
- enhanced Home Assistant Entities support 
- no ('relevant') change in core code

## Version 1.11.2.1

- new format specifiers implemented: `schedvdens` for 2-byte schedules (start, stop) and `schedvcal` for 3-byte schedules (start, stop, mode). Works for 1 to n bytes.

<img width="350" height="38" alt="grafik" src="https://github.com/user-attachments/assets/02d4319d-b679-499d-ac84-92638bdb505e" />


04.02.2026  

## Version 1.11.1.0

- using `serial.serial_for_url` instead of `serial.Serial`. Allows Optolink data transmitted via TCP raw (optional).<br>
Use `port_optolink = 'socket://<IP>:<Port>'` in case (e.g. `port_optolink = 'socket://192.168.199.18:6638'`

02.02.2026


## Version 1.11.0.0

- `poll_groups` implemented for grouping poll items poll cycle. see `poll_list.py.example` or [Wiki](https://github.com/philippoo66/optolink-splitter/wiki/010-Command-Syntax#poll_cycle) for how to use.
- use action command `setpollcycle;<groupkey>;<value>` to alter group poll cycle
- use action command `setpollinterval;<value>` to alter `poll_interval`
- use poll_cycle -1 to disable polling of item/s

**Changes in settings_ini**:<br>
entries added:
```
    log_level = 20                     # DEBUG=10, INFO=20, WARNING=30, ERROR=40, CRITICAL=50,
    readback_delay_set = 1             # seconds delay between wirte via /set and reading back 
```

28.01.2026

## Version 1.10.5.0
- 'global re-start loop' implemented. restarts the Splitter if anything goes wrong / reaches thresholds.

further docu later. alpha test version - UNDER DEVELOPMENT! 

**Changes in settings_ini**:<br>
entries added:
```
    max_restarts = 5                   # re-start limit. counter gets reset after sucessful {retry_counters_reset} minutes successful operation
    restart_delay = 10                 # seconds delay before re-starting 
    max_vicon_tries = 3                # limit for vicon tries. if exceeded, continuing without vitoconnect. should be less than max_restarts
    max_comm_errors = 10               # optolink comm error threshold to init restart
    retry_counters_reset = 30          # minutes of sucessful operation to reset the retry counters 
```

27.01.2026

## Version 1.10.1.0

- optional logging of Optolink data trafic implemented. Set `log_optolink = True` in settings_ini -> `optolink.log` gets written.<br>
  `c_LoggingSerial.py` (wrapper for serial.Serial) and `c_LoggerUtil.py` implemented for it.
- `c_LoggerUtil.py` also utilized for app log.
- `python3 optolog_nice.py` created to convert optolink.log into a better readable format (`optolink_nice.log`).
- increased size of `optolinkvs2_switch.log` from 20kB to 10MB 

**Changes in settings_ini**:<br>
entries added:
```
log_optolink = False               # Enable logging of Optolink rx+tx communication (default: False)
```


22.01.2026

## Version 1.10.0.0

thank you @manuboek!

Attention: Features still under development

This pull request introduces a major new feature: user-friendly MQTT `/set` topics for writing values to datapoints, along with improved deployment and installation scripts, and code quality tooling. The new `/set` topic feature allows users to write values in the same format as they are published, making integration with systems like Home Assistant much simpler. The deployment process is streamlined with new scripts, and code quality is improved with Flake8 configuration.

***User-Friendly MQTT /set Topics:***

* Added support for writing to datapoints using `{mqtt_topic}/{datapoint_name}/set` topics, accepting values in the same format as published (e.g., `ON`, `OFF`, `21.5`), with automatic conversion and scaling. This includes robust handling for boolean, numeric, and raw integer types, and integrates with the polling and command queue system. (`mqtt_util.py`, `README.md`, `MQTT_SET_TOPICS.md`) [[1]](diffhunk://#diff-7b438bd7ca0a716505ede4216d38279b313878cc67029a28139fb1cce15a4675R39-R241) [[2]](diffhunk://#diff-adc6b624d9d80fd0792d86c4c1276c5ee1b8fb052ddda7186b63a9189cf152d1R1-R220) [[3]](diffhunk://#diff-b335630551682c19a781afebcf4d07bf978fb1f8ac04c6bf87428ed5106870f5R11-R12) [[4]](diffhunk://#diff-b335630551682c19a781afebcf4d07bf978fb1f8ac04c6bf87428ed5106870f5R39) [[5]](diffhunk://#diff-b335630551682c19a781afebcf4d07bf978fb1f8ac04c6bf87428ed5106870f5R165-R192)

* Comprehensive documentation for the new `/set` topic feature, including usage examples, Home Assistant integration, technical details, troubleshooting, and migration guide. (`MQTT_SET_TOPICS.md`, `README.md`) [[1]](diffhunk://#diff-adc6b624d9d80fd0792d86c4c1276c5ee1b8fb052ddda7186b63a9189cf152d1R1-R220) [[2]](diffhunk://#diff-b335630551682c19a781afebcf4d07bf978fb1f8ac04c6bf87428ed5106870f5R11-R12) [[3]](diffhunk://#diff-b335630551682c19a781afebcf4d07bf978fb1f8ac04c6bf87428ed5106870f5R39) [[4]](diffhunk://#diff-b335630551682c19a781afebcf4d07bf978fb1f8ac04c6bf87428ed5106870f5R165-R192)

**Attention: Threading/Timing Issue**
- The `/set` command is received in the MQTT client thread. It is converted to a `write;...` command which is added to the MQTT command queue, and a 1-second delayed force_refresh of the according poll item gets schedduled. 
- There may already be one or more other commands in the queue which will get performed prior.
- There are 3 'tasks' in the main loop (poll item, MQTT request, TCP request) running in another thread, one of them is to perform one command of the mqtt command queue. Each task may be followed by a Vitoconnect request. So there are possibly up to 6 Optolink communication cycles in one main loop run (probably even more due to some utiliy or plug-in).
- Each Optolink comm cycle takes about 30-50ms plus ol_breath, so the 1 second delay to refresh _may_ be not sufficient...


***Deployment and Installation Improvements:***

* Added a new `deploy.sh` script to automate deployment to a remote host, including file synchronization, remote environment setup, and installation. (`deploy.sh`)
* Added a new `install.sh` script for robust installation on the target system, including user/group management, virtual environment setup, dependency installation, and systemd service configuration. (`install.sh`)

***Code Quality:***

* Added a `.flake8` configuration file to enforce code style and per-file ignores, improving code consistency. (`.flake8`)

20.01.2026

## Version 1.9.1.2
- MQTT client-id made as `"olswitch_" + settings.mqtt_topic` to allow multiple switches (instannces) running (previously "olswitch" only).

13.01.2026

## Version 1.9.1.1
- once-only items (poll_cycle=0) kept in poll_list, get read initially and on `forcepoll` (and after 479001600 cycles ;-)
- `forcepoll` and `reloadpoll` always possible

05.01.2026

## Version 1.9.0.2
thanks to @matthias-oe, @EarlSneedSinclair!
- **HA entity stuff redone, combined poll list definition included**
- Splitter stats published on MQTT
- `poll_interval` taken from poll list module if found there
- action commands `reloadpoll`, `reloadini` implemented to change configs on the fly
- settigs_ini.py, poll_list.py, ha_shared_config.py now as _.example_ to avoid overwriting active configurations when updating

05.01.2026

## Version 1.8.4.2
- changed to class `c_settings_adapter.py`. 
- allows settings applied from any given module and/or later overwrite from somewhere to be prepared for yaml, json etc parsers
- getattr() only performed when set_settings() called.

03.01.2026

## Version 1.8.4.0
- intermediate module `settings_adapter.py` implemented for more flexibility. It allows missing entries in settings ini (default value used in case), also allows easy switching to another kind of settings file by changing the `SETTINGS_OBJ` 

01.01.2026

## Version 1.8.3.0
thanks to @EarlSneedSinclair ! 
### Add MQTT TLS support (optional)
### Summary

This PR adds an optional TLS/SSL mode for the MQTT client.

### What changed

- **MQTT TLS support** additional settings:
  - `mqtt_tls_enable` enables MQTT over TLS
  - `mqtt_tls_skip_verify` disables TLS certificate *and* hostname verification (intended for self-signed / lab setups)
  - `mqtt_tls_ca_certs` sets an optional CA bundle path (when `None`, the OS CA store is used)
  - `mqtt_tls_certfile` / `mqtt_tls_keyfile` set optional client certificate/key paths for mTLS (when `None`, no client cert is used)
- **Settings aligned with the existing config style**:
  - `mqtt = "host:port"` remains the broker address format (e.g. `:1883` for plain MQTT, `:8883` for MQTT over TLS)
  - `mqtt_user = "<user>:<pwd>"` enables username/password authentication

### Tested

Validated connectivity against a Mosquitto broker using:
- plain MQTT (1883)
- MQTT over TLS (8883), including self-signed certificates with skip-verify enabled

### Request for testing

If anyone can test this on their setup, that would be great:

- **Plain MQTT (1883)** with `mqtt_tls_enable = False`
- **MQTT over TLS (8883)** with `mqtt_tls_enable = True`
  - Public CA-signed certs (`mqtt_tls_ca_certs = None`, `mqtt_tls_skip_verify = False`)
  - Self-signed certs (`mqtt_tls_skip_verify = True`)
- Optional: **mTLS** using `mqtt_tls_certfile` + `mqtt_tls_keyfile`

**Changes in settings_ini**:<br>
see "What changed - additional settings"

18.12.2025

## Version 1.8.2.0
- function request command implemented: allows requests other than virtual_read and virtual_write. see https://github.com/philippoo66/optolink-splitter/wiki/010-Command-Syntax#function-request
- ä, ö, ü eliminated
- minors

## Version 1.8.1.2
- 'action commands' implemented also with TCP
- exception "non-hexadecimal number..." with fullraw commands captured
- minors

04.11.2025

## Version 1.8.1.0
- 'action commands' implemented, mechnism currently with mqtt only (existing TCP commands unaffected) <br>
   _will get applied to tcp also sooner or later, but the response mecanism is issue up to now._
  - `forcepoll` triggers polling if not active
  - `resetrecent` resets the _mqtt_no_redundant_ filter
  - `resettcp` forces the TCP loop to exit (close everything) and restart
  - `flushcsv` flushes the csv if _write_viessdata_csv_

04.11.2025


## Version 1.8.0.1
- return code (01 or FF) of receive_fullraw() propagated
- sync time reset after sucessful raw reception
- olbreath in case of protocol err decreased from 5x to 2x 
- Tcp messages are terminated by \n
- default of olbreath decreased to 50ms

**Changes in settings_ini**:<br>
only default value _changed_:
```
olbreath = 0.05                 # Pause (seconds) after a request-response cycle (default: 0.05)
``` 

03.12.2025

## Version 1.8.0.0
**VS1/KW Protocol implemented (selectable). No more need of vs1test branch, one serviced branch for all.**  
- Vitoconnect with KW might probably not work - **TESTER WANTED with KW device and Vitoconnnect**

**Changes in settings_ini**:<br>
entries added:
```
vs1protocol = False                # if True, VS1/KW protocol used
```

02.11.2025

## Version 1.7.1.2 
- another TCP enhancement (timeout & loop instead of blocking forever)
- issue with Viessdata csv if once_only poll items fixed
- vitolog.txt renamed to viconnlog.txt

29.11.2025

## Version 1.7.1.0 
- switch to disable optolinkvs2_switch.log file
- some log messages removed, some log messages added
- logger_util some rework by ChatGPT
- cosmetics

**Changes in settings_ini**:<br>
entries added:
```
no_logger_file = False          # if true the optolinksvs2_switch.log will not get written  
```
 
20.11.2025

## Version 1.7.0.0 
- New TCP solution. Properly cleans up and releases all connections. 

20.11.2025

## Version 1.6.1.1 
- BB Filter one byte notation 'b:2' bug fixed  

## Version 1.6.1.0 
- new format specifiers added: 
  - `'boolinv'` returns True if val == 0 else False
  - `'offon'` returns ON if val == 0 else OFF

18.11.2025

## Version 1.6.0.5

- several times reworked regarding request_pointer and timing...
- return code on timeout with viconn_to_mqtt corrected

16.11.2025

## Version 1.6.0.2 

- minor issue with request_pointer fixed

## Version 1.6.0.1 

- request task control fixed: alternating Vitoconnect / (poll or mqtt or tcp) ensured <br>
(previously 2 Viconn, 1 poll)

11.11.2025

## Version 1.5.0.5 

- Vitoconnect traffic published on MQTT (may get disabled in ini)
- filter not to publish redundant data on MQTT (use command `reset_previous` to re-initialize)
- wo1c engery via RPC (as with vicare) implemented
- logger implemented -> optolinkvs2_switch.log
- timing changed to ensure possiblle reconnect after TCP _exit_ 
- some more minors?
- some Pylance stuff

**Changes in settings_ini**:<br>
entries added:
```
viconn_to_mqtt = True           # Vitoconnect traffic published on MQTT
mqtt_no_redundant = False       # if True no previously published unchanged messages

# special for wo1c: read daily/weekly energy statistics +++++++++++
wo1c_energy = 0                 # 0:disabled, €N: every n-th cycle
```

20.10.2025

## Version 1.4.5.1 
- message when poll only once items removed from poll_list
- message telling with which poll item an error occured causing the script to exit
- moinors (mainly formal)

17.09.2025

## Version 1.4.5.0 
- "poll only once" implemented: items in poll_list with poll_cycle set 0 get read only once and are removed from the poll_list after initial poll cycle.
- minors

12.09.2025

## Version 1.4.4.0 
- implemented additional formats utf16 and vcaldatetime (first day of week = 00)
- some debug prints removed
- minors

12.09.2025

## Version 1.4.3.0 
- affects one-wire utilization only
- sometimes you might realize runaways of 1w values. this release eliminates these by supressing values of high deviation against previous value up to 3 times.
- see c_w1value for details. if you need to change the checker parameters, edit line 30 of request_util.py <br>
``w1val = c_w1value.W1Value(addr, max_change=10.0, max_ignore=3)``   

17.06.2025

## Version 1.4.2.2 
- made negative (integer) values possible with write command

18.04.2025

## Version 1.4.2.1 
- print out MQTT messages other than cmnd

18.04.2025

## Version 1.4.2.0 
- MQTT logging option implemented 

**Changes in settings_ini**:<br>
value added:
```
mqtt_logging = False             # dis/enables logging of paho.mqtt (default: False)
```
18.04.2025

<br> 

## Version 1.4.1.0 
- new format specifiers added: 
  - `'bool'` returns True if val != 0 else False
  - `'onoff'` returns ON if val != 0 else OFF
  - `'bin'` returns data binary according to data/byte length
  - `'f:<frmt>'` allows to specify any format accepted in a f" clause

- format specifiers now can get used in combination with ByteBit Filter

30.03.2025  

<br> 

## Version 1.4.0.0 
- ATTENTION: ByteBit Filter made congruent. Now returns raw/hex by default if no scale is given. So set scale to 1 to achieve the same result (decimal output) as in earlier versions without scale.<br>
now `("MyDatapoint", 0x1234, 3, 'b:2:2', 1),` resturns same result as `("MyDatapoint", 0x1234, 3, 'b:2:2'),` before.<br>
now `("MyDatapoint", 0x1234, 3, 'b:2:2'),` resturns same result as `("MyDatapoint", 0x1234, 3, 'b:2:2::raw'),` before.<br>
Same with `read; 0x1234; 3; b:2:2`. The `raw` 'endian' is kept for downward compatibility but might get removed in future versions.
If you use like `("MySensorVal", 0x1234, 3, 'b:0:1', 0.1),` nothing needs to be done.

**Changes in settings_ini**:<br>
only default values _changed_:
```
port_vitoconnect = '/dev/ttyAMA0'  # was ttyS0 before
resp_addr_format = 'x'  # was 'd' before
``` 
 
16.03.2025  

<br> 

## Version 1.3.1.3
- If an issue occurs with Viconnect communication, the main loop gets stopped and everything starts again (protocoll init -> run Viconn reception thread -> main loop) 
- serlog2log.py added to convert serlog to vitolog-like format
- retain of MQTT Topics selectable

initial Version is 1.3.0.0, there were some fixes/reworks in between

**Changes in settings_ini**:<br>
value added:
```
mqtt_retain = False              # Publish retained messages. Last message per topic is stored on broker and sent to new/reconnecting subscribers. 
```

Feb 28, 2025  

<br>  

es gibt noch ein paar Änderungen, die bis hier nicht dokumentiert sind. Da wären z.B.
* Bug Fix bei Bit Mask Funktion im ByteBit-Filter
* LWT feature
* diverse 'kosmetische' Änderungen
* ...

für Details die Commits checken, vlt helfen die Kommentare ;-)

<br>

## Version 1.2.0.0
- poll_list now possible as poll_list.py file:
  - if poll_list.py exists in working dir, poll list items are taken from there, else from settings_ini
  - c_polllist introduced for that
- option PollCycle implemented for polling an item only every x-th time
  - if first list item of poll item is int, it is taken as PollCycle
- olbreath time made configurable (olbreath in settings_ini)
- c_logging introduced for vitolog

**Changes in settings_ini**:<br>
value added:
```
olbreath = 0.1                  # Pause (seconds) after a request-response cycle (default: 0.1)
```

23.01.2025

<br>  

## Version 1.1.0.1
- buffered csv writing implemented
  - cmd 'FlushCsv' (TCP) for immediate writing
  - buffer_to_write added to settings_ini
- receive_fullraw() enhanced (read_all, sleep 1ms->5ms)

**Changes in settings_ini**:<br>
value added:
```
buffer_to_write = 60            # Buffer size before writing to CSV (default: 60)
```

11.05.2024

<br>  

## Version 1.1.0.1

vitolog bug fix (module referece corrected)

06.05.2024

<br>  

## Version 1.1.0.0
Support of reading 1-wire bus sensors implemented.

E.g. cheap an nearly zero-effort measuring/logging of additional temperatures possible.

Currently DS18B20 (Temperature) and DS2423 (4-Channel Counter) supported. Easy to expand.

Address not used by Optolink to be selected and entry in settings_ini.w1sensors dict to be added.

No scaling, byte len or signed used (everything done in read_w1sensor function)

04.05.2024

