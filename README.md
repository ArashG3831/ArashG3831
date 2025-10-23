# Arash Ganjei — Control & Real-Time DSP on FPGAs

I have built **lab-ready control/DSP pipelines** on NI FlexRIO (Kintex-7): fixed-point design, DMA streaming, host parity vs MATLAB.
Also: UAV control (Simulink), multi-robot mapping (Webots), and a VHDL RV32I core (RISC V).

**For supervisors:**  
-  **Start here (30-second overview)** — results, screenshots, and links to code & releases  
-  **Look-Ahead IIR @125 MHz** — −81.8 dB NMSE vs MATLAB, pure +1-sample delay  
-  **Mark-II Phase Estimator** — ~2.7e-3 rad RMS, BRAM-loaded weights, dual DMA

---

### Highlights
- FlexRIO (PXIe-7972R + NI-5782R), Q2.13/Q4.14 fixed-point, SCTL at 125 MHz  
- Full host↔FPGA DMA pipelines; MATLAB parity scripts; releases with .lvbitx + small datasets  
- Control: bicopter lead/PID, disturbance tests; multi-robot mapping & A* in Webots; RV32I in VHDL

> Contact: arash.ganjei92@gmail.com • github.com/ArashG3831
