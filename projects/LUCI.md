# LUCI

> A wheel-legged quadruped robot that measures soil moisture point by point along a drip-irrigation line.

**Type:** University project &nbsp;·&nbsp; **Period:** Jul 2026 - present &nbsp;·&nbsp; **Status:** In development (hardware phase)

**Technical Leadr:** [Alejandro Agapito](https://github.com/AlejandroAQ) &nbsp;·&nbsp; **Main Developer:** [Sebastián Paredes]() 

<!-- Add the main photo: ![LUCI 3D assembly](../assets/luci/cover.jpg) -->

## Problem

Checking soil moisture along a drip-irrigation line means measuring at many points. LUCI is a **proof of concept** of an agricultural robotic platform for this task: it travels quickly over regular ground and can still cross irregular terrain.

## Concept

- **Hybrid locomotion:** the legs have servomotors in their joints, and a continuous-rotation servomotor drives a wheel at the end of each leg.
  - On regular ground it **rolls** on its wheels, which is fast.
  - On irregular terrain it **walks** using the articulated legs.
- **Payload:** a soil-moisture probe with electrodes that are pushed into the ground. A **linear actuator** in the head lowers the probe. It also compensates the weight of the battery, which sits at the rear of the body.

```mermaid
flowchart LR
    B[Battery - rear of body] --> C[Controller]
    C --> J[Joint servomotors]
    C --> W[Wheel servomotors, continuous rotation]
    C --> L[Linear actuator - head]
    L --> P[Soil-moisture probe]
```

## My contribution

- Acted as **technical lead**: reviewed the deliverables of the main developer [Sebastián Paredes]() .

## Progress

| Item | Status |
|---|---|
| Body parts design | Done |
| 3D assembly | Done |
| Wheeled motion | Working |
| Articulated (walking) motion | Working |
| Moisture-probe payload | In testing |
| User interface | Planned |

## Evidence

<!-- Replace each TODO with an image or video link. -->

- ![3D assembly](../assets/LUCI/Full-body.png)

## Next steps

Finish the hardware phase and validate the payload, then build the user interface so the robot can be operated.
