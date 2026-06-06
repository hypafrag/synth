# System Overview

Containers, external actors, hardware, and the LAN. See `CLAUDE.md` for decisions.

```mermaid
flowchart LR
  author([Author])
  performer([Performer])

  subgraph WS[Authoring workstation]
    ui["synth-ui<br/>visual authoring"]
    uicore[("synth-core")]
  end

  subgraph LOCAL[Terminal]
    cli["synth-cli<br/>interactive"]
    clicore[("synth-core")]
  end

  lan{{"Local network (LAN)"}}

  subgraph REMOTE[Remote host]
    server["synth-cli<br/>headless / server mode"]
    remotecore[("synth-core")]
    subgraph HW[Host hardware]
      spk["Audio out"]
      mic["Audio in"]
      midi["MIDI / HID"]
    end
  end

  ui -. embeds .-> uicore
  cli -. embeds .-> clicore
  server -. embeds .-> remotecore

  author -->|"compose pipeline<br/>drag & drop, wire ports"| ui
  performer -->|"play / control"| midi

  ui -->|"discover instances<br/>push pipeline (ip:port)"| lan
  cli -->|"discover / push"| lan
  lan -->|"receive & run pipeline<br/>(future: live input)"| server

  remotecore --> spk
  mic --> remotecore
  midi --> remotecore
```

**The headless instance is `synth-cli`**, not a separate program — the same binary runs
either interactively or in a headless server/daemon mode that listens on the LAN, receives
a pushed pipeline, and runs it on its host's hardware (decision #12). Any instance
(`synth-ui` or `synth-cli`, local or remote) embeds `synth-core` and can run pipelines on
its own local hardware; the diagram shows hardware on the remote host only to keep the push
flow legible.

**Networking scope:** v1 is discovery + pushing a pipeline to a headless `synth-cli`.
Later: streaming live user input (MIDI/HID) to a remote instance.
