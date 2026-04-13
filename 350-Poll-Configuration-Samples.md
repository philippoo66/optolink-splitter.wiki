**Attention: Draft Status**

# Here we collect poll configurations in use. Please feel free to add your (tested!) configuration as well!

`homeassistant_poll_list.py` files serve as both poll lists and configurations for the `homeassistant_publish.py` script to create entities in Home Assistant.

~_**Always name/rename files to/from (add/remove extension) .txt since .py and .json are not supported.**_~ today it's working...

# Vitocal Heatpumps
## Vitocal Monobloc Air-source heatpumps (Vitocal xxx-A)
Vitotronic 200 WO1C (CU401B_A)

### Vitocal 200-A AWO-E-AC 201.A16 @lellem
device-ID: 0x00F8;204d01410000050a -> WO1C-Rev.C

- 1 Heating circuit (HK2) & domastic hot water
- Hybrid buffer cylinder 300L dhw & 100L heating + heating water mixer 
- outside temperature controlled
- 160m² living space with underfloor & wall heating, partially insulated (no exterior insulation), 60cm sandstone masonry
- single room temperature controlled with controme
 
[poll_list.py.txt](https://github.com/user-attachments/files/18707838/poll_list.py.txt)

Description for home assistent integration coming soon, _still testing_

## Vitocal Split Air-source heatpumps (Vitocal xxx-S)
Vitotronic 200 WO1C (CU401B_S)

### Vitocal 222-S AWBT-E-AC 221.C16 mit Vitovent 200-W H22S A300 @ChrisOertel
device-ID: 204d01430000050c

1 heating circuit, domestic hot water storage attached

Connect via MQTT with ioBroker

[poll_list.py.txt](https://github.com/user-attachments/files/18719600/poll_list.py.txt)

The polling list contains a test area with data points that provide values, but for which I am still looking for the correct value to read, or for which I have not yet found a correspondence on the device.

### Vitocal 222-S AWBT-E-AC 221.C06 mit Vitotrol 200-A, Active Cooling Room temperature-controlled

* 1 combined heating/cooling circuit
* integrated hot water storage
* Room temperature-controlled

Connect via MQTT with Home Assitant

[poll_list.py.txt](https://github.com/user-attachments/files/20951687/poll_list.py.txt)
Based on @ChrisOertel with some additions for cooling and more sensor input

### Vitocal Vitocal 200-S AWB-E-AC 201.D16 @EarlSneedSinclair
device-ID: 204d01440000050d

1 heating circuit for underfloor heating, heating buffer cylinder, seperate domestic hot water storage tank

[homeassistant_poll_list.py](https://github.com/user-attachments/files/25498401/homeassistant_poll_list.py)

## Vitocal Ground-source heatpumps (Vitocal xxx-G)
Vitotronic 200 WO1C (CU401B_G) 
### Vitocal 300-G BWC 301.C16 of @FransOv
device-ID: 0x00F8;204B01460000050F

3x 120 meter vertical ground collectors

2 Heating circuits: HK1 House: Radiators only, HK2 Office: Underfloor heating

Natural Cooling: NC-Box

Domestic hot water supplied by separate air-source heatpump

With the items in the polling list a Lovelace Picture elements card can be populated. Note that the NC-Box is attached in a non-standard way - between heatpump and buffer - and will not function without an extra relay for the circulation pumps of the heating circuits.

<a href="https://github.com/user-attachments/assets/0b87f133-3285-4cb5-871c-87c66598d42d"><img src="https://github.com/user-attachments/assets/0b87f133-3285-4cb5-871c-87c66598d42d" width="300"></a>


[poll_list.py.txt](https://github.com/user-attachments/files/18425009/poll_list.py.txt)

[homeassistant_entities.json.txt](https://github.com/user-attachments/files/25481776/homeassistant_entities.json.txt)

### Vitocal 333-G with Vitovent 300-F, Natural Cooling of @SpezialAgent

Vitotronic 200 WO1C

1 Heating circuit, Underfloor heating 

[poll_list.py](https://github.com/user-attachments/files/26644933/poll_list.py)


### Vitocal 200-G BWC 201.B08 of @matthias-oe
device-ID: 0x00F8;204b014700000510

HK1: Radiators and Underfloor heating + Domestic hot water 

The poll-list contains all datapoints i found. A subset is in use with German names.

[poll_list.py.txt](https://github.com/user-attachments/files/24291736/poll_list.py.txt)

# Vitocaldens Hybrid Heaters 

### Vitocaldens 222-F A.26 of @floh2307
device-ID f8: 204d 0411 0000 0442, f0: 01; CU401B_S

1 heating circuit for underfloor heating without mixer, eebus attached vitocharge VX3,  Air Well Außeneinheit

[poll_list.py](https://github.com/user-attachments/files/24544640/poll_list.py)



# Vitodens & Vitocrossal Gas Heaters
## Vitodens 200
## Vitodens 300
### Vitodens 300-W B3HB 19kW of @philippoo66
device-ID f8: 20CB 1FC9 0000 0114, f0: 01; VScotHO1_200_01

1 heating circuit, domestic hot water storage attached, two additional 1-Wire-Sensors (return flow temp, DHW storage top temp)

[poll_list.py.txt](https://github.com/user-attachments/files/18377993/poll_list.py.txt)

......................................................
### Vitodens 300-W B3HB 26kW with 2 heating circuits of @pirx7
warm water heating is not used

[poll_list.py.txt](https://github.com/user-attachments/files/24415205/poll_list.py.txt)

 

## Vitocrossal


