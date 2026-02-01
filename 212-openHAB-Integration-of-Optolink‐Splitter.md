This is a quick & dirty write-up on how to integrate Optolink-Splitter with [openHAB](https://www.openhab.org/)

1. Setup Optolink-Splitter as described to send MQTT messages 
2. Install the **MQTT Binding** in OpenHAB
3. Create an **MQTT Broker Thing** (e.g. pointing to the IP of your Optolink-Splitter, or 127.0.0.1 if you're running the broker on the same machine), the broker should be online immediately
4. Create a new **Viessmann Thing**, use the "generic MQTT topic" thing which ships with the MQTT binding
5. Ensure the Viessmann Thing points to your broker set up above, save it, and it should start in online mode immediately also
6. Inside the Viessmann Thing, go to the channel tab an create new **channels for each MQTT topic** you have already running on your splitter
7. Ensure the MQTT State Topic in the channel config has the full path to your MQTT topic exactly as configured in the splitter e.g. `vito/kesseltemperatur_ist`
8. Add a **link to Item for each channel**, don't forget to choose the correct units and add state descriptions as needed

Enjoy!

Additional enhancements:
- you can use Mosquitto and the MQTT broker on your openHAB smart home server directly (this is a well documented standard procedure), further reducing the load on the splitter
- in a similar fashion, it should be possible to send MQTT commands from openHAB through the Optolink-Splitter to your heating system