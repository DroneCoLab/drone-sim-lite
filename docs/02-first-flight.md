# 2. First Flight

Here you'll watch the drone in a live viewer and fly two scripted missions.

Before you start: the simulator is running (`docker compose ps` shows
`sitl_1` and `drone_backend_1`) and your virtual environment is active
(`source .venv/bin/activate`).

---

## Step 1: Open the viewer

In a first terminal:

```bash
python client/matplotlib_view.py
```

A window opens showing the drone's position (in metres east/north of its
home point), heading, altitude, mode, and battery. The drone is sitting on
the ground, so nothing moves yet.

> **WSL2:** if the window never appears, or you see an `xcb` plugin
> error, see [Troubleshooting](troubleshooting.md#matplotlib--qt-window-never-appears-wsl2).

---

## Step 2: Fly a square

Open a **second terminal**, then run:

```bash
cd ~/drone-sim-lite
source .venv/bin/activate
python scripts/test_flight.py
```

The script:

1. arms the drone and takes off to 20 m,
2. flies a 15 m square,
3. lands.

Watch the viewer trace the square. The script prints each step. If a
command is rejected (for example, the drone isn't ready to arm yet), it
re-sends it every few seconds until it works.

---

## Step 3: Fly a circle (and interrupt it)

```bash
python scripts/test_circle.py
```

This takes off, flies to the edge of a 15 m-radius circle, starts a
two-lap (720°) orbit, **interrupts** it partway through with an
`interrupt` command, flies to a new point, and lands. It shows that any new
command cleanly replaces whatever the drone was doing.

---

## Step 4: Read the scripts

Open `scripts/test_flight.py`. The whole mission is ordinary Python that
publishes small JSON messages such as

```json
{"type": "takeoff", "alt": 20}
{"type": "goto", "lat": 41.6987, "lon": -86.2370, "alt": 20}
{"type": "land"}
```

to the MQTT topic `uav/1/command`. It then waits on `uav/1/telemetry` until
the drone has arrived. [Guide 3](03-commanding-the-drone.md) covers every
command and shows you how to write your own mission.

---

## Optional: manual control from the simulator console

You can type ArduPilot (MAVProxy) commands directly into the simulator:

```bash
docker compose attach sitl_1
```

Then try, for example:

```
mode guided
arm throttle
takeoff 10
```

You have about 10 seconds after arming to take off before ArduCopter
disarms again automatically.

**To leave the console, press `Ctrl-p` then `Ctrl-q`.** Do **not** press
`Ctrl-C`, which stops the simulator. (If you do, run `docker compose up -d`
to bring it back.)

---

## Optional: disarm from the command line

`scripts/disarm.sh` sends a single `disarm` command over MQTT. It needs the
Mosquitto command-line tools (`sudo apt install mosquitto-clients` on
Ubuntu/WSL2, `brew install mosquitto` on macOS):

```bash
bash scripts/disarm.sh
```

---

## Optional: talk MAVLink directly (no MQTT)

`scripts/simple_flight.py` flies a short mission by sending MAVLink straight
to the autopilot, with no MQTT layer. It's useful for seeing what the
backend does on your behalf. Only one program can speak MAVLink to a drone
at a time, so this one temporarily replaces the backend:

```bash
docker compose stop drone_backend_1
docker compose run --rm --no-deps --use-aliases \
  -v "$(pwd)/scripts/simple_flight.py:/app/simple_flight.py" \
  drone_backend_1 python simple_flight.py
docker compose start drone_backend_1
```

---

**Next:** [3. Commanding the drone](03-commanding-the-drone.md)
