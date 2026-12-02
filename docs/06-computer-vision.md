# 6. Computer Vision: Detecting People from the Drone Camera

This guide uses new-gui's simulated camera ([guide 5](05-new-gui.md)) and a
YOLO object detector (YOLO26n, downloaded automatically, about 5 MB, the first
time it is used) to:

1. collect camera frames to disk,
2. detect people in them,
3. convert a detection's pixel position into latitude/longitude, and
4. run detection live, publishing an event whenever a person is found.

Run all the commands here from this folder with the virtual environment
active.

---

## Step 1: Install the vision packages

These are kept separate from the basic install because PyTorch is large
(about 1 GB):

```bash
pip install -r cv/requirements.txt
```

The detection model, `yolo26n.pt`, isn't stored in this repository. The
first script that needs it downloads it into `cv/` automatically. Ultralytics
and its models are AGPL-3.0 licensed; see
[THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

`cv/requirements.txt` deliberately installs the **CPU-only** PyTorch build.
The default PyTorch package bundles NVIDIA libraries that crash on import
on machines without an NVIDIA GPU (including plain WSL2). CPU is fast enough
for these small images.

---

## Step 2: Set up a scene and start streaming

1. The simulator is running and new-gui is open (`python dronemap.py` in
   `~/drone-gui-lite`).
2. In new-gui's **Scene Builder**, drag two or three people onto the map
   within about 30 m of the drone's start position, and save the scene.
3. Click the drone's **C** button so it turns red (streaming).
4. Take off and fly over the people. For example:

   ```bash
   python scripts/test_flight.py
   ```

   or your own mission from [guide 3](03-commanding-the-drone.md). Hovering
   at 15–25 m works well: higher altitudes cover more ground, but each
   person is fewer pixels.

You can check that frames are arriving with:

```bash
mosquitto_sub -h localhost -t 'VIDEO_STREAM/+/frame' -C 1 | head -c 300
```

Each frame message is JSON:

```json
{
  "drone": "Fuchsia",
  "timestamp": 1737000000.1,
  "format": "jpeg",
  "image_b64": "<base64 JPEG>",
  "pose": {"lat": 41.69, "lon": -86.23, "agl_m": 20.0, "zoom": 1.0, "north_up": true, ...}
}
```

`pose` records exactly where the drone was and how high it was when the
frame was rendered. Geolocation (Step 5) depends on it.

---

## Step 3: Collect frames

```bash
python cv/frame-collection.py
```

Leave it running while the drone flies, then stop it with `Ctrl-C`. Every
frame is saved as a JPEG, one folder per drone per run:

```
cv/data/Fuchsia-12-02-2026-001/frame_00001.jpg
cv/data/Fuchsia-12-02-2026-001/frame_00002.jpg
...
```

Running it again on the same day starts a new `-002` folder instead of
overwriting.

---

## Step 4: Detect people in saved frames

```bash
cd cv
python detect-people.py data/Fuchsia-12-02-2026-001
cd ..
```

(Use your own folder name.) For each frame, it prints how many people it
found, and it writes:

- `<folder>/detections/`: every frame with detection boxes drawn on, so you
  can check the results visually
- `<folder>/found/` and `<folder>/not-found/`: the original frames sorted by
  whether a person was detected

Options: `--conf 0.4` raises the confidence threshold (fewer false
positives, more misses). `--model` selects other weights.

> The stock model was trained on real photographs. Look through
> `detections/` to see how well it handles new-gui's simulated people from
> above, and at which altitudes it starts to miss them. Those collected
> frames are also exactly what you'd use to fine-tune a model if needed.

---

## Step 5: Pixel → latitude/longitude

Because the simulated camera points straight down and the image is
north-up, geolocation is just scaling. The ground area covered by a frame
is

```
footprint_width  = 2 · agl · tan(fov_h / 2) / zoom
footprint_height = 2 · agl · tan(fov_v / 2) / zoom
```

so each pixel's offset from the image centre is a ground offset (east /
south) from the point directly below the drone. `cv/geolocate.py`
implements this:

```python
from geolocate import pixel_to_latlon
lat, lon = pixel_to_latlon(u, v, image_w, image_h, frame["pose"])
```

Here `(u, v)` is the pixel position, for example the centre of a YOLO
box. A real, tilted camera needs
the full camera projection (intrinsics, attitude, terrain), but the nadir
simulation keeps this simple.

---

## Step 6: Live detection with events

`person_event_detector.py` puts the pieces together. It subscribes to every
drone's camera, runs YOLO on the newest frame from each drone, geolocates
each person, and publishes an event to the MQTT topic `mission/events`:

```bash
cd cv
python person_event_detector.py
```

```json
// mission/events
{"event_id": "...", "type": "person", "lat": 41.6987, "lon": -86.2371,
 "confidence": 0.82, "source_uav": "1", "source_drone": "Fuchsia",
 "timestamp": 1737000000.1, "image_b64": "<annotated JPEG>"}
```

Two filters keep the event stream clean:

- **Confirmation:** a person must be detected at least `--min-hits` times
  (default 2) close together within a short window before an event is
  raised, so a one-frame false positive never becomes an event.
- **De-duplication:** once reported, more sightings of the same spot
  are treated as the same person (a circling drone sees them in every
  frame). The event is re-announced only occasionally.

Options: `--conf`, `--min-hits`, and `--save-dir data/events` (saves the
annotated image of each event). Watch the events from another terminal:

```bash
mosquitto_sub -h localhost -t mission/events | cut -c1-200
```

Your own code can subscribe to `mission/events` and react, for example by
sending the nearest drone a `circle` command around the detected position.

`cv/test_person_events.py` contains unit tests for the geolocation,
confirmation, and de-duplication logic:

```bash
python -m unittest test_person_events   # from cv/
```

---

## Step 7: A flight that looks as it goes

`scripts/test_vision_flight.py` flies a route (takeoff, waypoints, hover,
circle, fly home, land). At each hover and during the circle, it runs
person detection on the latest camera frame and reports what it saw:

```bash
cd ~/drone-sim-lite
python scripts/test_vision_flight.py
```

Make sure the drone's camera is streaming in new-gui first. If no frames
arrive, the flight still completes and detection is skipped. With more
than one drone streaming, choose which camera to use with
`VIDEO_STREAM_NAME=Fuchsia python scripts/test_vision_flight.py`.

---

That's the full set of basics. For how the system is built, and for the
complete topic reference, see [Architecture](architecture.md).
