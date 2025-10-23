# Arash Ganjei — Control & Real-Time DSP on FPGAs  
I have built lab-ready control/DSP pipelines on NI FlexRIO (Kintex-7): fixed-point design, DMA streaming, host parity vs MATLAB. Also: UAV control (Simulink), multi-robot mapping (Webots), and a full-stack IoT greenhouse (Django + Svelte + Docker).

**For supervisors**
-  **Start here** — results, screenshots, code & releases
-  **Look-Ahead IIR @125 MHz** — −81.8 dB NMSE vs MATLAB, pure +1-sample delay  
-  **Mark-II Phase Estimator** — ~2.7e-3 rad RMS, BRAM-loaded weights, dual DMA  
-  **NEW: Full-stack IoT Greenhouse** — Django/MySQL API + Svelte dashboard (Docker)

---

## Start here
- **Look-Ahead IIR @125 MHz** → README + Release bitfile; host VI + MATLAB parity  
- **Mark-II Phase Estimator** → precomputed weights, dual Host→Target DMAs, BRAM loader  
- **Full-stack IoT Greenhouse** → [Backend (Django)](https://github.com/ArashG3831/Greenhouse-Project) • [Frontend (Svelte)](https://github.com/ArashG3831/Greenhouse-Project-Frontend)
  - Sensors (temp, RH, soil moisture, CO₂ proxy, light, leaf color, water level), PID loops for moisture/light/humidity  
  - GSM (SIM800L) uplink → Django REST + MySQL → Svelte dashboard (Chart.js, iro.js)  
  - Controls: Auto/On/Off for pump/fan/light, intensity slider, RGB picker, one-tap 10 mL dose  
  - Forecasts: 24 h GRU job (server-side), exports (Excel/PDF), Docker Compose  
- **Webots: 2× e-puck cooperative mapping + A\*** → one-command demo world + GIF  
- **Bicopter (Simulink)** → nonlinear→linear→Lead vs PID→disturbance tests  
- **RV32I VHDL CPU** → single-cycle core with test programs & waveforms in XSim

---

## Flagship FPGA projects
- **Look-Ahead IIR (LabVIEW FPGA, NI PXIe-7972R + NI-5782R)**  
  125 MHz SCTL; DSP48E1 mapping; uniform 1-cycle pipeline; **−81.8 dB NMSE** vs fixed-point MATLAB; streaming via DMA; parity scripts.  
  → `labview-fpga-lookahead-iir` (Release includes `.lvbitx`)

- **Mark-II Weighted Phase Estimator (LabVIEW FPGA)**  
  Host-quantized **Q4.14** weights → dual Host→Target DMAs → dual-clock BRAM; gated SCTL MACs; ~**2.7e-3 rad RMS** on steady window; per-pulse summaries streamed to host.  
  → `labview-fpga-markII-phase-estimator` (Release includes bitfile + weight format)

---

## Full-stack IoT Greenhouse (tiny demo system)
- **Hardware:** Arduino Mega, SIM800L GSM, custom PCB (Altium), pump, fan, RGB lights, ultrasonic tank level  
- **Backend:** Django + DRF, MySQL 8, Gunicorn/Uvicorn; endpoints for ingest, control, forecasts  
- **Frontend:** Svelte SPA, Chart.js, **iro.js** color picker, Excel/PDF export; 5 s live refresh, dark mode  
- **ML:** server-side GRU (seq2seq) predicts 24 h horizon from the last 7 days (1-min resampled)  

- **Repos:** [Backend](https://github.com/ArashG3831/Greenhouse-Project) • [Frontend](https://github.com/ArashG3831/Greenhouse-Project-Frontend)

---

## Other projects
- **Cooperative mapping in Webots** (2× e-puck, LIDAR, occupancy grid, PID follower, A\*)  
- **Bicopter attitude control** (Simulink; Lead vs PID; nonlinear + disturbance tests)  
- **RV32I VHDL CPU** (single-cycle; testbench + waves; Vivado/XSim)

---

## Contact
**GitHub:** @ArashG3831 • **Email:** arash.ganjei92@gmail.com • **Website:** ArashG.ir
