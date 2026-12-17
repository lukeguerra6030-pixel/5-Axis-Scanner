# Meeting 2026-09-15: roles and direction

**Source:** [102B Meeting Doc](https://docs.google.com/document/d/13k79KuHOIKK4J1o_mgE9eUoBTiPNAtO2qaWhIHp0N7E)
**Design phase:** 0 (handheld scanner)

## Design direction
- Inspired by the **Creaform handheld** scanner design philosophy.
- Grippable chassis; camera and LiDAR on a **gimbal** that locks onto the object.
- Data path: **ESP32 → local computer (radio) → Autodesk**.
- Open question: what should the motor / power transmission do, and how does it talk to the rest of the system?

## Roles proposed
1. **Software integration** – move sensor data into Autodesk (and ideally Fusion 360) through a chain of Autodesk apps.
2. **Hardware integration** – power, switches, motor and transmission; wireless motor control so sensors and motors run from one program.
3. **Designer** – CAD, fasteners/clips, packaging all components into an ergonomic, functional device.
4. **PM & assistant** – scope, meetings between subsystems, catching scope creep, helping whichever subsystem is busiest (e.g. starting prints, ordering fasteners).

Preferences: Eric – hardware or software; Jason – designer, hardware or PM; Luke – PM; Mariam – not stated.

## Things to decide next
- **Structured light:** build the projector/camera system or buy one? Needs object-size and scan-time targets. → select initial components.
- **Motor integration:** what should it move and how does it communicate? → select initial components.
- **CAD:** pick design inspiration; leave space for the components hardware and software choose.

## Logistics
- Consultation booked 9/30, 1–1:30 pm.
- Next meeting 9/18, 12–2 pm on motor controls and actuators.
