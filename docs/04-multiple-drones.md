# 4. Multiple Drones

You can run up to **7 simulated drones** at once. Each one is a completely
independent `sitl_N` + `drone_backend_N` pair with its own MQTT topics
(`uav/1/...`, `uav/2/...`, ...). All of them share the one broker.

---

## How the fleet is defined

Four settings in `.env` control the fleet:

| Setting | Default | Meaning |
|---------|---------|---------|
| `NUM_DRONES` | `1` | How many drones to start, 1–7 |
| `CENTER_LOCATION` | `ND` | Where to start them: a `nickname` from `locations.json` |
| `DRONE_SPACING_M` | `15` | Distance in metres between neighbouring drones |
| `CENTER_HEADING` | `0` | Initial heading of every drone, in degrees |

With one drone, it starts exactly at the centre location. With more than
one, the drones are spaced evenly on a ring around the centre point.

`scripts/generate_fleet.py` turns these settings into
`docker-compose.override.yml`, which Docker Compose loads automatically.
**After changing any of them, regenerate and restart:**

```bash
python scripts/generate_fleet.py
docker compose up -d --remove-orphans
```

`--remove-orphans` stops the containers for drones that no longer exist if
you *lowered* `NUM_DRONES`.

---

## Step 1: Start three drones

Either switch to the three-drone template:

```bash
cp .env.multi .env
python scripts/generate_fleet.py
docker compose up -d --remove-orphans
```

or keep your `.env` and override it for one run with flags:

```bash
python scripts/generate_fleet.py --num-drones 3
docker compose up -d --remove-orphans
```

Flags (`--num-drones`, `--location`, `--spacing`, `--heading`) apply to that
run only and never edit `.env`. Run `python scripts/generate_fleet.py --help`
to see them all.

Check that they're up:

```bash
docker compose ps
```

You should see `mosquitto` plus `sitl_1..3` and `drone_backend_1..3`. Give
the drones 30–60 s to settle before flying.

---

## Step 2: Fly all three at once

```bash
python scripts/fleet_demo/run_fleet_demo.py
```

This starts three scripts in parallel, each with different missions:

| Drone | Script | Mission |
|-------|--------|---------|
| 1 | `flight_vehicle_1.py` | square (`goto`) |
| 2 | `flight_vehicle_2.py` | circle (`circle`, `interrupt`) |
| 3 | `flight_vehicle_3.py` | out and back (`fly_home`) |

The output lines are prefixed `[vehicle N]` so you can follow each one.
The demo expects exactly three drones.

To *see* all three at once, use new-gui ([guide 5](05-new-gui.md)). The
simple matplotlib viewer shows one drone at a time.

---

## Step 3: Point a single-drone tool at a different drone

The viewer and the example scripts default to drone 1. Set `VEHICLE_ID` in
the shell to pick another:

```bash
VEHICLE_ID=2 python client/matplotlib_view.py
VEHICLE_ID=2 python scripts/test_flight.py
```

In your own code, just use the right id in the topic name:
`uav/2/command`, `uav/2/telemetry`, and so on.

---

## Step 4: Start somewhere else

Locations live in `locations.json`. Two are included: `ND` (Notre Dame
Stadium) and `CMAC` (ArduPilot's default field in Canberra). Add your own:

```json
{
  "name": "My Field",
  "nickname": "FIELD",
  "lat": 41.7000,
  "lon": -86.2400,
  "alt": 220
}
```

`alt` is the ground elevation **above sea level** in metres. Look it up on
any elevation map; a wrong value only shifts `alt_amsl`. Nicknames must be
unique.

Then either set `CENTER_LOCATION=FIELD` in `.env`, or:

```bash
python scripts/generate_fleet.py --location FIELD --num-drones 3
docker compose up -d --remove-orphans
```

Changing location restarts the simulated drones at the new spot.

---

## Going back to one drone

```bash
cp .env.single .env
python scripts/generate_fleet.py
docker compose up -d --remove-orphans
```

---

**Next:** [5. The new-gui map viewer](05-new-gui.md)
