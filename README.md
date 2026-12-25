[![new1513 · Sensing, automation and games · Wi-Fi CSI data captured with an ESP32](./signal.png)](https://github.com/new1513/Wi-Fi_CSI_PresenceAndMotion_Detection/blob/main/MOVE.csv)

### [Wi-Fi sensing with ESP32](https://github.com/new1513/Wi-Fi_CSI_PresenceAndMotion_Detection)

Can Wi-Fi tell the difference between an empty room and someone sitting still? My Python classifier uses one second of Wi-Fi channel state information (CSI) at a time to distinguish `EMPTY`, `STILL` and `MOVE` in real time. The banner uses data from a [motion recording](https://github.com/new1513/Wi-Fi_CSI_PresenceAndMotion_Detection/blob/main/MOVE.csv) captured with an ESP32.

[Signal processing](https://github.com/new1513/Wi-Fi_CSI_PresenceAndMotion_Detection/blob/main/csi_features.py) · [Model training](https://github.com/new1513/Wi-Fi_CSI_PresenceAndMotion_Detection/blob/main/train_csi_model1_1.py) · [Live dashboard](https://github.com/new1513/Wi-Fi_CSI_PresenceAndMotion_Detection/blob/main/realtime_gui_V1_3.py)

### [ComHomeLab](https://github.com/new1513/ComHomeLab)

A Raspberry Pi keeps my Discord bot online while my Windows PC sleeps. From Discord, I can wake the PC over LAN, check system metrics and monitor a 3D print.

[Raspberry Pi controller](https://github.com/new1513/ComHomeLab/blob/main/pi/pihomelab_bot.py) · [PowerShell sleep scheduler](https://github.com/new1513/ComHomeLab/blob/main/scheduled_sleep.ps1)

### [WTK-Games](https://github.com/new1513/WTK-Games)

In my fork of [Itsmnatom’s multiplayer card game](https://github.com/Itsmnatom/WTK-Games), I worked on the JavaScript interface for drafting heroes, playing cards and selecting opponents. The client draws a line to show whether a target is valid.

[Hero draft](https://github.com/new1513/WTK-Games/blob/main/room_app.js#L701) · [Card selection](https://github.com/new1513/WTK-Games/blob/main/room_app.js#L1185) · [Target selection](https://github.com/new1513/WTK-Games/blob/main/room_app.js#L1247)
