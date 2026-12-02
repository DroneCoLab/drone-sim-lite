# 5. The new-gui Map Viewer

`new-gui` is a desktop map application (PyQt5) that shows every simulated
drone on a satellite/street map. It also provides the things the computer
vision guide needs:

- a **Scene Builder** for dropping simulated people and objects onto the map, and
- a **simulated downward-facing camera** for each drone, streamed over MQTT.

new-gui is in its own public repository,
[drone-gui-lite](https://github.com/DroneCoLab/drone-gui-lite). It talks to
the same MQTT broker as everything else, and needs only a running
simulator.

---

## Step 1: Get drone-gui-lite and install its requirements

Clone it **next to** this repository (not inside it):

```bash
cd ~
git clone https://github.com/DroneCoLab/drone-gui-lite.git
cd drone-gui-lite
source ~/drone-sim-lite/.venv/bin/activate
pip install -r requirements.txt
```

To get updates later, run `git pull` inside `~/drone-gui-lite`.

**WSL2:** PyQt5 needs a few system libraries that WSL2 doesn't include by
default. If new-gui exits with
`Could not load the Qt platform plugin "xcb"`, run:

```bash
sudo apt-get update
sudo apt-get install -y libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-render-util0 \
  libxcb-shape0 libxcb-xinerama0 libxcb-cursor0 libxcb-xkb1 libxkbcommon-x11-0 \
  libgl1 libegl1 libdbus-1-3
```

---

## Step 2: Make sure the drones publish what new-gui listens for

new-gui reads drone positions from the MQTT topic `update_drone`, not
`uav/<id>/telemetry`. The backend publishes that topic too, as long as
`.env` contains:

```
UPDATE_DRONE=update_drone
```

Both `.env.single` and `.env.multi` already include this line. If you built
your own `.env` from `.env.example`, add it, then restart the backends:

```bash
cd ~/drone-sim-lite
docker compose up -d
```

---

## Step 3: Launch new-gui

With the simulator running:

```bash
cd ~/drone-gui-lite
source ~/drone-sim-lite/.venv/bin/activate
python dronemap.py
```

The map opens centred on Notre Dame (the default location). Each drone
appears on the map in its own colour, with a matching card in the side
panel:

| Drone id | Colour name in new-gui |
|----------|------------------------|
| 1 | Fuchsia |
| 2 | Navy |
| 3 | Purple |
| 4 | Aqua |
| 5 | Lime |
| 6 | Orange |
| 7 | Yellow |

These colour names matter later: new-gui identifies drones by colour, and
the camera topics use them (for example `VIDEO_STREAM/Fuchsia/frame`).

Now fly something, for example `python scripts/test_flight.py` or the
fleet demo from [guide 4](04-multiple-drones.md), and watch the drones move
on the map. The icon flashes during takeoff and landing.

If you started the drones somewhere other than Notre Dame, pan the map to
them. You can save that area as a favourite (the favourites file is
`src/favorite_areas.json` in drone-gui-lite).

The map tiles are downloaded live, so new-gui needs an Internet connection.

---

## Step 4: Place simulated people (Scene Builder)

1. Click the **Scene Builder** button on the left tool ribbon (hover over
   the buttons to see their names).
2. Drag people (or other objects: events, clues) from the palette onto the
   map, near where your drone will fly.
3. To keep the scene, type a name under **"Save current draft as scene"**
   and click **Save**. Saved scenes are listed under **SAVED SCENES**,
   where you can show, hide, or delete each one.

One saved scene comes with new-gui: `PlaneCrash-PeppermintRd`.

The objects are drawn into the simulated camera image, so a drone flying
over them "sees" them. [Guide 6](06-computer-vision.md) uses this.

---

## Step 5: Turn on a drone's camera

Each drone card in the side panel has a small **C** button:

- **grey**: camera off
- **red**: camera **streaming**

Click it to toggle. While streaming, new-gui renders a top-down (nadir,
north-up) image of what's under the drone, including scene objects, about
every 0.3 s. It publishes each image to `VIDEO_STREAM/<colour>/frame`.

The camera simulation is controlled by `src/camera.config` in drone-gui-lite.
`"simulation": true` must be set; it already is. That file also sets the
field of view, image size, and frame interval.

---

**Next:** [6. Computer vision](06-computer-vision.md)
