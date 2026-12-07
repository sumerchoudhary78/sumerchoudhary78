<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Sumer Jakhar — Rust, agents, and systems. Building tools that take control of the machine." />
</p>

<p align="center">
  <a href="#now-building">Now building</a> &nbsp; / &nbsp;
  <a href="#shipped">Shipped</a> &nbsp; / &nbsp;
  <a href="#status-board">Status board</a> &nbsp; / &nbsp;
  <a href="#how-i-work">How I work</a> &nbsp; / &nbsp;
  <a href="https://github.com/sumerchoudhary78?tab=repositories">All repositories</a>
</p>

I’m **Sumer**, a software developer from India. I write Rust for the layers most people never see: the desktop under your windows, the flight controller under a drone, the protocol an AI agent uses to drive a machine.

My rule for a project: it has to run on real hardware, and its README has to say what it **can’t** do yet.

## Now building

### Hyprlume — a Linux desktop written in Rust

<p align="center">
  <a href="https://github.com/sumerchoudhary78/hyprlume">
    <img src="https://raw.githubusercontent.com/sumerchoudhary78/hyprlume/main/docs/screenshots/dashboard.jpg" width="100%" alt="Hyprlume: a dashboard panel growing out of the top bar over two tiled code windows" />
  </a>
</p>

A complete Wayland desktop: a scrollable-tiling compositor (a niri fork) plus a GPU-rendered shell. Panels grow out of a thin frame around the screen, the whole palette is generated from your wallpaper, and the shell is also the notification server, the wallpaper manager and the launcher (with `>calc`, `>wall` and power commands). No Qt, no QML, no X11.

The latest release started with a real bug hunt. The UI felt laggy, and the cause turned out to be the GUI toolkit capping unfocused windows at 30 fps. Fixing it took animations from **27 fps to a locked 144 fps** (p99 frame time ~7 ms).

`Rust` · `Wayland` · `GPUI / Vulkan` · `D-Bus` · `PipeWire` &nbsp;—&nbsp; [Repository](https://github.com/sumerchoudhary78/hyprlume) · [Website](https://sumerchoudhary78.github.io/hyprlume/) · `yay -S hyprlume`

<table>
<tr>
<td width="50%" valign="top">

### Aerolab — ESP32 drone simulator
**Crash the virtual drone first.**

<a href="https://github.com/sumerchoudhary78/esp32-rust-drone-simulator"><img src="https://raw.githubusercontent.com/sumerchoudhary78/esp32-rust-drone-simulator/main/docs/images/esp32-rust-drone-simulator-flight-deck.png" width="100%" alt="3D quadcopter with live attitude telemetry and motor outputs" /></a>

A 3D quadcopter and electronics simulator for Rust flight-controller firmware. You tune sensor fusion, PID loops, motor mixing and failsafes in the browser, then run the compiled firmware against virtual devices. The bench firmware runs 500 Hz stabilization on an ESP32. It is **not flight-qualified yet**, and the README says so.

`Rust` · `Embedded` · `Simulation`

[Explore the simulator →](https://github.com/sumerchoudhary78/esp32-rust-drone-simulator)

</td>
<td width="50%" valign="top">

### Flow — Android live wallpaper engine
**Does Rust actually save battery?**

<a href="https://github.com/sumerchoudhary78/flow-live-wallpaper"><img src="https://raw.githubusercontent.com/sumerchoudhary78/flow-live-wallpaper/main/docs/screenshot.png" width="100%" alt="Flow particle wallpaper running on an Android device" /></a>

A working live wallpaper: a Kotlin shell, an OpenGL ES 3.0 renderer, and a Rust simulation core behind a zero-copy JNI boundary. It is also a measured answer to the question above. Short version: redrawing when nothing changed costs far more than the language does.

`Kotlin` · `Rust` · `OpenGL ES` · `JNI`

[Read the findings →](https://github.com/sumerchoudhary78/flow-live-wallpaper)

</td>
</tr>
</table>

## Shipped

<table>
<tr>
<td width="33%" valign="top">

### HyprPilot
**Give agents the keys to the desktop.**

A typed Rust client, daemon and CLI for Hyprland, plus an MCP server, with undo, snapshots and input synthesis. Risky capabilities are opt-in and dry-run by default.

`v1.1.0` · `yay -S hyprpilot-mcp`

[Explore →](https://github.com/sumerchoudhary78/HyprPilot)

</td>
<td width="33%" valign="top">

### AgentForge
**Game worlds built for agents.**

A deterministic, headless engine that agents drive entirely through JSON Lines or MCP. They build scenes, play them, diagnose failures and verify replays. It has two working modes, a grid dungeon and 2D rigid-body physics, and it's a foundation, not a full engine.

`Rust` · `Simulation` · `MCP`

[Explore →](https://github.com/sumerchoudhary78/aigameengine)

</td>
<td width="33%" valign="top">

### ADB Watchdog
**Keep wireless debugging within reach.**

An on-device service that keeps Android wireless ADB switched on, using an accessibility service with a secure-settings fallback. Tested on Realme Narzo 50 / ColorOS.

`Kotlin` · `Android`

[Explore →](https://github.com/sumerchoudhary78/adb-watchdog)

</td>
</tr>
</table>

**Smaller utility:** [Tailscale Watchdog](https://github.com/sumerchoudhary78/tailscale-watchdog-android) is a foreground service that reconnects Tailscale when aggressive Android OEMs kill the VPN.

## Status board

Every row below links to something you can check yourself.

| Project | State | Proof |
| :--- | :--- | :--- |
| Hyprlume | Released (v2.0.1), redesign on main | [CI](https://github.com/sumerchoudhary78/hyprlume/actions) · [Releases](https://github.com/sumerchoudhary78/hyprlume/releases) · [AUR](https://aur.archlinux.org/packages/hyprlume) |
| HyprPilot | Stable (v1.x) | [Releases](https://github.com/sumerchoudhary78/HyprPilot/releases) · [AUR](https://aur.archlinux.org/packages/hyprpilot-mcp) |
| Aerolab | Simulator works; hardware bench pending | [CI](https://github.com/sumerchoudhary78/esp32-rust-drone-simulator/actions) · [Roadmap](https://github.com/sumerchoudhary78/esp32-rust-drone-simulator/blob/main/ROADMAP.md) |
| AgentForge | Two working modes, protocol versioned | [What works](https://github.com/sumerchoudhary78/aigameengine#what-works) |
| Flow | Runs on-device, measured | [Findings](https://github.com/sumerchoudhary78/flow-live-wallpaper) |
| ADB Watchdog | Released, one tested device | [Releases](https://github.com/sumerchoudhary78/adb-watchdog/releases) |

## How I work

- **Measure before fixing.** A frame-time benchmark found Hyprlume's lag; a guess would have blamed the blur.
- **Simulate before touching hardware.** Aerolab exists so a PID bug crashes a virtual drone, not a real one.
- **Design for agents as users.** HyprPilot and AgentForge give agents typed protocols, dry runs and replays instead of screen-scraping.
- **Write the limits down.** "Not flight-qualified", "foundations, not a general-purpose engine": a README that admits its gaps is one you can trust.

## Toolkit

| Where I work | What I reach for |
| :--- | :--- |
| Systems & desktop | Rust · Wayland · GPUI · Vulkan · D-Bus · PipeWire |
| Embedded | Rust on ESP32 · sensor fusion · PID control |
| Agent tooling | Rust · MCP · JSON-RPC · TypeScript · Python |
| Android | Kotlin · OpenGL ES · JNI · ADB |
| Data & daily tools | PostgreSQL · SQLite · Git · Arch Linux · Neovim |

<details>
<summary><strong>Forks & experiments</strong>: upstream projects I build on or tinker with</summary>

- [hyprlume-comp](https://github.com/sumerchoudhary78/hyprlume-comp) — Hyprlume’s compositor, a fork of [niri](https://github.com/niri-wm/niri).
- [shell_maintenance](https://github.com/sumerchoudhary78/shell_maintenance) — my customizations to the Caelestia / Quickshell desktop shell.
- [openclaw](https://github.com/sumerchoudhary78/openclaw) — a fork of the cross-platform personal AI assistant.
- [moli](https://github.com/sumerchoudhary78/moli) — a fork of a Rust headless browser for AI agents.

These are forks; credit for the original projects belongs to their upstream authors.

</details>

---

<p align="center">
  <strong>Found a bug, or have a hardware edge case?</strong><br />
  Open an issue in the relevant repository. A concrete repro beats a long description.
</p>

<p align="center"><sub>Measure it. Ship it. Rice responsibly.</sub></p>
