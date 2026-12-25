[![Wi-Fi channel amplitudes from my ESP32 motion recording](./signal.png)](https://github.com/new1513/Wi-Fi_CSI_PresenceAndMotion_Detection/blob/main/MOVE.csv)

I design and 3D-print parts for robotic arms, train machine learning models on sensor data and build tools to automate my home lab.

**Seeking a summer 2027 internship** in robotics, applied AI or software engineering.  
[chanin1513@gmail.com](mailto:chanin1513@gmail.com)

## Selected projects

### DOBOT CR5 beverage robots

For a pour-over coffee demonstration, I designed the gripper and feed mechanisms and programmed every arm movement in Blockly. The sequence takes **about 90 seconds per cup**. I later adapted the arm to mix drinks at ICSEC 2026 and pull tea at Kaset Fair Kamphaeng Saen. Across the three builds, I designed, printed and tested **20+ parts**.

[Coffee demonstration](https://eng.kps.ku.ac.th/20th/pre-kasetfair69/) · [Bartender video](https://youtu.be/aUSgABof0yI) · [Pulled tea video](https://youtube.com/shorts/w6UZJLedzDs)

### [Wi-Fi sensing with ESP32](https://github.com/new1513/Wi-Fi_CSI_PresenceAndMotion_Detection)

Can Wi-Fi distinguish an empty room from someone sitting still? I trained an Extra Trees classifier to recognize **empty**, **still** and **moving** from one-second windows of Wi-Fi channel state information (CSI). The banner above uses data from this experiment.

The model averaged **75.4% accuracy** across five time-blocked folds on 1,738 windows. Removing two features that measure changes in signal amplitude reduced accuracy to **60.0%**. Each class came from one recording, so testing across new sessions is the next step.

[Signal processing](https://github.com/new1513/Wi-Fi_CSI_PresenceAndMotion_Detection/blob/main/csi_features.py) · [Training and evaluation](https://github.com/new1513/Wi-Fi_CSI_PresenceAndMotion_Detection/blob/main/train_csi_model1_1.py) · [Live dashboard](https://github.com/new1513/Wi-Fi_CSI_PresenceAndMotion_Detection/blob/main/realtime_gui_V1_3.py)

### [ComHomeLab](https://github.com/new1513/ComHomeLab)

I run a Discord bot on a Raspberry Pi 4B so I can wake my Windows PC over LAN and check system health while away. A Python MQTT client monitors my 3D printer and sends alerts when a job fails.

[Pi controller](https://github.com/new1513/ComHomeLab/blob/main/pi/pihomelab_bot.py) · [Printer integration](https://github.com/new1513/ComHomeLab/tree/main/bambu) · [Sleep scheduler](https://github.com/new1513/ComHomeLab/blob/main/scheduled_sleep.ps1)

### [WTK-Games](https://github.com/new1513/WTK-Games)

In my fork of [Itsmnatom’s multiplayer card game](https://github.com/Itsmnatom/WTK-Games), I worked on the JavaScript interface for drafting heroes, playing cards and selecting opponents.

[Hero draft](https://github.com/new1513/WTK-Games/blob/main/room_app.js#L701) · [Card selection](https://github.com/new1513/WTK-Games/blob/main/room_app.js#L1185) · [Target selection](https://github.com/new1513/WTK-Games/blob/main/room_app.js#L1247)

## Skills

- **Robotics and fabrication** — DOBOT CR5, Blockly, Arduino, ESP32, Raspberry Pi, SolidWorks, Blender, 3D printing and PLC fundamentals
- **Applied AI** — Python, scikit-learn, NumPy, pandas, signal processing and time-series regression
- **Software and systems** — C, C++, Java, JavaScript, HTML, CSS, SQL, Git, Linux, Docker and MQTT

## Training and design

- **BRICS Skills Competition · Team assistant** — Practiced camera-based object detection on conveyor belts and advanced robot motion programming at a DOBOT Thailand workshop for finalists.
- **D-ver · Mascot design** — Designed a mascot for the Computer Engineering department that was produced as a plush toy for sale and as a gift for visitors to the Faculty of Engineering.
