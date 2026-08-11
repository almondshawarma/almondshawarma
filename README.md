# Howdy, I'm Aman 👋

I'm an undergraduate nuclear engineering student at **Texas A&M**, currently doing precision-measurement
physics at the **Cyclotron Institute**! I really like understanding things from first
principles, building the instrument, deriving the math, then finding where it connects to
everything else.

My long-term goal is working on magnetic confinement for **fusion energy**, but for now I'm lucky enough to work on some
genuinely beautiful physics up close, and it's humbling how far first principles get you.

---

### 🔬 What I'm working on now

- **TAMUTRAP**: Research on a cylindrical Penning trap measuring β–ν angular
  correlations in nuclear beta decay, searching for physics beyond the Standard Model.
- **LSTAR**: I built the control system for the Cyclotron Institute's isobar separator,
  multipole ion optics driving a high-voltage crate over SNMP, cleaning the ion beam to
  a mass resolving power of **M/ΔM ≥ 3000**!

### 🛠️ Featured projects

**[TAMUTRAP-timing](https://github.com/almondshawarma/TAMUTRAP-timing)**:
The control software for TAMUTRAP's pulsed timing chain. It turns high-level pulse
descriptions into low-level SpinCore PulseBlaster instructions so the trap catches ions
at the right microsecond. One pure-Python core drives both a Tkinter operator GUI
and a headless EPICS IOC. Every mode can run dry, with or without the hardware present.
`Python` · `SpinAPI` · `caproto (EPICS)` · `Tkinter`

**[LSTAR-MPOD-control](https://github.com/almondshawarma/LSTAR-MPOD-control)**:
The production control software for LSTAR. It computes electrode voltages from physics
parameters (quadrupole / hexapole / octupole strengths), driving a WIENER MPOD crate
over SNMP, with three-layer safety validation, audit logging, and both GUI and CLI
frontends.
`Python` · `puresnmp` · `NumPy` · `Tkinter`

**[Helios](https://github.com/almondshawarma/homelab)**:
A self-hosted platform that instruments my own life, whether documents, health, library, finances,
or notes, and exposes it to AI through a privacy-tiered layer. ~25 Docker services on one machine,
with a Model Context Protocol layer enforcing what data can and can't reach a cloud model.
`Docker` · `Python` · `Model Context Protocol` · `Ollama` · `Grafana` · `Tailscale`

### 🧰 A few smaller things I'm tinkering with

- **[Car DAQ](https://github.com/almondshawarma/car-daq)**: instrumenting my Honda Civic with ESP32 + OBD-II and an open-hardware sensor rig (GPS / IMU / CAN), eventually with Kalman-filter sensor fusion to estimate road grade. Build guide, BOM, and a time-synced trip viewer (map + telemetry + dashcam) are currently live in the repo. Also just works with [a free phone app]([url](https://phyphox.org)) + dashcam!
- **Hall-effect magnetometer**: built from first principles, Biot–Savart, vector calculus, calibration. (Repo coming soon)
- **[Hyperion](https://github.com/almondshawarma/hyperion)**: a fun little discovery engine for passively illuminating personal blinds spots, with an ambient feed, a "money lens" over public research funding, and a cross-domain knowledge graph.
- **Guitar acoustic-resonance mapper**: Helmholtz resonance and the wave equation on a bounded domain, via FFT. (Repo coming soon)

### ✍️ I write things down

I keep a public **[digital garden](https://notes.amansharmanuclear.com)**! These are working
notes and half-formed ideas across physics, math, and engineering, from
tacos to Penning traps.

### 🧪 Tools I've been using

![Python](https://img.shields.io/badge/Python-0A0A0F?style=flat-square&logo=python&logoColor=E88C2A)
![Linux](https://img.shields.io/badge/Linux-0A0A0F?style=flat-square&logo=linux&logoColor=E88C2A)
![Docker](https://img.shields.io/badge/Docker-0A0A0F?style=flat-square&logo=docker&logoColor=E88C2A)
![Git](https://img.shields.io/badge/Git-0A0A0F?style=flat-square&logo=git&logoColor=E88C2A)
![LaTeX](https://img.shields.io/badge/LaTeX-0A0A0F?style=flat-square&logo=latex&logoColor=E88C2A)
![NumPy](https://img.shields.io/badge/NumPy-0A0A0F?style=flat-square&logo=numpy&logoColor=E88C2A)
![Arduino](https://img.shields.io/badge/Arduino-0A0A0F?style=flat-square&logo=arduino&logoColor=E88C2A)

### 🔗 Elsewhere

[![Website](https://img.shields.io/badge/Website-amansharmanuclear.com-E88C2A?style=flat-square&logo=googlechrome&logoColor=0A0A0F)](https://amansharmanuclear.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A0A0F?style=flat-square&logo=linkedin&logoColor=E88C2A)](https://www.linkedin.com/in/amansharmanuclear)

---

<div align="center">

![Aman's GitHub stats](https://github.com/almondshawarma/github-stats/blob/generated/overview.svg#gh-dark-mode-only)
![Top languages](https://github.com/almondshawarma/github-stats/blob/generated/languages.svg#gh-dark-mode-only)

</div>
