# drone-sim-lite

A lightweight, ready-to-run simulated drone environment. It is a small,
self-contained alternative to the full DroneResponse stack. One command starts one or more
simulated quadcopters (ArduPilot ArduCopter in Software-In-The-Loop, "SITL").
You can then fly them from Python scripts, watch them on a live map, and
run person detection on a simulated downward-facing camera.

Everything that is hard to install (ArduPilot, MAVLink plumbing, the MQTT
broker) runs in Docker. Your own code runs on your machine as ordinary
Python and talks to the drones through simple JSON messages over MQTT.

## How the pieces fit

```
  ArduPilot SITL  x N        (Docker: sitl_1 .. sitl_N)
        |   MAVLink over UDP
        v
  drone_backend.py  x N      (Docker: drone_backend_1 .. drone_backend_N)
        |   JSON over MQTT, topics uav/<id>/...
        v
  Mosquitto MQTT broker      (Docker, port 1883 on your machine)
        |
        +--> your Python scripts      (fly missions, read telemetry)
        +--> client/matplotlib_view.py (simple single-drone viewer)
        +--> new-gui                   (map, multi-drone view, simulated camera)
                  |
                  +--> VIDEO_STREAM/<drone>/frame --> cv/ (YOLO person detection)
```

Only MQTT crosses from Docker to your machine. Your code never needs
MAVLink or ArduPilot knowledge, just "publish a JSON command, subscribe to
JSON telemetry".

## Guides

Work through them in order. Each one assumes the previous ones are done.

| # | Guide | What you'll do |
|---|-------|----------------|
| 1 | [Install and verify](docs/01-install.md) | Install prerequisites, start the simulator, run the health check |
| 2 | [First flight](docs/02-first-flight.md) | Open the viewer, fly a scripted square and a circle |
| 3 | [Commanding the drone](docs/03-commanding-the-drone.md) | The MQTT commands and telemetry; write your own mission |
| 4 | [Multiple drones](docs/04-multiple-drones.md) | Launch a fleet, change the start location, fly drones at the same time |
| 5 | [The new-gui map viewer](docs/05-new-gui.md) | Install new-gui (drone-gui-lite), see every drone on a map, place simulated people |
| 6 | [Computer vision](docs/06-computer-vision.md) | Stream the simulated camera, collect frames, detect and geolocate people |

Reference:

- [Architecture](docs/architecture.md): how the system is built, the full MQTT contract, and design notes
- [Troubleshooting](docs/troubleshooting.md)

## Folder layout

```
README.md               this file
docs/                   the guides above
docker-compose.yml      MQTT broker (the drones are added by generate_fleet.py)
docker/                 Dockerfiles and broker config
backend/                drone_backend.py: MAVLink <-> MQTT bridge (runs in Docker)
client/                 matplotlib_view.py: simple live viewer
client2/                monitor_view.py: runtime-monitoring example client
scripts/                setup, health check, and example flights
cv/                     YOLO person detection and geolocation
locations.json          named start locations for the drones
.env.single             config template: one drone
.env.multi              config template: three drones
.env.example            annotated reference for every config setting
```

## Quick start (if you've done this before)

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r client/requirements.txt
cp .env.single .env
python scripts/generate_fleet.py
docker compose pull && docker compose up -d
python scripts/verify_setup.py
python client/matplotlib_view.py &      # viewer
python scripts/test_flight.py           # fly a square
docker compose down                     # when finished
```

## License

MIT, see [LICENSE](LICENSE). This repository builds on ArduPilot (GPL-3.0),
Ultralytics YOLO (AGPL-3.0), and other components that keep their own
licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
