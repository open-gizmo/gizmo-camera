<div align="center">

# 📷 Gizmo Camera

### A Wi-Fi snapshot camera for the ESP32-CAM

Gizmo Camera is a two-part project that turns an AI Thinker ESP32-CAM into a small Wi-Fi camera that people and AI agents can look through: ESP32 firmware that takes JPEG snapshots on request and is an MCP server, and a Nuxt 4 web app, built into the firmware, to set it up and take photos from your phone.

<p>
  <a href="https://opengizmo.dev/projects/gizmo-camera"><img alt="The Gizmo Camera in its white and orange printed enclosure on its ball-joint stand, and pulled apart into the shell, the ESP32-CAM on its MB board, the back plate, four M3 screws and the stand" src="docs/enclosure-render.webp" width="800"></a>
</p>

<p>
  <a href="https://github.com/open-gizmo/gizmo-camera"><img alt="GitHub Repo" src="https://img.shields.io/badge/github-open--gizmo%2Fgizmo--camera-111111?logo=github"></a>
  <img alt="ESP32" src="https://img.shields.io/badge/esp32-ESP32-E7352C?logo=espressif&logoColor=white">
  <img alt="PlatformIO" src="https://img.shields.io/badge/platformio-PlatformIO-FF6B35?logo=platformio&logoColor=white">
  <img alt="Nuxt 4" src="https://img.shields.io/badge/nuxt-4-00DC82?logo=nuxt&logoColor=white">
  <img alt="License MIT" src="https://img.shields.io/badge/license-MIT-2563EB">
</p>

<p>
  📡 Wi-Fi setup from the phone • 📸 JPEG snapshots up to 1600 × 1200 • 🔦 Flash LED • 🤖 MCP server for AI agents • 🌐 Simple HTTP API • 🌍 EN/IT UI
</p>

<p>
	<a href="#enclosure"><strong>Enclosure</strong></a> •
	<a href="#overview"><strong>Overview</strong></a> •
	<a href="#images"><strong>Images</strong></a> •
	<a href="#features"><strong>Features</strong></a> •
	<a href="#architecture"><strong>Architecture</strong></a> •
	<a href="#quick-start"><strong>Quick Start</strong></a> •
	<a href="#hardware"><strong>Hardware</strong></a> •
	<a href="#firmware-overview"><strong>Firmware Overview</strong></a> •
	<a href="#configuration"><strong>Configuration</strong></a> •
	<a href="#troubleshooting"><strong>Troubleshooting</strong></a> •
	<a href="#license"><strong>License</strong></a>
</p>

</div>

<a id="enclosure"></a>
## 📐 Enclosure

<div align="center">
	<img src="docs/enclosure-blueprint.webp" alt="A blueprint of the Gizmo Camera enclosure, with a callout for each detail" width="800">
	<p>
		<sub>The two-color printed enclosure: a white shell with the lens and flash windows, an orange back plate closed by four M3 screws, and a ball-joint stand that tilts and pans</sub>
	</p>
</div>

<a id="overview"></a>
## 📘 Overview

Gizmo Camera gives a cheap ESP32-CAM module a proper job: a camera on your network that answers every request with a fresh photo. Point it at a 3D printer, a plant, a door or a parking spot, and anything that can make an HTTP request (a browser, a script, a home automation server) can see what it sees. AI agents get it as an MCP server: they connect to it and call `take_snapshot` to look through it.

You flash it from the browser, join its setup hotspot from your phone, pick your Wi-Fi network, and it's ready. No IDE, no credentials in the code. The web app built into the firmware lets you take snapshots, choose their resolution and quality, turn on the flash, and save the photos.

Under the hood, every snapshot is a plain `GET /api/capture` request that returns a JPEG, so the same camera works just as well from a script as from the web app. For agents, the camera explains itself: its root page answers in Markdown to clients that ask for it, and `/llms.txt` has the same guide.

<a id="images"></a>
## 🖼️ Images

### Screenshots

<div align="center">
	<table>
		<tr>
			<td align="center" valign="top">
				<img src="docs/screenshot-camera.png" alt="Camera screen" width="180">
			</td>
			<td align="center" valign="top">
				<img src="docs/screenshot-snapshot.png" alt="Snapshot screen" width="180">
			</td>
			<td align="center" valign="top">
				<img src="docs/screenshot-wifi.png" alt="Wi-Fi setup screen" width="180">
			</td>
		</tr>
	</table>
	<p>
		<sub>Camera, snapshot, and Wi-Fi setup screens (the web app's development server, with a test card instead of a photo)</sub>
	</p>
</div>


<a id="features"></a>
## ✨ Features

- JPEG snapshots on request, from 160 × 120 up to the sensor's largest resolution (1600 × 1200 on the OV2640).
- Adjustable JPEG quality, and the on-board flash LED for dark scenes.
- ESP32 firmware with Wi-Fi setup, an embedded HTTP server, and the web app built in.
- A small HTTP API (`/api/camera`, `/api/capture`) that scripts and other devices can call directly.
- An MCP server at `/mcp` for AI agents (Claude Code and other MCP clients), with `take_snapshot` returning the photo as an image the agent can look at, and a Markdown guide for agents at `/llms.txt`.
- Nuxt 4 interface to take snapshots, choose their options, and save the photos.
- `@brumaombra/ui-vintage` UI system shared across layout, forms, dialogs, and overlays.
- English and Italian localization.
- Captive-portal setup flow in AP mode and `gizmo-camera.local` hostname access after joining Wi-Fi. The API only answers the dashboard's own page and direct requests (scripts, `curl`), under the camera's own name or address, and through the setup hotspot only the Wi-Fi setup.
- Flashable from the browser on [opengizmo.dev](https://opengizmo.dev/projects/gizmo-camera), with versioned releases.

<a id="architecture"></a>
## 🏗️ Architecture

Gizmo Camera is built around three cooperating parts:

- 🔌 **ESP32 firmware** handles the camera, Wi-Fi, and the embedded HTTP server.
- 📷 **OV2640 camera and flash LED**, both on the ESP32-CAM board, take the snapshots.
- 🌐 **Nuxt web app** provides the browser-based setup and camera interface with theme, language, and shared UI-system support.

### 🔄 Data Flow

1. The web app (or any HTTP client) asks the ESP32 for a snapshot with `GET /api/capture`, with its resolution, quality and flash. An AI agent asks the same through the MCP server, by calling `take_snapshot`.
2. The firmware applies the options to the sensor, turns on the flash if asked, and takes a fresh frame.
3. The JPEG is streamed straight from the camera's frame buffer to the client, with its resolution and capture time in the response headers. For an agent, it is streamed as base64 inside the MCP result, still without a copy of the photo.

<a id="quick-start"></a>
## 🚀 Quick Start

### 🚀 Easy, no-code option

Use this path if you just want to flash the prebuilt firmware from the website. You do not need VS Code, PlatformIO, or a local build step.

1. **Plug the ESP32-CAM into its ESP32-CAM-MB USB board, and connect it to an available USB port on your PC.**

	The MB board is the small USB adapter the ESP32-CAM sits on: the ESP32-CAM has no USB port of its own.

2. **Open the [Gizmo Camera](https://opengizmo.dev/projects/gizmo-camera) project page.**

3. **Scroll down until you reach the firmware flashing card.**

4. **Press the "Flash firmware" button in the card to start the upload.**

	If the flasher can't connect, hold the **IO0** button of the MB board, press and release **RST**, then release **IO0** and try again: this puts the ESP32 in flashing mode by hand. In the 3D-printed enclosure, press them with a paperclip through the pinholes in its long sides, one on each side.

5. **Wait until the flashing process completes, then press RST on the MB board.**

6. **Join the `Gizmo-Camera` Wi-Fi network with your phone, and pick your Wi-Fi in the page that opens.**

7. **Enjoy your Gizmo Camera at [gizmo-camera.local](http://gizmo-camera.local)!**

### 🛠️ More technical option

If you want to build and flash everything yourself, follow this path:

1. **Install Visual Studio Code and PlatformIO.**

	Open the repository in VS Code, then install the PlatformIO extension so you can build and upload the firmware from the editor. The firmware project lives in `microcontroller/`, and PlatformIO uses the settings defined in `microcontroller/platformio.ini`.

2. **Build the app UI first.**

	The web app lives in `webapp/` and needs Node.js 24.21 or newer. From that folder, install the exact dependencies of the lockfile and build the embedded UI bundle:

	```bash
	npm ci
	npm run build:embedded
	```

	This runs the Nuxt static build, then the `gizmo-embed` tool from [gizmo-common](https://github.com/open-gizmo/gizmo-common) turns it into gzipped C++ assets for the firmware. Re-run it any time you change the web UI, translated labels, or embedded pages. [docs/embedded-webui.md](docs/embedded-webui.md) explains the whole pipeline and the files it writes.

3. **Build the microcontroller code.**

	Open `microcontroller/` in PlatformIO and run the firmware build. From the CLI, the equivalent command is:

	```bash
	pio run
	```

	This compiles the firmware for the ESP32-CAM together with the current web UI assets and the libraries declared in `platformio.ini`.

4. **Upload the firmware to the ESP32.**

	After a successful build, upload the firmware to the board from the PlatformIO toolbar or with:

	```bash
	pio run --target upload
	```

	Make sure the ESP32-CAM is on its MB board and connected over USB before uploading. If the board does not start correctly after flashing, open the serial monitor to check boot logs:

	```bash
	pio device monitor
	```

	The released firmware keeps the serial log off. To see it, flash the `debug` build profile (see [Build profiles](#build-profiles)):

	```bash
	pio run -e debug --target upload
	pio device monitor
	```

<a id="hardware"></a>
## 🔌 Hardware

### Board

The firmware targets the **AI Thinker ESP32-CAM** (PlatformIO board `esp32cam`): an ESP32 with 4 MB of PSRAM, an OV2640 camera, and a white flash LED, flashed through the **ESP32-CAM-MB** USB board it plugs into.

The PSRAM holds the camera's frame buffer, so the firmware needs a module that has it (every AI Thinker ESP32-CAM does).

### Pinout

Everything is wired on the board: there is nothing to connect besides the camera's ribbon cable and the MB board.

| Function | GPIO |
| --- | --- |
| Camera clock (XCLK) | `0` |
| Camera SCCB (SDA, SCL) | `26`, `27` |
| Camera data (D0 to D7) | `5`, `18`, `19`, `21`, `36`, `39`, `34`, `35` |
| Camera VSYNC, HREF, PCLK | `25`, `23`, `22` |
| Camera power down | `32` |
| Flash LED | `4` |

GPIO0 is both the camera clock and the BOOT strapping pin, so the firmware never reads it as a button: the ESP32-CAM has no BOOT-button factory reset like the other OpenGizmo devices. Forget the Wi-Fi from the web app instead, or move the camera out of range of its saved network, and it opens its setup hotspot again.

### Camera

- Sensor: `OV2640` (2 MP), on the ribbon connector of the board
- Largest resolution: `UXGA` (1600 × 1200)
- Flash: the white LED next to the camera, on GPIO4

<a id="firmware-overview"></a>
## 🔍 Firmware Overview

### ⚙️ General

The firmware is responsible for the runtime behavior of the physical camera.

- Starts the OV2640 with its frame buffer in PSRAM, and keeps running without it, so the web app can say what's wrong.
- Connects the ESP32 to Wi-Fi.
- Hosts the embedded HTTP server and the camera API.
- Takes snapshots on request and streams them straight from the frame buffer, without copying them.
- Serves the embedded web UI assets.
- Keeps AP setup available during onboarding and exposes `gizmo-camera.local` on supported networks after joining Wi-Fi.

### 🧩 Firmware Layers

The firmware is split into focused modules under `microcontroller/src/`:

- 📷 `camera/` starts the sensor and takes snapshots (`camera.*`), with the resolutions and the reading of the request options kept hardware-free in `capture_options.*`. The pins are in `camera_pins.h`.
- ⚙️ `config/` holds the project name and the shared web server.
- 🤖 `mcp/` is the MCP server (`mcp_protocol.*`) and the base64 encoder that streams the photo into its results (`base64_stream.*`), both hardware-free.
- 📖 `guide/` writes the Markdown guide for AI agents (`agent_guide.*`), hardware-free.
- 🌐 `server/` exposes the embedded HTTP routes (`/api/camera`, `/api/capture`, `/mcp`, `/llms.txt`, and the web app).
- 🧾 `serial/` turns on the serial log in the debug build.
- 🔌 `wifi/` gives the camera's names to the shared Wi-Fi setup.

### 🧪 Tests

The hardware-free logic (the resolutions and the options of a snapshot request, the MCP server, the base64 streaming and the guide for agents) is tested on your computer, no board needed:

```bash
cd microcontroller
pio test -e native
```

The tests live in [microcontroller/test/](microcontroller/test/). They also run in the release workflow before the firmware is built.

The web app has its own tests (its pages, the mock device API and the translations), with Vitest:

```bash
cd webapp
npm test
```

They live in [webapp/tests/](webapp/tests/), and [webapp/tests/README.md](webapp/tests/README.md) explains how they are built.

Logging, the web API helpers, the device API and the whole Wi-Fi setup (connection, setup hotspot, captive portal, and the `/api/networks`, `/api/connect` and `/api/check-connection` endpoints) come from the shared [gizmo-common](https://github.com/open-gizmo/gizmo-common) library, which has its own tests.

### 🌐 Web App Overview

The Nuxt app provides the browser-based setup and camera interface.

- Lets users configure Wi-Fi and take snapshots.
- Shows the MCP address of the camera and the command to add it to Claude Code, and links to the guide for agents.
- Offers the resolutions the sensor can take, a few quality presets, and the flash.
- Shows the last snapshot with its resolution, size and capture time, and saves it as a JPEG file.
- Supports English and Italian localization.
- Uses the `@brumaombra/ui-vintage` package for the shared design system.
- Includes library-managed busy and message flows for snapshots and errors.
- Keeps device API helpers and camera state in `webapp/app/composables/`.
- Uses static generation for the embedded web UI bundle that is packaged into firmware assets.
- During development (`npm run dev`), a mock device in `webapp/server/` answers like the firmware, with a test card in place of the photo. It includes the MCP server, so you can work on agents without the board (see [MCP server for AI agents](#mcp-server-for-ai-agents)).

#### 🎨 UI System

The web app splits UI responsibilities between the shared packages and the app itself.

- `@brumaombra/ui-vintage` provides the reusable UI system.
- The gizmo-common web layer provides the dashboard layout, the Wi-Fi pages, the device card, and the mock device for the Wi-Fi and device routes.
- `webapp/app/pages/camera.vue` is the camera page, `webapp/app/pages/device.vue` holds the device card, and `webapp/app/app.config.ts` sets the name, logo and navigation for the layer.
- `webapp/app/assets/css/main.css` imports the shared library and layer stylesheets.
- `webapp/app/composables/useCamera.js` and `webapp/app/composables/stores/useGlobalStore.js` keep the camera details, the snapshot options and the last snapshot local to the app.

<a id="configuration"></a>
## ⚙️ Configuration

### Build profiles

[platformio.ini](microcontroller/platformio.ini) has the same three profiles as every OpenGizmo firmware:

- `release`, the default: the firmware the release workflow builds and the website flashes, with the serial log off.
- `debug`: the same firmware with the serial log on, and the ESP32 core's own messages. Flash it with `pio run -e debug --target upload`, then open `pio device monitor`.
- `native`: the tests of the hardware-free logic, on your computer (`pio test -e native`).

Nothing needs a secrets file: the Wi-Fi is set from the phone and saved on the board.

### Camera API

The camera answers on `http://gizmo-camera.local` (or its IP address) on your network:

| Request | Response |
| --- | --- |
| `GET /api/capture` | JPEG at the sensor's largest resolution |
| `GET /api/capture?resolution=SVGA` | JPEG at another resolution: `QQVGA`, `QVGA`, `CIF`, `VGA`, `SVGA`, `XGA`, `HD`, `SXGA`, `UXGA` on the OV2640 |
| `GET /api/capture?quality=12` | JPEG quality from 4 to 63, where lower numbers mean better quality. The default is 10. |
| `GET /api/capture?flash=1` | Turns on the flash LED for the shot |
| `GET /api/camera` | JSON with the sensor, its resolutions, the quality range, and whether it has a flash |
| `GET /api/device` | JSON with the firmware version, uptime, memory, network and signal (from gizmo-common) |

You can combine the options, for example `/api/capture?resolution=XGA&quality=12&flash=1`. Each snapshot comes with the `X-Resolution` and `X-Capture-Time-Ms` headers, and is never cached.

```sh
curl -o photo.jpg "http://gizmo-camera.local/api/capture?resolution=SVGA"
```

The camera takes one snapshot at a time: a request that arrives while another is being taken or sent gets `503` with the `camera_busy` error. Errors are JSON, in the format of every OpenGizmo device: `{ "errorId": "invalid_quality", "errorMessage": "...", "data": null }`.

### MCP server for AI agents

The camera is a [Model Context Protocol](https://modelcontextprotocol.io) server, with the Streamable HTTP transport at `http://gizmo-camera.local/mcp`. Add it to Claude Code with:

```sh
claude mcp add --transport http gizmo-camera http://gizmo-camera.local/mcp
```

Use the camera's IP address instead of `gizmo-camera.local` if your computer doesn't resolve mDNS names. The camera page of the web app shows the exact address and command.

No board at hand? The web app's development server has the same MCP server, with a PNG test card (color bars and a marker that moves with the clock) instead of the photo. Start it with `npm run dev` in `webapp/`, then add it with `claude mcp add --transport http gizmo-camera-dev http://localhost:3000/mcp`.

| Tool | What it does |
| --- | --- |
| `take_snapshot` | Takes a new photo and returns it as an image, with a line of details (size, capture time). Optional arguments: `resolution` (`SVGA` by default for agents), `quality` (4 to 63) and `flash` (`true` or `false`). |
| `get_camera_info` | The sensor, its resolutions, the quality range and the flash, as structured content and as JSON text. |

- The server speaks the current 2026-07-28 revision of MCP (stateless, with the version in each request) and the earlier ones that open with `initialize` (2025-11-25, 2025-06-18, 2025-03-26), which most clients still use.
- Every answer is plain JSON: no event streams and no sessions, so `GET` and `DELETE` on `/mcp` answer `405`.
- Wrong argument values (an unknown resolution, a quality out of range) come back as tool errors the agent can read and fix.
- The photo travels as base64 inside the JSON result, as MCP requires, so it is about a third bigger on the wire than the JPEG. That costs a little Wi-Fi time, not tokens: a model is charged for the image's pixels. The bigger lever is the resolution, which is why agents get SVGA by default.
- Like the rest of the API, the MCP server only answers on the camera's own name or address, refuses other websites (`Origin`), and has no authentication: anyone on your network can use it. Don't expose it to the internet.

### Guide for AI agents

The camera describes itself in Markdown for agents that read before they connect: how to use the MCP server, the plain HTTP API, and tips, with the address the agent used already filled in. It is served at `/llms.txt`, at `/` to clients whose `Accept` header asks for `text/markdown` before `text/html` (browsers still get the web app), and every page of the web app links to it with `<link rel="alternate" type="text/markdown">`.

### Firmware Defaults

Each snapshot starts from these defaults, unless its request says otherwise:

- the sensor's largest resolution (`UXGA` on the OV2640)
- JPEG quality 10
- flash off

### Runtime Flow

The device is configured through its embedded web UI and local network flow.

1. The ESP32-CAM starts in access point mode on first boot, as the `Gizmo-Camera` network.
2. The web app lets you pick the Wi-Fi network and enter its password from your phone.
3. The firmware saves the network and reuses it after reboot.
4. The camera can then be reached on the local network using `gizmo-camera.local` on supported setups.

### Key Files

- `microcontroller/src/camera/camera.cpp` for the sensor setup and the snapshots.
- `microcontroller/src/camera/capture_options.h` for the resolutions and the quality range.
- `microcontroller/src/server/endpoints/` for the camera API, the MCP endpoint and the guide for agents.
- `microcontroller/src/mcp/mcp_protocol.cpp` for the MCP server: its versions, tools and errors.
- `microcontroller/src/guide/agent_guide.cpp` for the Markdown guide for agents.
- `webapp/app/composables/useDeviceApi.js` for browser-to-device communication.

### Releasing a new version

Versions follow [semantic versioning](https://semver.org) (`vMAJOR.MINOR.PATCH`), in the `VERSION` file: a bug fix bumps the patch (1.0.1), a new feature that keeps the saved settings bumps the minor (1.1.0), and a change that resets the settings or needs new wiring bumps the major (2.0.0).

1. On a branch made from `develop`, set the new version in `VERSION` and in `webapp/package.json` (`npm version X.Y.Z --no-git-tag-version` in `webapp/` updates its lockfile too), and move the notes under **Unreleased** in [CHANGELOG.md](CHANGELOG.md) under a `## vX.Y.Z - YYYY-MM-DD` heading, then merge it into `develop` with a pull request.
2. Bring `main` up to `develop`.
3. Run the **Build & Release 📦** workflow by hand (Actions > Build & Release > Run workflow, on `main`). It checks the version is new and matches the web app, runs the tests, builds the web app and the firmware (which reports its version in `/api/device`), and creates the GitHub Release `vX.Y.Z` with the four flash parts and the notes of `CHANGELOG.md` (it stops before building anything when the version has no notes, or notes are left under Unreleased).
4. The same parts go to Cloudflare R2, with a `manifest.json` that lists each part and its flash address. The flash button on [opengizmo.dev](https://opengizmo.dev/projects/gizmo-camera) reads that manifest, so it always installs the latest release, and keeps the saved settings. The CDN caches the manifest for 60 seconds only, so the website offers a new release within a minute, with no purge. Every released version of `CHANGELOG.md` goes with the parts as `releases.json`, which the website finds through the manifest when it is built, for its [What's new](https://opengizmo.dev/whats-new) page and the notes by the flash button: they show the new release after the next website deploy.
5. A second job builds the datasheet of the release from its data in gizmo-docs, the private hardware repository (its `main` branch), with the pins checked against this firmware, and uploads the PDF to R2 next to the parts, for the datasheet card of the website. When only the datasheet changed in gizmo-docs, run the workflow with **Only build and upload the datasheet** checked: it rebuilds the datasheet of the latest release, and releases nothing.

The workflow only runs on `main`, and needs these secrets, on the repository or on the open-gizmo organization: `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` (an R2 API token limited to the bucket) and `R2_BUCKET`. It checks them first, and stops before releasing anything when one is missing. The datasheet job also needs `GIZMO_DOCS_DEPLOY_KEY`: the private key of a read-only deploy key of gizmo-docs.

<a id="troubleshooting"></a>
## 🧰 Troubleshooting

- The flasher can't connect to the board: check that the ESP32-CAM sits fully in its MB board, try another USB cable (some only charge), and use the IO0 and RST buttons to enter flashing mode by hand (see [Quick Start](#quick-start)).
- The web app says "Camera not found": the sensor didn't start. Power the board off, check that the camera's ribbon cable is fully inserted and its latch closed, then power it on again.
- The board restarts when the flash fires or during Wi-Fi setup: the ESP32-CAM draws current peaks a weak USB port or a thin cable can't supply (a brownout). Use a powered USB port or a good 5 V supply.
- The web UI does not open after joining Wi-Fi: make sure your phone or computer is on the same network as the camera and try the `gizmo-camera.local` hostname if your router supports mDNS, or the IP address shown by your router.
- Snapshots are slow at full resolution: a 1600 × 1200 JPEG is a few hundred KB over Wi-Fi. Pick a smaller resolution or a lower quality when you don't need every detail.
- A request answers `camera_busy`: another snapshot was being taken or sent at the same moment. Try again once it's done.
- A request answers `capture_failed` after about 4 seconds: the sensor gave no photo. Try again, or with a higher `quality` number (a very detailed scene at the best quality can be too big for the frame buffer). If it keeps failing, check the ribbon cable of the camera and restart the board.
- An AI agent can't connect to the MCP server: check that the computer running the agent is on the same network as the camera, and use the camera's IP address in the MCP URL if `gizmo-camera.local` doesn't resolve there. Agents in the cloud (for example connectors added on claude.ai) can't reach a camera on your home network.
- The AP setup flow never appears: power-cycle the device and check the firmware logs (the `debug` build profile) for Wi-Fi connection errors.

<a id="license"></a>
## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

<p align="center">
	<img src="https://raw.githubusercontent.com/open-gizmo/.github/main/profile/images/open-gizmo-logo-with-text.min.png" alt="OpenGizmo" width="200">
	<br/>
	<strong>Real projects. Real hardware. Real fun.</strong>
	<br/>
	<sub>A small corner of the internet for ESP32 builds that are useful, remixable, and actually fun to use.</sub>
</p>