# ECON

> A battery-powered temperature and humidity sensor for bedrooms of elderly or vulnerable people, so that staff can check that air conditioning is working properly.

**Type:** Personal project &nbsp;·&nbsp; **Developer:** me (sole developer) &nbsp;·&nbsp; **Period:** Oct 2026 – present
**Status:** Active (design phase)
**PCB design repository:** https://github.com/AlejandroAQ/econ_pcb_esp8684

<!-- Add the main image: ![ECON schematic](../assets/econ/schematic.png) -->

## Problem

In rooms where elderly or vulnerable people sleep, the air conditioning must keep a safe temperature. Staff need data to confirm that the units work and to decide when the setpoint should be raised or lowered.

## Concept

A small sensor node placed in the room:

1. Measures **temperature and humidity**.
2. Sends the readings over **Wi-Fi** to a **cloud service or a local server**, where they are stored.
3. Lets the responsible staff review the data.

**Design goal:** a rechargeable battery that lasts about **6 months per charge**. This is a target and has not been validated yet.

```mermaid
flowchart LR
    S[Temperature and humidity sensor] --> M[Microcontroller with Wi-Fi]
    BAT[Rechargeable battery] --> M
    M -- Wi-Fi --> D[(Cloud or local server)]
    D --> R[Staff review]
```

## My contribution

I am the only developer: system architecture, schematic design, PCB design and 3D enclosure design.

## Key design decisions

| Decision | Why |
|---|---|
| Wi-Fi connectivity | Room data reaches a server without extra infrastructure |
| Cloud or local storage | Flexible: some facilities may prefer data to stay on site |
| Rechargeable battery, 6-month target | Rooms should not need frequent maintenance visits |
| Microcontroller and sensor: Espressif & TI | Ease of programming and sensor accuracy |

## Progress

| Item | Status |
|---|---|
| Hardware architecture | Defined |
| Software architecture | Defined |
| Schematic | Available |
| PCB layout | Planned |
| 3D enclosure | Planned |
| Battery-life validation | Planned |

## Evidence

- ![Hardware architecture diagram](../assets/ECON/HW_Architecture.jpg)
- ![Software architecture diagram](../assets/ECON/Firmware_Architecture.jpg)
## Next steps

Finish the PCB layout, design the enclosure, build a prototype and measure its real battery life.
