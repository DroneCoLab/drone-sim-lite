# Troubleshooting

Start with `python scripts/verify_setup.py`. It checks each layer and says
which one failed. The container logs are the next place to look:

```bash
docker compose ps
docker compose logs sitl_1
docker compose logs drone_backend_1
```

---

## `docker: command not found` / Docker isn't installed
Install Docker ([guide 1](01-install.md), Step 1). On Windows, the `docker`
command must work *inside* your WSL2 terminal. In Docker Desktop, enable
**Settings → Resources → WSL integration** for your distro.

## Docker daemon not running
Start Docker Desktop, or on Linux/WSL2 without Desktop:
```bash
sudo systemctl start docker
```

## `permission denied ... docker.sock` (Linux/WSL2)
```bash
sudo usermod -aG docker $USER
```
Then log out and back in (on WSL2, run `wsl --shutdown` from PowerShell and
reopen the terminal).

## `docker compose pull` fails or hangs
- **Corporate VPN or firewall:** the pull needs Docker Hub and `ghcr.io`.
  Try another network.
- **Out of disk space:** you need about 8 GB free. On macOS, also check
  Docker Desktop's own **Settings → Resources → Advanced → disk usage
  limit**, which caps Docker regardless of your Mac's free space.

## Only `mosquitto` starts, with no `sitl_1` / `drone_backend_1`
`docker-compose.override.yml` is missing. Run
`python scripts/generate_fleet.py`, then `docker compose up -d`.

## Port 1883 already in use
Another MQTT broker, or another copy of this stack, is running. Stop it
(`docker compose down` in that folder, or `docker ps` to find it), then run
`docker compose up -d` again.

## Health check fails right after startup
This is usually normal. ArduCopter won't arm for 30–60 s after a cold start.
Wait a minute and run `verify_setup.py` again. If it still fails, look for
`PreArm:` lines in `docker compose logs sitl_1`.

## A flight script just keeps "re-sending"
The command is being refused. Watch the reason live:
```bash
mosquitto_sub -h localhost -t 'uav/1/status_text'
```
Also check that `VEHICLE_ID` matches a drone that's actually running.

## I pressed Ctrl-C while attached to `sitl_1`
That stops the simulator. Run `docker compose up -d` to restart it. Next
time, detach with `Ctrl-p Ctrl-q`.

## Matplotlib / Qt window never appears (WSL2)
Two different causes. Check which message you see.

**`Could not load the Qt platform plugin "xcb"`, then `Aborted`.** WSL2
is missing system libraries. Find out which:
```bash
ldd .venv/lib/python3.12/site-packages/PyQt5/Qt5/plugins/platforms/libqxcb.so | grep "not found"
```
Usually `sudo apt-get install -y libxcb-shape0` fixes it. Otherwise install
the full set:
```bash
sudo apt-get install -y libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-render-util0 \
  libxcb-shape0 libxcb-xinerama0 libxcb-cursor0 libxcb-xkb1 libxkbcommon-x11-0 \
  libgl1 libegl1 libdbus-1-3
```

**`QStandardPaths: wrong permissions on runtime directory /run/user/1000`.**
The window can silently fail to appear. Fix:
```bash
chmod 700 /run/user/1000
```
This can reset after a WSL restart. Run it again if the warning comes back.

## Apple Silicon: the simulator is very slow or crashes
Turn on Rosetta emulation and raise Docker's CPU and memory
([guide 1](01-install.md), Step 1). If the Rosetta checkbox is missing, set
the Virtual Machine Manager to **Apple Virtualization framework** first.

## Virtualization disabled in BIOS/UEFI
Docker reports this explicitly. On Windows it usually appears as a WSL2
install failure or "Hardware assisted virtualization ... must be enabled".

1. Reboot into BIOS/UEFI setup (usually `F2`, `F10`, `Del`, or `Esc` at boot).
2. Enable **Intel VT-x**, **AMD-V**, **SVM Mode**, or **Virtualization
   Technology** (often under CPU or Advanced settings).
3. Save and exit. On Windows, also run `wsl --install` from an
   administrator PowerShell.

---

## new-gui

**No drones on the map.**
- Is `UPDATE_DRONE=update_drone` in `.env`? If you added it just now, run
  `docker compose up -d` to restart the backends.
- Are the drones somewhere else? Pan to your `CENTER_LOCATION`.
- Check that messages are flowing:
  `mosquitto_sub -h localhost -t update_drone -C 1`.

**A drone shows up grey.** Its id is above 7. new-gui only has seven drone
colours.

**The map is blank.** new-gui downloads map tiles live, so it needs an
Internet connection.

**No C (camera) button on the drone card.** Camera simulation is off. Set
`"simulation": true` in drone-gui-lite's `src/camera.config` and restart new-gui.

---

## Computer vision

**`import torch` segfaults or complains about CUDA.** The GPU build of
PyTorch got installed. Replace it with the CPU build:
```bash
pip uninstall -y torch torchvision
pip install -r cv/requirements.txt
```

**`frame-collection.py` / `person_event_detector.py` receive nothing.** The
drone's camera isn't streaming: click its **C** button in new-gui so it
turns red. Check with:
`mosquitto_sub -h localhost -t 'VIDEO_STREAM/+/frame' -C 1 | head -c 200`.

**No people detected.** Fly lower (15–25 m), place people closer to the
flight path, or lower `--conf`. Look at the annotated images in
`detections/` to see what the model is seeing.

**`yolo26n.pt` keeps downloading again.** `detect-people.py` looks for the
model in the folder you run it from and downloads a fresh copy if it isn't
there. Run it from inside `cv/`, or pass `--model cv/yolo26n.pt`. The first
download needs Internet access to `github.com`.
