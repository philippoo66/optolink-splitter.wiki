# Action Commands

Special commands to be sent to `/cmnd` topic with MQTT or with TCP in order to achive certain actions with the Optolink-Splitter, not / rather than with the connected device:

- `forcepoll` triggers polling, resets the cycle counter to 0
- `resetrecent` resets the _mqtt_no_redundant_ filter
- `resettcp`, `exit` forces the TCP loop to exit (close everything) and restart
- `getstats`, `stats` returns the stats as response
- `flushcsv` flushes the csv if _write_viessdata_csv_
- `reloadpoll` reloads the poll list. nice to apply changes on the fly. (if _write_viessdata_csv_ remember to probably rename your current csv before). resets the cycle counter to 0
- `reloadini`, `reini` reloads the ini settings. some changes may not take effect on the fly (like e.g. serial ports)
- `setpollcycle`, `setcycle` to alter value of a poll_group. <br> 
  use: `setpollcycle;<groupkey>;<value>`
- `setpollinterval`, `setinterval` to alter the base `poll_interval`<br>
  use: `setpollinterval;<value>`
