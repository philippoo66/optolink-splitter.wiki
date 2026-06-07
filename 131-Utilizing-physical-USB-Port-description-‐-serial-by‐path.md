If you experience problems when using `ttyUSB0` or like this for `port_optolink`in settings_ini, e.g. because the assignment changes, you may use the physical USB Port description instead. These descriptions can be found under `/dev/serial/by-path`:

<img width="543" height="61" alt="grafik" src="https://github.com/user-attachments/assets/63d850cc-1cc7-4329-a8fa-7b6dcfd524df" />

If you have more than one USB device connected, to identify the according entry, disconnect and re-connect you device and run `ls /dev/serial/by-path` in both situations. Identify the dis- and reappearing entry, copy it and paste it into the settings ini like

`port_optolink = '/dev/serial/by-path/platform-fd500000.pcie-pci-0000:01:00.0-usb-0:1.4:1.0-port0'`

Remember to attach your Optolink USB always to the same physical port afterwards ;-)
 