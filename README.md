# 🔋 Conditional Discharge Flip-Flop (CDFF) – VLSI Implementation

## 📌 Overview
This repository presents the implementation and analysis of the **Conditional Discharge Flip-Flop (CDFF)** based on the IEEE paper:

**“High-Performance and Low-Power Conditional Discharge Flip-Flop”**

The project focuses on designing and comparing:
- **ep-DCO Flip-Flop (baseline)**
- **CDFF Flip-Flop (proposed)**

using **Cadence Virtuoso**, along with waveform and performance analysis.

---

## 🎯 Objective
- Reduce **power consumption** caused by redundant switching
- Eliminate **glitches at output**
- Improve **Energy-Delay Product (EDP)**
- Compare CDFF with conventional ep-DCO

---

## 🧠 Key Idea

### 🔴 Problem in ep-DCO
- Internal node **X** charges and discharges every clock cycle
- Even when input is constant → **wasted power**
- Causes **glitches at output**

---

### 🟢 Solution: Conditional Discharge (CDFF)
- Disables discharge path when input is stable
- Prevents unnecessary switching
- Reduces dynamic power consumption

---

## 🏗️ Circuit Implementations

### 🔹 ep-DCO Flip-Flop
![ep_dco](schematics/ep_dco/ep_dco_schematic.png)

---

### 🔹 CDFF Flip-Flop
![cdff](schematics/cdff/cdff_schematic.png)

---

## ⚙️ Tools Used
- Cadence Virtuoso
- Spectre / HSPICE (for simulation)
- CMOS Technology (0.18µm assumed)

---

## 📊 Simulation Results

### 🔸 Waveform Analysis

#### ep-DCO (with glitches)
![ep_dco_waveform](simulations/waveforms/ep_dco_waveform.png)

#### CDFF (glitch-free)
![cdff_waveform](simulations/waveforms/cdff_waveform.png)

---

### 🔸 Energy vs Delay
![energy_delay](simulations/graphs/energy_vs_delay.png)

---

### 🔸 EDP Comparison
![edp](simulations/graphs/edp_vs_delay.png)

---

## 📈 Observations

- CDFF significantly reduces switching activity at internal node **X**
- Output glitches are eliminated
- Energy consumption reduced by up to **~39%**
- Better **Energy Delay Product (EDP)** compared to ep-DCO
- Maintains high-speed performance

---

## 🧪 Experiment Setup
- Input driven using buffer stages
- Output loaded with inverter chain (FO load)
- Pseudo-random input pattern used
- Clock frequency adjusted for fair comparison

---


