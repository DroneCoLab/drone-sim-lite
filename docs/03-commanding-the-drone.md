# 3. Commanding the Drone

Every drone is controlled the same way: **publish a JSON command** to its
MQTT command topic and **subscribe to its JSON telemetry**. Any language
with an MQTT library works. The examples here use Python and `paho-mqtt`,
which is already installed in your virtual environment.

The broker is at `localhost:1883`. Each drone has a numeric id (`1`, `2`,
...) that appears in its topic names.

---

## Topics

| Topic | Direction | Retained? | What it carries |
|-------|-----------|-----------|-----------------|
| `uav/<id>/command` | you → drone | no | Commands (see below) |
| `uav/<id>/telemetry` | drone → you | no | Position, altitude, heading, speed, battery, mode, about 4 times per second |
| `uav/<id>/home` | drone → you | **yes** | The drone's home (launch) position, published once |
| `uav/<id>/status_text` | drone → you | no | ArduPilot's own text messages (`PreArm: ...`, failsafes), the moment they happen |
| `uav/<id>/monitor_config` | you → drone | **yes** | Which extra sensor categories you want on `monitored_data` |
| `uav/<id>/monitored_data` | drone → you | no | The sensor categories you asked for |

"Retained" means the broker keeps the last message and hands it to anyone
who subscribes later, so you always get `home` even if you connect after
the drone started.

---

## Commands

Publish one of these JSON objects to `uav/<id>/command`. Altitudes are
**metres above the home point** (`alt_rel`); latitude/longitude are decimal
degrees.

| Command | JSON | Notes |
|---------|------|-------|
| Arm | `{"type": "arm"}` | Usually not needed: `takeoff` arms for you |
| Disarm | `{"type": "disarm"}` | Only works on the ground |
| Take off | `{"type": "takeoff", "alt": 20}` | Switches to GUIDED mode, arms, and climbs to `alt` |
| Go to | `{"type": "goto", "lat": 41.6990, "lon": -86.2370, "alt": 20}` | Flies straight to the point and holds there |
| Circle | `{"type": "circle", "lat": 41.6990, "lon": -86.2370, "alt": 20, "radius": 15, "degrees": 720, "speed": 3}` | Orbits the centre point; `degrees` is the total sweep (720 = two laps), `speed` in m/s. Fly to the circle's edge first to avoid a jump onto it |
| Fly home | `{"type": "fly_home"}` | Returns above the launch point at no lower than 20 m and holds. Send `land` afterwards |
| Interrupt | `{"type": "interrupt"}` | Stop what you're doing and hold position |
| Land | `{"type": "land"}` | Lands where it is; disarms itself on touchdown |

Any new command replaces the current one. Sending `goto` in the middle of a
circle, for example, stops the circle. Malformed JSON and unknown commands
are logged by the backend and ignored.

> Commands are fire-and-forget. To know whether one worked, **watch
> telemetry** (for example, wait until `alt_rel` is near your takeoff
> altitude). Right after the simulator starts, ArduCopter may refuse to arm
> for 30–60 s. The example scripts handle this by re-sending a command
> every few seconds until telemetry shows it took effect.

---

## Telemetry

```json
// uav/1/telemetry
{
  "vehicle_id": "1", "timestamp": 1737000000.123,
  "lat": 41.700, "lon": -86.239,
  "alt_rel": 12.4, "alt_amsl": 237.5, "heading": 87.3,
  "groundspeed": 3.2, "battery_voltage": 12.1, "battery_level": 0.83,
  "armed": true, "mode": "GUIDED", "activity": "flying"
}
```

```json
// uav/1/home  (retained)
{"vehicle_id": "1", "lat": 41.700, "lon": -86.239, "alt": 225.1}
```

- `alt_rel`: metres above home. Use this for "have I reached my altitude".
- `alt_amsl`: metres above mean sea level, for terrain work.
- `heading`: degrees, 0 = north, clockwise.
- `battery_level`: 0.0–1.0, or `null` until the autopilot knows.
- `activity`: what the drone is doing: `idle`, `taking_off`, `flying`,
  `circling`, or `landing`. This is more useful than `mode`, because
  takeoff, goto, and circle all report `mode: "GUIDED"`.
- After landing, `mode` stays `"LAND"` until the next command. Check `armed`
  (it becomes `false`) or `activity` (`idle`) to tell that a landing has
  finished.

---

## Write your own mission

Save this as `my_mission.py` in this folder. It takes off, visits two
points 30 m north and 30 m east of home, comes home, and lands.

```python
import json, math, time
import paho.mqtt.client as mqtt

ID = "1"
latest = {}

def on_connect(client, userdata, flags, reason_code, properties):
    client.subscribe(f"uav/{ID}/telemetry")
    client.subscribe(f"uav/{ID}/home")

def on_message(client, userdata, msg):
    latest[msg.topic.split("/")[-1]] = json.loads(msg.payload)

def send(cmd):
    client.publish(f"uav/{ID}/command", json.dumps(cmd))
    print("sent", cmd)

def offset(lat, lon, north_m, east_m):
    """Small north/east offset in metres -> new lat/lon."""
    dlat = north_m / 111_320
    dlon = east_m / (111_320 * math.cos(math.radians(lat)))
    return lat + dlat, lon + dlon

def distance_m(lat1, lon1, lat2, lon2):
    dn = (lat2 - lat1) * 111_320
    de = (lon2 - lon1) * 111_320 * math.cos(math.radians(lat1))
    return math.hypot(dn, de)

def wait_until(check, cmd, timeout=90):
    """Send cmd, re-sending every 8 s until check(telemetry) is true."""
    start = last = time.time()
    send(cmd)
    while time.time() - start < timeout:
        t = latest.get("telemetry")
        if t and check(t):
            return
        if time.time() - last > 8:
            send(cmd); last = time.time()
        time.sleep(0.25)
    raise TimeoutError(f"timed out waiting on {cmd}")

client = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2)
client.on_connect, client.on_message = on_connect, on_message
client.connect("localhost", 1883)
client.loop_start()

while "home" not in latest:          # wait for the retained home position
    time.sleep(0.1)
home = latest["home"]
ALT = 20

wait_until(lambda t: t["alt_rel"] > ALT - 1, {"type": "takeoff", "alt": ALT})

for north, east in [(30, 0), (30, 30)]:
    lat, lon = offset(home["lat"], home["lon"], north, east)
    wait_until(lambda t: distance_m(t["lat"], t["lon"], lat, lon) < 2,
               {"type": "goto", "lat": lat, "lon": lon, "alt": ALT})

wait_until(lambda t: distance_m(t["lat"], t["lon"], home["lat"], home["lon"]) < 2,
           {"type": "fly_home"})
wait_until(lambda t: not t["armed"], {"type": "land"}, timeout=120)
print("mission complete")
client.loop_stop()
```

Run it with the viewer open:

```bash
python my_mission.py
```

For fuller examples with logging and error handling, see
`scripts/test_flight.py` (square) and `scripts/test_circle.py` (circle +
interrupt).

### Quick checks from the command line

With the Mosquitto CLI tools installed (`mosquitto-clients`), you can watch
or poke any topic directly:

```bash
mosquitto_sub -h localhost -t 'uav/1/#' -v                       # everything from drone 1
mosquitto_pub -h localhost -t uav/1/command -m '{"type":"land"}'  # send a command
```

---

## Extra sensor data: runtime monitoring

Beyond basic telemetry, the backend can stream extra sensor categories:

| Category | Fields |
|----------|--------|
| `vibration` | `vibration_x/y/z`, `clipping` |
| `gps` | `fix_type`, `satellites_visible`, `h_acc_m`, `v_acc_m`, `hdop_h`, `hdop_v` |
| `ekf` | EKF flags and variances |
| `compass` | `mag_x/y/z`, `field_magnitude` |
| `battery` | `voltage_v`, `current_a`, `remaining_pct` |

Ask for categories by publishing a **retained** message to
`uav/<id>/monitor_config`. Each message replaces the previous selection:

```json
{"categories": ["vibration", "gps"]}
```

The data then arrives on `uav/<id>/monitored_data`, about 4 times per
second. `client2/monitor_view.py` is a minimal working example: it requests
`vibration` and prints what comes back.

```bash
python client2/monitor_view.py
```

To add a new category, add an entry to `CATEGORY_HANDLERS` in
`backend/monitor_signals.py` and run `docker compose restart drone_backend_1`.
No rebuild is needed.

---

**Next:** [4. Multiple drones](04-multiple-drones.md)
