# Architecture

How the simulation stack is built and why. You don't need this to use the
guides. Read it when you want to change the backend or build your own
client.

## System diagram

```
ArduPilot SITL x N         (containers sitl_1 .. sitl_N)
      |  MAVLink over UDP, one link per drone
      |  each SITL connects out: --out=udpout:drone_backend_N:14550
      v
drone_backend.py x N       (containers drone_backend_1 .. drone_backend_N)
      |  each listens on udpin:0.0.0.0:14550 inside its own container
      |  MQTT publish/subscribe, topics uav/<id>/...
      v
Mosquitto broker           (container, port 1883 published to the host)
      |
      v
Host programs: matplotlib_view.py, your scripts, new-gui, cv/ detectors
```

Everything above the broker runs in Docker on one Compose network. Only
MQTT, a single published TCP port, crosses from Docker to your machine.
Each `sitl_N`/`drone_backend_N` pair is independent: no shared state
between drones.

## Design choices

**One MAVLink speaker per drone.** `drone_backend.py` is the only program
that talks MAVLink (via `pymavlink`). Every other program is an MQTT
client. So any number of frontends can be built against one small JSON
contract, and a viewer can be replaced without touching the backend.

**The backend runs in Docker, next to the simulator.** A UDP link between
your machine and a container behaves differently on Docker Desktop, native
Linux, and WSL2. With the backend on the same Compose network as SITL, that
link uses Docker's service-name DNS (`drone_backend_N`) and never leaves
Docker. Only MQTT, a plain TCP connection, crosses to the host.

**Docker for infrastructure, not for the code you edit.** SITL and the
broker are pinned images. The backend's source files are mounted into its
container, so after editing `backend/*.py` you only need

```bash
docker compose restart drone_backend_1
```

with no image rebuild (unless `backend/requirements.txt` changes, in which
case `docker compose build`). Viewers and missions run directly on your
machine.

## Components

### Mosquitto broker
`eclipse-mosquitto:2`, port 1883, no authentication and no TLS
(`docker/mosquitto.conf`). It's for local development only. Don't expose
port 1883 to an untrusted network.

### ArduPilot SITL
ArduCopter 4.6.3 built from source into
`ghcr.io/janeclelandhuang/uav-course-sitl:copter-4.6.3` (public, pulled by
`docker compose pull`). `docker/Dockerfile.sitl` shows how it was built.
Each drone runs `sim_vehicle.py -v ArduCopter --custom-location=...`. The
`tty`/`stdin_open` settings let `docker compose attach sitl_N` reach the
MAVProxy prompt. Detach with `Ctrl-p Ctrl-q`; `Ctrl-C` stops the
simulator. The image is `linux/amd64` only, so Apple Silicon needs
Rosetta.

### drone_backend.py
- A single reader thread handles all incoming MAVLink. `HEARTBEAT` provides
  armed and mode. `GLOBAL_POSITION_INT` provides position, both altitudes,
  and heading. `VFR_HUD` provides groundspeed. `SYS_STATUS` provides the
  battery. `HOME_POSITION` provides home. (Two threads calling `recv_match`
  on one connection race each other, so there is only one.)
- The main loop publishes `uav/<id>/telemetry` at `TELEMETRY_HZ` (default
  4 Hz). It also advances any active circle manoeuvre.
- `handle_command` turns each JSON command into MAVLink, using helpers
  in `backend/mavlink_lib.py`:
  - `takeoff` is a complete action: it sets GUIDED mode, arms, then
    sends `NAV_TAKEOFF`. ArduCopter ignores a bare takeoff when it's not
    armed and in GUIDED.
  - `goto` sends a GUIDED position target.
  - `circle` is built in the backend. This firmware's GUIDED mode has no
    orbit command, so the backend streams position targets around the
    circle until `degrees` have been swept.
  - `fly_home` is a `goto` to the captured home position, at no lower than
    20 m. It doesn't land; send `land` separately.
  - Any new command cancels an active circle.
- `backend/monitor_signals.py` is the lookup table for runtime monitoring
  (the `monitored_data` categories and the `status_text` relay). To add a
  category, you add an entry to that table.
- When `UPDATE_DRONE` is set, the backend also publishes each drone's state
  in new-gui's `update_drone` format (see below).

## The MQTT contract

| Topic | Direction | Retained? | Purpose |
|---|---|---|---|
| `uav/<id>/telemetry` | backend → clients | no | Full vehicle state at `TELEMETRY_HZ` |
| `uav/<id>/command` | clients → backend | no | arm / disarm / takeoff / goto / circle / fly_home / interrupt / land / inject_fault |
| `uav/<id>/home` | backend → clients | **yes** | Home position, published once |
| `uav/<id>/monitor_config` | clients → backend | **yes** | Which monitoring categories to publish |
| `uav/<id>/monitored_data` | backend → clients | no | The requested categories, at `TELEMETRY_HZ` |
| `uav/<id>/status_text` | backend → clients | no | Each ArduPilot `STATUSTEXT`, relayed immediately |
| `update_drone` | backend → new-gui | no | Drone state in new-gui's format (only when `UPDATE_DRONE` is set) |
| `VIDEO_STREAM/<colour>/frame` | new-gui → clients | no | Simulated camera frames (JPEG, base64) with pose |
| `mission/events` | `person_event_detector.py` → clients | no (QoS 1) | Geolocated person detections |

Payload details and examples are in
[3. Commanding the drone](03-commanding-the-drone.md) and
[6. Computer vision](06-computer-vision.md).

### Simulated faults
`{"type": "inject_fault", "params": {"SIM_VIB_MOT_MAX": 95.2}}` sets
ArduPilot `SIM_*` simulation parameters, for example to cause vibration,
GPS loss, or a failing battery, so you can test monitoring code. The
backend refuses any parameter whose name doesn't start with `SIM_`, so this
command can never change real tuning parameters. See ArduPilot's SITL
parameter list for the available `SIM_*` parameters.

### Bad input
Malformed JSON, unknown command types, and unknown monitoring categories
are logged and ignored. The backend never crashes because of a client.

## Coordinate frames

**Latitude/longitude/altitude is the only frame that crosses a program
boundary.** It's what MAVLink uses, and it's unambiguous.

Local east/north/up metres (ENU) are private to each program. For example,
`matplotlib_view.py` converts to ENU only to draw a readable plot, and never
publishes it. Every program that wants a local frame should use the
retained `uav/<id>/home` as its origin. That way all programs agree on
where (0, 0) is.

`alt_rel` (above home) is the right altitude for flight logic. `alt_amsl`
(above sea level) is for terrain and elevation work.

## Fleet generation

Compose files can't loop, so `docker-compose.yml` only defines the broker.
`scripts/generate_fleet.py`:

1. reads `CENTER_LOCATION`, `CENTER_HEADING`, `NUM_DRONES`, and
   `DRONE_SPACING_M` from `.env`. Command-line flags override them; the
   order of precedence is flag > shell variable > `.env` > default.
2. looks up the location's lat/lon/alt in `locations.json`.
3. places one drone exactly at the centre, or, for N > 1, places N drones
   evenly on a ring. The ring radius is solved so that neighbouring drones
   are `DRONE_SPACING_M` apart (`chord = 2·R·sin(π/N)`).
4. writes `docker-compose.override.yml` with one `sitl_N`/`drone_backend_N`
   pair per drone, `VEHICLE_ID` = N. Compose merges that file
   automatically.

The script never runs Docker itself. After lowering `NUM_DRONES`, use
`docker compose up -d --remove-orphans` to stop the drones that are no
longer in the file.

## new-gui integration (`UPDATE_DRONE`)

With `UPDATE_DRONE=update_drone` in `.env`, each backend also publishes
new-gui's `update_drone` message every tick. This happens alongside the
normal telemetry, which is unchanged. Points to know:

- new-gui identifies drones by an HTML colour name. Drone ids 1–7 map to
  `Fuchsia, Navy, Purple, Aqua, Lime, Orange, Yellow`. An id beyond 7 falls
  back to the number and shows up grey.
- The heading is sent in degrees, which is what new-gui uses for drawing
  (even though its field is named `heading_rad`).
- new-gui flashes the icon when `onboard_pilot` is `takeoff` or `land`.
  The backend fills that field from `activity`.

## Configuration (`.env`)

| Variable | Default | Controls |
|---|---|---|
| `SITL_IMAGE` | GHCR `copter-4.6.3` image | Simulator image |
| `VEHICLE_ID` | `1` | Documentation only. Host scripts read `VEHICLE_ID` from the shell environment |
| `CENTER_LOCATION` | `ND` | `locations.json` nickname for the fleet centre |
| `CENTER_HEADING` | `0` | Starting heading (degrees) |
| `NUM_DRONES` | `1` | Number of drones, 1–7 |
| `DRONE_SPACING_M` | `15` | Metres between neighbouring drones |
| `UPDATE_DRONE` | `update_drone` | Topic for new-gui's drone messages; unset to disable |

## Versions

- ArduCopter `4.6.3` (SITL image)
- `backend/requirements.txt`: `pymavlink==2.4.41`, `paho-mqtt==2.1.0`
- `client/requirements.txt`: `paho-mqtt==2.1.0`, `matplotlib==3.9.2`, `PyQt5`
- `cv/requirements.txt`: `ultralytics==8.4.117`, CPU `torch`/`torchvision`, `paho-mqtt==2.1.0`

## Known quirks

- **`mode` stays `"LAND"` after landing** until the next mode change. Use
  `armed` or `activity` to tell that a landing has finished.
- **Arming can be refused for 30–60 s after a cold start** while the EKF
  and GPS settle. Re-send until telemetry confirms the command took effect.
- **Auto-disarm:** an armed drone that hasn't taken off disarms after
  about 10 s.
