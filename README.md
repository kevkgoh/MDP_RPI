# MDP Raspberry Pi Controller

> **Branch: `A5`.** This branch contains the Raspberry Pi controller plus two standalone hardware utilities described below. The main startup flow remains `python3 app.py` after addressing the Python compatibility note.

This repository contains the Raspberry Pi software for a Multi-Disciplinary Project (MDP) autonomous robot. The robot is designed to navigate a map, coordinate movement through an STM motor-control board, and identify symbols on obstacles using its camera. The project combines work across the Raspberry Pi, Android app, algorithm computer, camera-processing computer, and STM firmware; this repository covers the Raspberry Pi controller and its example clients.

The controller acts as the robot's communications hub. It accepts mission and status messages, forwards movement commands to the STM board, requests camera captures, and returns image-recognition results to the Android app and algorithm computer.

## System overview

```text
Android app  <-- Bluetooth RFCOMM -->  Raspberry Pi  <-- TCP -->  Algorithm PC
                                          |   ^
                                   Serial|   |TCP image stream
                                          v   |
                                      STM board   Camera-processing PC
```

The Raspberry Pi runs the services in `app.py` as separate processes:

| Component | Source | Connection | Purpose |
| --- | --- | --- | --- |
| Algorithm server | `Algo/AlgoServer.py` | TCP port `5000` | Receives commands and routes movement, robot status, and image requests. |
| Android Bluetooth | `Android/BluetoothMgmt.py` | Bluetooth RFCOMM channel `1` | Receives Android messages and sends routed updates back to the app. |
| STM serial controller | `RCar/RCMgmt.py` | `/dev/ttyUSB0`, `115200` baud | Sends movement commands to the STM board and forwards its responses. |
| Raspberry Pi camera | `Camera/CameraServer.py` | TCP port `5001` | Captures a JPEG when requested and streams it to the camera-processing PC. |
| Packet router | `Networking/PacketHandler.py` | Internal multiprocessing queue | Dispatches messages to the service named by each packet header. |

The camera-processing client example is in `Camera/clientPC.py`. It receives the length-prefixed JPEG stream and sends a response back to the Raspberry Pi; the example does not include an image-recognition model.

### A5 branch utilities

- `ImgRPI.py` captures a frame with the Pi camera and sends it through ImageZMQ to `tcp://192.168.33.15:5555`. It is a separate one-shot script and is not started by `app.py`. It needs `imutils` and `imagezmq`, and a compatible ImageZMQ receiver must be running at the configured address.
- `stm.py` is a separate serial test utility. It contains hard-coded serial device paths and sends the `d157` movement command when run directly. Use it only when the STM/robot is connected and the robot is secured for a movement test.

## Hardware and software

This code expects a Raspberry Pi with a compatible Raspberry Pi camera, a Bluetooth adapter, and an STM board connected over USB serial. It also expects an Android app, an algorithm client, and a camera-processing client on the same configured network/Bluetooth setup.

The checked-in code imports `pyserial`, `PyBluez` (`bluetooth`), and the legacy `picamera` module. `Camera/clientPC.py` additionally imports Pillow. No dependency lockfile or requirements file is included. Install versions supported by the Raspberry Pi OS image and camera stack; `picamera` is the legacy camera API and is not interchangeable with `picamera2`.

**Python compatibility needs attention before first run.** Most of the code uses Python 3 syntax (including syntax requiring Python 3.8 or newer), but `RCar/RCMgmt.py` also contains a Python 2 style `print >> stderr` statement. That statement prevents Python 3 from parsing the controller. Update it to Python 3 syntax (for example, `print(e, file=stderr)`) before starting the application, or otherwise make the project consistently compatible with the interpreter you intend to use.

## Configuration

Before running, review the connection values in `app.py` and the client scripts:

- `app.py`: Raspberry Pi address `192.168.33.1`, algorithm port `5000`, camera port `5001`, serial device `/dev/ttyUSB0`, and baud rate `115200`.
- `Camera/clientPC.py`: connects to `192.168.33.1:5001`.
- `Algo/Client.java`: example algorithm client connects to `192.168.33.1:5000`.
- `Android/BluetoothMgmt.py`: accepts Bluetooth connections on RFCOMM channel `1` and currently allows only the two MAC addresses in its `whitelist`.

Update these values to match your network, serial device, and Android device before use. Ensure the Raspberry Pi can bind to the configured address and that the clients can reach the corresponding ports.

## Setup and start

### 1. Prepare the Raspberry Pi

Use a Raspberry Pi OS image and Python environment that support the connected camera and the legacy `picamera` API. Connect and enable the Pi camera, Bluetooth, and STM board. Install compatible versions of `pyserial`, `PyBluez`, and `picamera` for that OS. The camera-processing client also needs Pillow; install it on the computer that will run `Camera/clientPC.py`. Package names and installation methods vary across Raspberry Pi OS releases, so use packages that match the chosen OS rather than assuming one universal `pip` command.

### 2. Configure connections

Review the hard-coded values listed in [Configuration](#configuration). Set the Raspberry Pi's network address, serial device, and Android Bluetooth whitelist to match your hardware. Make sure the algorithm and camera-processing computers can reach the Pi on ports `5000` and `5001`.

### 3. Start the services

After resolving the Python compatibility issue above, run the controller on the Raspberry Pi from the repository root:

```bash
python3 app.py
```

`app.py` starts the algorithm TCP server, Android Bluetooth service, STM serial service, and Pi camera server. It writes diagnostic logs to `DebugLog.txt` and remains running to route messages.

### 4. Connect the other system components

Start the algorithm client/server on the algorithm computer and the image-recognition client on the camera-processing computer, then connect the Android app over Bluetooth and power the STM board. `Algo/Client.java` is a basic TCP client example; `Camera/clientPC.py` is a camera-stream client example. These are examples, not a complete algorithm or image-recognition implementation. Start the controller with the required hardware connected because its service processes open the serial port and initialize the camera during startup.

## Message routing

Internal messages use colon-delimited headers to identify a destination. For example, `:STM:w010` routes `w010` to the STM service, while `ALG:IMG:x` requests a camera capture through the image service. The router dispatches to services registered under `ALG`, `AND`, `STM`, and `IMG`.

The algorithm server recognizes movement commands containing a direction character (`w`, `s`, `a`, `d`, `j`, `k`, `n`, or `m`) followed by three digits. It also handles robot status messages and image-recognition requests. The exact command meanings and full protocol are shared with the Android, algorithm, and STM firmware projects and are not defined completely in this repository.

## Repository layout

```text
MDP_RPI/
├── app.py                    # Starts services and routes queued messages
├── Algo/
│   ├── AlgoServer.py          # TCP server for the algorithm computer
│   └── Client.java            # Example TCP client
├── Android/
│   └── BluetoothMgmt.py      # Android Bluetooth service
├── Camera/
│   ├── CameraServer.py        # Pi camera capture and image stream server
│   ├── clientPC.py            # Example image-processing client
│   ├── takePic.py             # Camera capture utility
│   └── takeVid.py             # Camera video utility
├── Networking/
│   └── PacketHandler.py       # Internal packet router
└── RCar/
    └── RCMgmt.py              # STM serial communication
```

## Troubleshooting

- **Address already in use / bind fails:** check that the IP configured in `app.py` is assigned to the Raspberry Pi and that no other process is using ports `5000` or `5001`.
- **Serial connection does not open:** check the STM USB connection and update the serial device path if it is not `/dev/ttyUSB0`.
- **Android cannot connect:** confirm Bluetooth is enabled, use RFCOMM channel `1`, and add the Android device's Bluetooth MAC address to the whitelist in `Android/BluetoothMgmt.py`.
- **Camera module import or initialization fails:** confirm the camera is connected and enabled, and that the Raspberry Pi OS supports the `picamera` API used by this code.
- **Messages are not routed:** check the packet destination header and inspect the console output and `DebugLog.txt`.

## Notes

This repository contains the Raspberry Pi side of a larger robot system. The algorithm, Android application, and STM firmware are separate components and are not included here. Hardware-dependent behavior has not been validated by these setup instructions.
