OBS-cli is a command-line tool designed as a remote control for OBS Studio, but it does not provide full support for all functionalities of OBS Studio. Its capabilities are limited to a subset of features exposed through the obs-websocket plugin, such as controlling streaming, recording, scenes, basic scene items (e.g., visibility toggling and centering), labels, mute toggling for sources, studio mode, profiles, replay buffer, and virtual camera. It lacks support for more advanced OBS features like audio mixing, filter management, or detailed property editing of scene items beyond the basics.

### How to Use It
To use obs-cli, you'll first need to set up OBS Studio with the required plugin, then install and run obs-cli commands.

#### Prerequisites and Setup
- Install the [obs-websocket plugin](https://obsproject.com/kb/obs-websocket-guide) in your OBS Studio instance (version 4.x or 5.x is supported). This plugin enables remote control over WebSocket.
- Configure the plugin in OBS: Go to Tools > WebSocket Server Settings, enable it, set a port (default 4455), and optionally a password for authentication.
- OBS Studio must be running for obs-cli to connect and control it.

#### Installation
- **Pre-built binaries**: Download from the [releases page](https://github.com/muesli/obs-cli/releases) for Linux (including ARM), Debian/RPM packages, or other platforms. For Arch Linux, use `yay -S obs-cli` via AUR.
- **Build from source**: Requires Go 1.12+. Run `go install github.com/muesli/obs-cli@latest`.

#### Basic Usage
obs-cli connects to OBS via WebSocket (default: localhost:4455). Use flags like `--host <ip>`, `--port <port>`, or `--password <pass>` for custom setups (e.g., remote control).

Examples of common commands:
- Streaming: `obs-cli stream start` (starts streaming), `obs-cli stream status` (checks status), `obs-cli stream toggle` (toggles on/off).
- Recording: `obs-cli recording start` (starts), `obs-cli recording pause enable` (pauses), `obs-cli recording status` (checks status).
- Scenes: `obs-cli scene list` (lists scenes), `obs-cli scene current` (gets current scene), `obs-cli scene switch <scene-name>` (switches to a scene).
- Scene items: `obs-cli sceneitem list <scene-name>` (lists items in a scene), `obs-cli sceneitem show <scene-name> <item-name>` (shows an item), `obs-cli sceneitem center <scene-name> <item-name>` (centers horizontally).
- Labels: `obs-cli label text <label-name> "New Text"` (sets text), `obs-cli label countdown <label-name> 300` (starts a 5-minute countdown).
- Sources: `obs-cli source list` (lists special sources), `obs-cli source togglemute <source-name>` (toggles mute).
- Studio mode: `obs-cli studiomode enable` (enables), `obs-cli studiomode transition` (transitions preview to program).
- Profiles: `obs-cli profile list` (lists), `obs-cli profile set <profile-name>` (switches).
- Replay buffer: `obs-cli replaybuffer start` (starts), `obs-cli replaybuffer save` (saves).
- Virtual camera: `obs-cli virtualcam start` (starts), `obs-cli virtualcam status` (checks).

Run `obs-cli --help` or `obs-cli <command> --help` for more details on subcommands.

Yes, you need to install both obs-cli and OBS Studio. obs-cli acts solely as a client to remotely control an existing OBS Studio instance via the obs-websocket plugin; it doesn't include or replace OBS Studio itself.