# Lightning Protection & Earthing System Design (IEC 62305)

## Overview
This repository contains a comprehensive engineering study for the design of an **External and Internal Lightning Protection System (LPS)** and an **Earthing System** for a modern commercial complex located on a hilltop in Rhodes, Greece. The facility integrates critical infrastructure, including ground and rooftop Photovoltaic (PV) installations, electric vehicle (EV) charging stations, an AC/DC converter/battery storage room, and a 21kV/0.4kV distribution transformer substation.

The study strictly complies with the latest **IEC 62305 (Parts 1-4)** standards and was developed as part of the ECE curriculum at the Aristotle University of Thessaloniki (AUTh).

---

## Technical Specifications & Parameters
* **Location:** Rhodes, Greece ($T_d = 50$ thunderstorm days/year, $N_g = 5.3183$ flashes/$km^2$/year)
* **Soil Conditions:** Hilltop with a concrete-covered surface layer ($\rho = 800\ \Omega\cdot m$ under dry conditions)
* **Target Structures:**
  * Central Multi-Level Building Block (Max Height: 28m)
  * Rooftop PV Array (9 strings) & Ground PV Array (7 strings)
  * EV Charging Station Hub (Vertical & Horizontal layouts)
  * MV/LV Substation & Battery Storage Unit

---

## Methodology & Engineering Tools

### 1. Risk Management & Assessment (IEC 62305-2)
* **Software Used:** `RAPPAL_v4`, Autodesk Fusion
* **Evaluation:** Executed comprehensive risk evaluation considering physical damage ($L_F$), loss of human life ($L_D$), and internal system failure ($L_O$).
* **Outcome:** Determined that an **LPS Class IV** is the minimum requirement to maintain the risk ($R_1$) below the tolerable limit ($1 \times 10^{-5}$).

### 2. External LPS Design (IEC 62305-3)
* **Air-Termination System:** Modeled via the **Rolling Sphere Method** ($R = 60\text{m}$) using `Autodesk Fusion` for 3D verification.
  * *Rooftop Protection:* 8 air-termination rods (2m height) forming a mesh to shield the rooftop PVs.
  * *Ground Infrastructure:* Dedicated 2m rods integrated into the illumination poles to protect the EV chargers.
* **Down-Conductor System:** Non-isolated external down-conductors spaced at a typical distance of 20m, with the lower 3.5m insulated using XLPE ($100\text{kV}$ surge withstand capability) to eliminate touch voltage hazards.
* **Earthing System:** Mesh-type foundation earthing (Type B) utilizing copper tape ($20\text{mm} \times 2.5\text{mm}$) embedded in concrete.

### 3. Internal LPS & Surge Protection (IEC 62305-4)
* **Separation Distances ($S > D$):** Mathematically verified safety distances for building windows, rooftop PV panels, and wall-mounted EV chargers to eliminate the risk of secondary flashing.
* **Equipotential Bonding:** Design of 9 distinct potential equalization bars (Stainless steel for Al-alloy interfaces, Copper for Cu networks) with cross-sections $\ge 50\text{mm}^2$.
* **Surge Protective Devices (SPDs):** Complete coordinated cascading scheme:
  * *AC Side:* Class I spark-gap SPDs (`DEHNshield DSH TNS 255`) at the main MV/LV terminal; Class II SPDs at sub-panels and EV chargers.
  * *DC Side:* Class I+II combined SPDs (`DEHNguard DG ME DC` & `DCB YPV`) at the PV Inverters and Junction Boxes.
  * *MV Protection:* Zinc-Oxide (ZnO) surge arresters directly at the 21kV transformer bushings.

---

