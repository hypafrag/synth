# System Overview

Containers, external actors, hardware, and the LAN. See `CLAUDE.md` for decisions.

```mermaid
flowchart LR
  author([Author])
  performer([Performer])

  subgraph WS[Authoring workstation]
    ui[UI Authoring Tool<br/>synth-ui]
    uicore[(Core Library<br/>synth-core)]
    ui -. embeds .-> uicore
  end

  subgraph TERM[Terminal / scripts]
    cli[CLI App<br/>synth-cli]
    clicore[(Core Library<br/>synth-core)]
    cli -. embeds .-> clicore
  end

  subgraph REMOTE[Remote headless host]
    headless[Headless Runtime]
    remotecore[(Core Library<br/>synth-core)]
    headless -. embeds .-> remotecore
  end

  lan{{Local network &#40;LAN&#41;}}

  subgraph HW[Hardware]
    spk[Audio out<br/>speakers]
    mic[Audio in<br/>mic / line]
    midi[MIDI / HID<br/>devices]
    disp[Display<br/>visualizers]
  end

  author -->|compose pipeline<br/>drag &amp; drop, wire ports| ui
  performer -->|play / control| midi

  ui -->|discover instances<br/>push pipeline &#40;ip:port&#41;| lan
  cli -->|discover / push| lan
  lan -->|receive pipeline<br/>&#40;future: live input&#41;| headless

  uicore --> spk
  uicore --> disp
  mic --> uicore
  midi --> uicore

  remotecore --> spk
  mic --> remotecore
  midi --> remotecore
```

**Networking scope:** v1 is discovery + pushing a pipeline from the UI to a headless
instance. Later: streaming live user input (MIDI/HID) to a remote instance.
