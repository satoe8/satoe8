# Hi, I'm Elliott

Electrical Engineering @ Purdue University ('28). I build digital chips, UVM verification environments, semiconductor ML pipelines, and low-latency drivers.

## Featured Work

### [Wafer-Map Yield Analytics & Self-Supervised MAE (WM-811K)](https://github.com/satoe8/wafer-yield-analytics)
End-to-end semiconductor yield analytics pipeline combining self-supervised pretraining with native-resolution reliability screening
- **Stack:** Python, PyTorch, LightGBM, scikit-learn, UMAP, HDBSCAN
- **Architecture:** Built a leak-free, lot-grouped ingestion pipeline over 811,454 WM-811K wafers (638,506 unlabeled) and pretrained a 2.96M-parameter Vision-Transformer MAE on 776,155 non-test-lot wafers using an on-wafer masked cross-entropy loss.
- **Results:** Reached 0.838 macro-F1 and 95.2% accuracy on the lot-disjoint test set (+21.5 macro-F1 over random init at 1% labels), quantified up to 18.7 percentage points of latent yield loss via exact-integer Good-Die-in-Bad-Cluster (GDBC) screening, flagged 1,079/16,260 lots via Benjamini-Hochberg excursion control, and discovered 223 sub-defect clusters.

### [Open-Source Silicon Verification: OpenTitan](https://github.com/satoe8/opentitan/tree/fix-alert-ping-collision-31755)
UVM verification debugging for an open-source hardware root-of-trust
- **Stack:** SystemVerilog, UVM 1.2, Verilator / VCS
- **Highlights:** Root-caused and locally verified a fix for a cycle-level ping/alert race condition (`#31755`) in `alert_esc_agent` by reworking SystemVerilog UVM handshake logic across `alert_monitor.sv` and `alert_receiver_driver.sv`.

### [CoreMux SDK: Hardware-Accelerated Video Transport](https://coremux.dev/)
Windows-to-iOS low-latency display extension and video transport SDK (`CoreMuxHost.dll` + `CoreMuxClient`)
- **Stack:** C++20, Windows IddCx (UMDF 2.x), Direct3D 11 / DXGI, NVIDIA NVENC, Swift, Metal, Core ML
- **Architecture:** Extracted a Windows Indirect Display Driver and DXGI capture pipeline into a standalone C-ABI dynamic library (`CoreMuxHost.dll`) paired with a Swift/Metal iOS client over LAN and native USB (`usbmuxd`).
- **Performance:** Achieved 1.6–8.5 ms H.264 encode latency using direct `nvEncodeAPI` with per-macroblock delta-QP region-of-interest (ROI) bit allocation, paired with an FP16 Core ML super-resolution upscaler running on the Apple Neural Engine (14–21 ms).

### [AMBA APB4 UVM Verification IP](https://github.com/satoe8/AMBA-APB-Protocol-UVM-Verification-IP)
Reusable, self-checking UVM 1.2 environment validating an AMBA APB4 bus bridge
- **Stack:** SystemVerilog, UVM 1.2, SystemVerilog Assertions (SVA), Siemens QuestaSim, Linux/Bash
- **Highlights:** Built master/slave agents, a passive monitor, a TLM scoreboard with a golden register-file reference model, and 12 concurrent SVA protocol checks, reaching 100% functional coverage via constrained-random stimulus.

### [ASTRA Satellite Telemetry Architecture](https://github.com/Purdue-SoCET/intro2_S2026_Telemetry_tt)
CCSDS-compliant telemetry packetizer for the Purdue SoCET VIP Telemetry SoC
- **Stack:** SystemVerilog, Artix-7 FPGA, Vivado, Cadence Virtuoso
- **Highlights:** Served as Lead RTL Designer, implementing a 10-state Gray-coded FSM and fault-tolerant data paths verified on Artix-7 FPGA fabric for a SoCET test-chip tape-out submission through the Purdue STARS semiconductor program.

### Avionics & Servo Control: Purdue IEEE AESS (DAVE Supersonic UAV)
- **Stack:** MATLAB, KiCad, C++, SPI (AS5048A Magnetic Encoders), Embedded DAQ
- **Highlights:** Hardware Integration Lead directing avionics layout, flight controller integration, ESC power-delivery debugging, and closed-loop actuator transfer function modeling for a small supersonic UAV prototype.

### [Hardware-Accelerated Quick Sort](https://github.com/satoe8/hardware-accelerated-sorting)
Cycle-accurate comparison of a Verilog hardware sorting engine vs. RISC-V assembly and C baselines
- **Stack:** Verilog, RISC-V Assembly, C++, Verilator
- **Highlights:** Achieved a 75–121x speedup over software baselines through custom FSM and datapath design.

## Skills
- **Silicon & Verification:** SystemVerilog, Verilog, UVM 1.2, SVA, AMBA APB, RISC-V, DRC/LVS, Siemens QuestaSim, Calibre, Vivado, Verilator, Cadence Virtuoso
- **ML & Data:** Python, PyTorch, LightGBM, Pandas, scikit-learn, UMAP/HDBSCAN, Core ML
- **Avionics & Embedded:** KiCad PCB Design, SPI/I2C/CAN, MATLAB Control Modeling, Oscilloscope & Logic Analyzer Bring-up
- **Systems & Graphics:** C, C++, Rust, Windows UMDF 2.x (IddCx), Direct3D 11 / DXGI, NVENC, Swift, Metal

## Outside the Lab
Club ice hockey @ Purdue and classical cello.

## Contact
- **Email:** satoe@purdue.edu
- **LinkedIn:** [linkedin.com/in/elliottsato](https://linkedin.com/in/elliottsato)
