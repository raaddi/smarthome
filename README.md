# SmartHome — a physical smart home model

SmartHome is a working scale model of a house controlled from a web browser. It was created as an engineering project to show how software, electronics and a physical model can work together in one small system.

The model combines an Arduino Mega 2560, a Raspberry Pi, servo motors, LED lighting, MQ-9 gas sensors and ventilation fans. The Raspberry Pi hosts the web application, while the Arduino communicates with the hardware and performs the low-level control.

<p align="center">
  <a href="media/images/README.md"><img src="media/images/physical-model/top-view.png" alt="Top view of the physical SmartHome model" width="560"></a>
</p>

See the [project gallery](media/images/README.md) for photos of the finished model, electronics, 3D renders, schematics and the control panel.

## What the project can do

- control six physical elements, such as gates and doors, with servos;
- switch ten LED lighting points on and off from a browser;
- monitor four MQ-9 gas sensors;
- start four ventilation fans when the sensor readings exceed the configured threshold;
- communicate between the Raspberry Pi and Arduino over USB serial connection.

## How it works

The user opens the web dashboard on a phone or computer. The Flask application running on the Raspberry Pi translates the selected action into a short serial command and sends it to the Arduino. The Arduino then moves a servo, changes an LED state or reacts to the gas sensors and fans.

```text
Phone or laptop
       |
       | HTTP
       v
Flask web dashboard on Raspberry Pi
       |
       | USB serial
       v
Arduino Mega 2560
       |
       +-- servo motors
       +-- LED lighting
       +-- MQ-9 gas sensors
       +-- ventilation fans
```

## Repository structure

```text
.
|-- app.py                         # Flask application and serial communication
|-- templates/index.html           # Web control panel
|-- firmware/smarthome/            # Arduino Mega 2560 firmware
|-- hardware/kicad/SmartHome/      # KiCad schematics and PCB project
|-- hardware/models/               # 3D model files
`-- media/                         # Photos, renders and demonstration videos
```

## Running the software

The physical model must be assembled and the Arduino firmware must be uploaded before the hardware features can be used.

1. Upload `firmware/smarthome/smarthome.ino` to an Arduino Mega 2560 using the Arduino IDE.
2. Connect the Arduino to the Raspberry Pi or another computer with a USB cable.
3. Create a virtual environment and install the Python dependencies:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

4. If necessary, set the serial port. The default on Linux is `/dev/ttyACM0`:

   ```powershell
   $env:SERIAL_PORT = "COM3"
   ```

5. Start the Flask application:

   ```powershell
   python app.py
   ```

Open `http://localhost:5000` in a browser. When the application runs on a Raspberry Pi, open the Pi's local IP address from another device on the same network.

## Serial commands

The web application sends simple newline-terminated commands to the Arduino:

```text
SERVO <id> <position>
LED <id> <state>
```

For example:

```text
SERVO 1 110
LED 3 1
LED 3 0
```

## Project materials

- [Project gallery](media/images/README.md) — photos, renders and screenshots;
- KiCad files in `hardware/kicad/SmartHome`;
- 3D model in `hardware/models/STL_Smarthome.stl`;
- gas sensor demonstration in `media/czujniki-gazu.mp4`;
- remote-control demonstration in `media/zdalne-sterowanie.mp4` (stored with Git LFS).
