# Antenna Azimuth Position Control System

Compensator design (Lead-Lag and PID) for a classic antenna azimuth position control system, analyzed and simulated in MATLAB/Simulink. Designed to meet strict transient and frequency-domain specifications starting from an unstable-margin, sluggish uncompensated system.

**Authors:** Muhammad Umer Mujahid, Muhammad Faizan Nusrat
**Course:** Linear Control Systems — Problem Based Learning (PBL), Electrical Engineering Department, University of Engineering and Technology, Taxila
**Supervisor:** Engr. Mehboob Riaz · Dec 2022

## System Description

The plant is a standard antenna azimuth positioning system: an input potentiometer converts a desired azimuth angle into a voltage, a differential/power amplifier drives a DC motor through a gear train, and an output potentiometer feeds the actual azimuth angle back for error correction.

![System block diagram](system-block-diagram.png)

Open-loop transfer function:

```
G(s) = 12.72K / [s(s + 71)(s + 2.5)]
```

## Design Requirements

| Spec | Target |
|---|---|
| Overshoot | < 10% |
| Rise time | ≤ 0.4495 s (half the uncompensated system) |
| Settling time | ≤ 2 s |
| Phase margin | 45°–65° |
| Gain margin | ≥ 6 dB |
| Steady-state error | Tenfold improvement |

## Approach

1. Derived open-loop and closed-loop transfer functions from the system block diagram
2. Analyzed the uncompensated system: root locus, pole-zero map, Bode plot, closed-loop step response
3. Designed a **Lead-Lag compensator** using root locus angle criterion (lead) and steady-state error improvement (lag)
4. Designed a **PID compensator** using the frequency-domain (phase margin) method
5. Simulated both compensators in MATLAB (`tf`, `feedback`, `step`, `margin`) and validated independently in Simulink
6. Compared uncompensated vs. both compensated responses on rise time, settling time, overshoot, phase margin, and gain margin

## Results

| Response | Gain Margin | Phase Margin | Rise Time | Settling Time | Overshoot | e<sub>ss</sub> |
|---|---|---|---|---|---|---|
| Uncompensated | 32.7 dB | 58.4° | 0.888 s | 2.88 s | 10% | 0% |
| **Lead-Lag Compensator** | 28.9 dB | 66.3° | 0.52 s | 1.43 s | **3.55%** | 0% |
| PID Compensator | ∞ dB | 60.3° | 0.47 s | 1.62 s | 11.4% | 0% |

![Step response comparison](step-response-comparison.png)

![Bode plot, compensated system](bode-plot-compensated.png)

**Compensator transfer functions:**
```
Lead-Lag: Gc(s) = 4.33(s + 2.5)/(s + 6.61)  ×  (s + 0.01)/(s + 0.001)
PID:      Gc(s) = 0.37s + 2.6   (Kp = 2.6, Kd = 0.37, Ki = 0 — ess already zero)
```

## Discussion

Both compensators pulled the phase margin into the required 45°–65° band and cut settling time by roughly half. The **Lead-Lag design met every requirement cleanly**, including the sub-10% overshoot target (3.55%). The PID design achieved infinite gain margin and the fastest rise time, but slightly overshot the 10% ceiling (11.4%) — a reasonable trade-off given its simpler single-block implementation versus the two-stage Lead-Lag network.

## Tools

MATLAB · Simulink · SISO Design Tool

## Key Concepts Applied

Root locus analysis · Bode plots · Gain & phase margin · Lead/Lag compensation · PID tuning · Time-domain performance specs (rise time, settling time, overshoot, steady-state error)
