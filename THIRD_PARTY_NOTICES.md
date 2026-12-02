# Third-Party Software

The code and documentation in this repository are released under the
[MIT License](LICENSE). The repository does **not** include the third-party
software below. It is downloaded when you run the setup steps, and each
component stays under its own license.

| Component | License | How it is used |
|-----------|---------|----------------|
| [ArduPilot](https://github.com/ArduPilot/ardupilot) (ArduCopter SITL) | GPL-3.0 | Runs as a separate program in the `sitl_N` containers; talked to over MAVLink/UDP |
| [MAVProxy](https://github.com/ArduPilot/MAVProxy) | GPL-3.0 | Runs inside the SITL container |
| [pymavlink](https://github.com/ArduPilot/pymavlink) | LGPL-3.0 | Imported by `backend/` (installed in the backend container) |
| [Eclipse Mosquitto](https://github.com/eclipse/mosquitto) | EPL-2.0 / EDL-1.0 | MQTT broker container |
| [Eclipse Paho MQTT Python](https://github.com/eclipse/paho.mqtt.python) | EPL-2.0 / EDL-1.0 | Imported by all MQTT clients |
| [Matplotlib](https://matplotlib.org) | Matplotlib License (PSF-based) | Imported by `client/matplotlib_view.py` |
| [PyQt5](https://www.riverbankcomputing.com/software/pyqt/) | GPL-3.0 | Installed as Matplotlib's window backend; not imported directly |
| [Ultralytics](https://github.com/ultralytics/ultralytics) and the YOLO26n weights (`yolo26n.pt`) | AGPL-3.0 | Imported by `cv/`; the weights are downloaded automatically on first use. Commercial use of Ultralytics software or models may require a license from Ultralytics |
| [PyTorch](https://pytorch.org) | BSD-3-Clause | Dependency of Ultralytics |

## Simulator image and source code

The simulator image `ghcr.io/janeclelandhuang/uav-course-sitl:copter-4.6.3`
contains compiled ArduPilot and MAVProxy, which are GPL-3.0. It is built by
[`docker/Dockerfile.sitl`](docker/Dockerfile.sitl) from unmodified upstream
sources:

- ArduPilot, tag [`Copter-4.6.3`](https://github.com/ArduPilot/ardupilot/tree/Copter-4.6.3)
- MAVProxy, the PyPI release installed at build time
- Base image `ardupilot/ardupilot-dev-base:v0.2.0`

To rebuild the image from source yourself:

```bash
docker build -f docker/Dockerfile.sitl -t uav-course-sitl:copter-4.6.3 docker/
```

Then set `SITL_IMAGE=uav-course-sitl:copter-4.6.3` in `.env`.

## Related repositories

## Related repositories

Guides 5 and 6 use [drone-gui-lite](https://github.com/DroneCoLab/drone-gui-lite),
the map viewer, which lives in its own repository. None of its code is
included here.
