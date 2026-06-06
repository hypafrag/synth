# System Overview

synth turns a network of hosts and their I/O devices into one integrated instrument. Hosts
are heterogeneous — desktops, laptops, headless servers — and each may have any audio and
MIDI/HID devices attached. The same software runs on every host and composes those
scattered devices and processing resources into a single system over the LAN.

This document describes the **building blocks and how they compose**, not a fixed topology:
you arrange them to fit whatever hardware you have.

## Building blocks

```mermaid
flowchart TB
  user(["Person · author / performer"])

  subgraph host["A host — desktop, laptop, or headless server"]
    cli["synth-cli<br/>runs on any host"]
    ui["synth-ui<br/>where a display + input devices exist"]
    core[("synth-core<br/>embedded by every instance")]
  end

  subgraph devices["Attached I/O devices · any subset"]
    audio["Audio in / out"]
    ctl["MIDI / HID"]
  end

  lan{{"LAN"}}

  user -->|"author / play"| ui
  cli -. embeds .-> core
  ui -. embeds .-> core
  core <-->|"capture / playback"| audio
  core <-->|"input / control"| ctl
  core <-->|"discover, push pipelines, route signals"| lan
```

- **Host** — any machine on the LAN. Desktops, laptops, and headless servers are all just
  hosts that differ in which devices and front-ends they carry.
- **synth-core** — the engine library; every instance embeds it.
- **synth-cli** — the command-line instance; runs on any host. It also provides a
  server/daemon mode that listens on the LAN and runs pipelines pushed to it.
- **synth-ui** — the visual authoring instance; runs on hosts that have a display and input
  devices.
- **I/O devices** — audio in/out and MIDI/HID, attached to whichever host they are
  physically connected to. A host may have any subset, including none.
- **LAN** — instances discover one another and interconnect: push pipelines between hosts
  and route signals and live input across hosts.

## Example arrangement

One arrangement among many — mix and match to suit your hardware.

```mermaid
flowchart LR
  lan{{"LAN"}}

  subgraph laptop["Laptop · display + input"]
    l1["synth-ui"]
    l2["synth-cli"]
  end
  aif["USB audio interface"]
  kbd["MIDI keyboard"]

  subgraph srv["Headless server · no display"]
    s1["synth-cli"]
  end
  mon["Studio monitors"]

  subgraph desk["Desktop · display + input"]
    d1["synth-ui"]
  end
  mic["Microphone"]

  aif --- laptop
  kbd --- laptop
  mon --- srv
  mic --- desk

  laptop <--> lan
  srv <--> lan
  desk <--> lan
```

Here a laptop authors patches and carries an audio interface and keyboard, a headless
server drives studio monitors, and a desktop contributes a microphone — all composed into
one system over the LAN. Any other combination of hosts, devices, and front-ends is equally
valid.

## Networking scope

v1: instances discover each other on the LAN and push a pipeline from one host to another.
Later: route live signals and user input (MIDI/HID) across hosts.
