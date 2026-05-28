# Two-Stage OTA Design in TSMC 180nm Technology

A complete design and analysis of a two-stage CMOS Operational Transconductance Amplifier (OTA) implemented in **TSMC 180nm technology** using **LTspice**.  
This project was developed as part of the course assignment for **EE206 – Analog Circuits** 

---

## Overview

This repository contains the design, simulation, and analysis of two-stage OTA architectures  satisfing the assignment specifications while exploring the trade-offs between:

- Power consumption
- Gain bandwidth product (GBW)
- Stability
- Phase margin
- Closed-loop accuracy
- Slew capability

---

## Design Specifications

| Parameter | Specification |
|---|---|
| Technology | TSMC 180nm CMOS |
| Supply Voltage | 1.8 V |
| Minimum DC Gain | ≥ 40 dB |
| Closed Loop Configuration | Non-Inverting Amplifier |
| Closed Loop Gain | 2 |
| Capacitive Load | 1 pF |
| Tail Current | 20 µA |
| Reference Current | 2 µA |
| Input Step | 0.2 V |
