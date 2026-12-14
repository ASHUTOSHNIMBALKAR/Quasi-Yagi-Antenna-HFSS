# Printed Quasi-Yagi Dipole Antenna with Microstrip-to-CPS Balun (HFSS)

A **Printed Quasi-Yagi Dipole Antenna** designed and simulated in **Ansys HFSS**, featuring a microstrip-to-coplanar stripline (CPS) balun feed, a truncated ground plane reflector, a driven dipole, and a parasitic director element.

---

## Key Simulation Results

| Parameter | Value |
| :--- | :--- |
| **Operating Frequency Band ($S_{11} \le -10\text{ dB}$)** | **1.6193 GHz – 2.1783 GHz** |
| **Impedance Bandwidth** | **~559 MHz** (~29.4% fractional bandwidth) |
| **Resonant Frequency** | **~1.98 GHz** ($S_{11} \approx -19.8\text{ dB}$) |
| **Peak Total Gain** | **4.08 dB** (`4.0791 dB`) |

---

## Antenna Geometry & Design

- **Feed Network:** Microstrip line transitioning into a **180° phase-shifting loop balun** and **coplanar stripline (CPS)** for balanced excitation of the dipole arms.
- **Radiating Element:** Printed half-wave **driven dipole**.
- **Parasitic Elements:**
  - **Director:** Placed above the driven dipole to enhance end-fire directivity and gain.
  - **Reflector:** **Truncated ground plane** on the bottom layer acting as a reflector.

### 3D & Top Views
| Top View | 3D View (Port) | 3D View (Top Trace) |
| :---: | :---: | :---: |
| ![Top View](./Screenshot%202026-12-10%20220352.png) | ![3D View Port](./Screenshot%202026-12-10%20220451.png) | ![3D View Trace](./Screenshot%202026-12-10%20220459.png) |

---

## Simulation Plots

### Return Loss ($S_{11}$)
- **m1:** `1.6193 GHz` at `-10.0222 dB`
- **m2:** `2.1783 GHz` at `-10.0099 dB`

![S11 Return Loss](./Screenshot%202026-12-10%20220332.png)

### 3D Radiation Pattern (`dB(GainTotal)`)
- **Peak Gain:** `4.0791 dB`

![3D Gain Pattern](./Screenshot%202026-12-10%20220509.png)

---

## Tools Used
- **Ansys HFSS** (3D Electromagnetic Simulation)
