# 1. Install and Verify

By the end of this guide you will have a simulated drone running in Docker
and a health check confirming that commands reach it and telemetry comes
back.

**Time:** 20–30 minutes, most of it spent on a one-time ~3.7 GB download.

**You need:**

- A reliable Internet connection
- Administrator rights on your computer
- Hardware virtualization (Intel VT-x / AMD-V) enabled. It is on by default
  on most machines; see [Troubleshooting](troubleshooting.md#virtualization-disabled-in-biosuefi)
  if Docker complains.
- About 8 GB of free disk space

---

## Step 1: Install the prerequisites

- **Git**
- **Python 3.12 or later.** Check with `python3 --version`.
- **Docker**

### Platform notes

**Windows:** use WSL2 and do *everything* from a WSL2 (Ubuntu) terminal.
PowerShell and Command Prompt are not supported. If WSL2 isn't installed,
run `wsl --install` from an administrator PowerShell, reboot, then open
"Ubuntu" from the Start menu. Install Docker Desktop with the WSL2 backend
enabled, or install Docker Engine inside WSL2.

WSL2 manages its own memory and CPU. The defaults (half your RAM, all CPU
cores) are plenty, so Docker Desktop's resource sliders don't apply. If you
ever need to change them, edit `%UserProfile%\.wslconfig` and run
`wsl --shutdown`.

**Linux:** install Docker Engine and the Compose plugin
(`docker compose version` should work). Add yourself to the `docker` group
so you don't need `sudo`: `sudo usermod -aG docker $USER`, then log out and
back in.

**macOS (Intel or Apple Silicon):** install Docker Desktop, then open
**Settings → Resources**:

- Raise **CPU** and **memory** above the defaults; the defaults are often
  too low for the simulator.
- Under **Advanced**, make sure the **disk usage limit** is well above 8 GB.
  This limits Docker's own virtual machine, separately from your Mac's free
  space.

**Apple Silicon only:** the simulator image is `linux/amd64`, so Docker has
to emulate it with Rosetta, which is off by default. In
**Docker Desktop → Settings → General**:

1. Set **Virtual Machine Manager** to **Apple Virtualization framework**.
   The Rosetta option only appears under this setting.
2. Check **"Use Rosetta for x86_64/amd64 emulation on Apple Silicon"**.

Click **Apply & Restart**.

---

## Step 2: Get the repository

```bash
cd ~
git clone https://github.com/DroneCoLab/drone-sim-lite.git
cd drone-sim-lite
```

(With an SSH key: `git clone git@github.com:DroneCoLab/drone-sim-lite.git`.)

On Windows, clone inside the WSL2 filesystem (your Linux home, `~`), not
under `/mnt/c/...`. Docker and Python are much slower across that boundary.

Run **every command in these guides from this folder** unless a step says
otherwise.

---

## Step 3: Create a Python virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r client/requirements.txt
```

Every new terminal you open needs `source .venv/bin/activate` again before
running any Python script here. Your prompt shows `(.venv)` when it's active.

---

## Step 4: Create your configuration

```bash
cp .env.single .env
```

`.env` holds your local settings: which simulator image to use, how many
drones to start, and where. Two templates are provided:

| Template | Drones | Use it for |
|----------|--------|------------|
| `.env.single` | 1 | Guides 1–3 (start here) |
| `.env.multi` | 3 | Guide 4, [Multiple drones](04-multiple-drones.md) |

`.env.example` documents every setting, if you want to build your own.

---

## Step 5: Generate the fleet and start the simulator

`docker-compose.yml` only defines the MQTT broker. The drones themselves are
written into `docker-compose.override.yml` by a script that reads `.env`:

```bash
python scripts/generate_fleet.py
```

With the default settings this produces one drone at Notre Dame Stadium. Run
the script again whenever you change `NUM_DRONES` or `CENTER_LOCATION` in
`.env` (see [guide 4](04-multiple-drones.md)). It only writes the file; it
doesn't start anything.

Download the images:

```bash
docker compose pull
```

> The simulator image is about 3.7 GB, so the first pull can take several
> minutes. Let it finish; it hasn't hung. After this the image is cached.

Start everything in the background:

```bash
docker compose up -d
docker compose ps
```

The first `up` also builds the small backend image. You should see three
containers running: `mosquitto`, `sitl_1`, and `drone_backend_1`.

---

## Step 6: Run the health check

```bash
python scripts/verify_setup.py
```

It checks that Docker is running, the fleet file exists, the broker is
reachable, telemetry is flowing, and that an `arm` command reaches the
simulator. Success ends with:

```text
PASS: environment is fully working (12s).
```

If it fails, it prints what went wrong and how to fix it.

> **Failed right after startup?** That's usually normal. ArduCopter refuses
> to arm until its GPS/EKF checks settle, which takes 30–60 seconds after a
> cold start. Wait a minute and run it again. If it still fails,
> `docker compose logs sitl_1` shows the specific `PreArm:` message.

---

## Step 7: Shut down when you're finished

```bash
docker compose down
```

This stops and removes the containers. Your `.env` and downloaded images
stay, so next time just run:

```bash
docker compose up -d
```

(The `pull`, and the `generate_fleet.py` step unless you changed `.env`, are
one-time only.)

---

**Next:** [2. First flight](02-first-flight.md)
