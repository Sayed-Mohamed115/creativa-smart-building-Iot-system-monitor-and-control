# Creativa Smart Building — 3D Digital Twin

A single-page, browser-based **3D digital twin** of the Creativa training center (Digital Egypt Creators, Zagazig).
It shows a three-floor building in real time, reads sensor data over **MQTT**, lets you control devices per floor,
and simulates the surrounding city with a day/night cycle and ambient sound.

The interface is in Arabic (RTL). Everything runs client-side: no build step, no backend in this repository.

## Features

- **3D building** loaded from one GLB file per floor, with per-floor visibility and a facade on/off toggle.
- **Live sensors per floor** (temperature, humidity, light, gas/smoke, motion) received over MQTT.
- **Device control**: AC, ventilation, temperature / humidity / gas offsets, and a simulated motion sensor (PIR).
- **Alerts**: high-temperature and gas/smoke dialogs that offer to start the AC or open windows and doors; red pulsing alarm state on the affected floor.
- **Visual feedback**: animated AC airflow particles, warm window glow when the lights are on, green glow on motion, red glow on alarm.
- **Day / night slider** that also publishes the ambient light level (LDR %) to the building controller.
- **Environment**: sky, plaza, university gate, surrounding city, and shuttle buses looping around the building.
- **City sound** (Web Audio + `human.wav`): light, intermittent cars, horns and voices, controlled by the mute button.
- **Walking character**: a 3D person standing in front of the building. Buttons let him enter any floor; that floor's facade is hidden to reveal the inside, and his movement raises a **motion alarm** wired to the floor's motion sensor topic. Move with the keyboard.
- Live clock and outside temperature for Zagazig (Open-Meteo, no API key).

## Quick start

The page loads GLB files with `fetch`, so it must be served over HTTP (opening `index.html` directly from disk will not work).

```bash
git clone https://github.com/<your-user>/creativa-smart-building.git
cd creativa-smart-building
python -m http.server 8000
```

Open <http://localhost:8000>.

### Required assets (not included in the repository)

Place these next to `index.html`:

```
index.html
gate.png            # university gate artwork (transparent PNG)
human.wav           # short voice clip used by the city sound
export/
  Floor_1.glb
  Floor_2.glb
  Floor_3.glb
```

Inside each GLB, any node named `F1_…`, `F2_…`, `F3_…` is treated as **interior**; everything else is the **facade** (this is what the facade toggle hides).
If your GLB files are large, consider [Git LFS](https://git-lfs.com/).

An internet connection is required for the CDN libraries (three.js 0.160, MQTT.js 5.10), the public MQTT broker and the weather request.

## Controls

| Action | Input |
|---|---|
| Orbit / zoom camera | Mouse drag / wheel |
| Walk | `W` `A` `S` `D` or arrow keys (relative to the camera) |
| Run | `Shift` |
| Enter floor 1 / 2 / 3 | Buttons in the character panel, or keys `1` `2` `3` |
| Leave the building | "Exit" button, `Esc` or `0` |
| City sound on / off | Mute button in the top bar |

While the character is inside a floor, that floor's facade is hidden and the floor's motion sensor is set to **active**.
Motion stays active for 4 seconds after the last step and is then cleared, like a real PIR sensor. Leaving the floor clears it immediately.

## MQTT interface

Default broker: `wss://broker.hivemq.com:8884/mqtt` (public, unauthenticated — fine for demos only).

Set the topic prefix (`BASE`) so it matches your ESP32 / Node-RED flow. The default is `creativa-demo`; override it without editing code:

```
http://localhost:8000/?base=my-private-prefix
```

`f1`, `f2`, `f3` are the floor keys.

**Subscribed (from the controller):**

| Topic | Payload (JSON) |
|---|---|
| `BASE/web/<floor>/env` | `temp`, `hum`, `light`, `gas`, `hot`, `lights`, `ac`, `vent`, `pir` |
| `BASE/web/<floor>/security` | `smoke`, `alarm`, `pir` |

Retained messages are ignored so that only live readings are shown.

**Published (to the controller):**

| Topic | Payload |
|---|---|
| `BASE/web/ambient` | Ambient light level, 0–100 (retained) |
| `BASE/web/<floor>/cmd/ac` | `0` / `1` |
| `BASE/web/<floor>/cmd/vent` | `0` / `1` |
| `BASE/web/<floor>/cmd/pir` | `0` / `1` — simulated motion; also driven by the walking character |
| `BASE/web/<floor>/cmd/toff`, `hoff`, `goff` | Temperature, humidity and gas offsets |

On connect, the page resets the AC, ventilation and motion commands and the three offsets to `0` for every floor.

> **Security note:** public brokers let anyone subscribe and publish. Do not commit a real production topic prefix, and use a private broker with authentication for anything beyond demos.

## Project structure

```
.
├── index.html     # the whole application (HTML, CSS, JS modules)
├── export/        # GLB floor models (add your own)
├── gate.png       # gate artwork (add your own)
├── human.wav      # city voice clip (add your own)
├── LICENSE
└── README.md
```

## Tech stack

three.js (WebGL, GLTFLoader, OrbitControls, Sky), MQTT.js, Web Audio API, Open-Meteo.

## License

[MIT](LICENSE)
