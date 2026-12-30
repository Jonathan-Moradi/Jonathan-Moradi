# Hi, I'm Yonatan Moradi 👋

⚡ Digital & RTL design: Verilog · FPGA · VLSI  
💼 Hardware Verification & Validation Engineer @ Elbit Systems  
🎓 BSc in Electrical and Electronic Engineering, HIT (2026)

[![Email](https://img.shields.io/badge/Email-yoni22444@gmail.com-blue?style=flat&logo=gmail)](mailto:yoni22444@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yonatan%20Moradi-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/yonatan-moradi/)

4+ years of verifying and debugging hardware at Elbit Systems, and digital design projects of my own in Verilog and VHDL.

---

## 🔭 Current project: [FPGA 3D Scanner](https://github.com/Jonathan-Moradi/3DScanner)

An FPGA accelerator that builds 3D models of real objects from photos. Take 4 photos with a phone, and a web app on a Raspberry Pi 5 returns a 3D model carved by the FPGA.

<p align="center"><a href="https://github.com/Jonathan-Moradi/3DScanner"><img src="https://raw.githubusercontent.com/Jonathan-Moradi/3DScanner/main/docs/img/carving.gif" alt="A block of voxels is carved into the shape of a mug, one camera view at a time" width="440"></a></p>

- **Design:** carves a 64×64×64 voxel block at one voxel per clock, 100 MHz, on an AMD Zynq-7020
- **Timing:** met at 100 MHz after place and route, with +2.687 ns of slack
- **On real hardware:** scans over SPI match the software reference in all 262,144 voxels
- **Tools:** Verilog, AMD Vivado, Python, with an AI-assisted workflow
- **Next:** a motorized turntable that takes 18 photos with one press

---

## 📌 More projects

| Project | Description | Tech |
|--------|-------------|------|
| [Low-Power CDC DSP](https://github.com/Jonathan-Moradi/Low-Power-CDC-DSP) | FIR filter, async FIFO across two clock domains and UART. Clock gating cuts estimated core dynamic power by 67% | Verilog, Quartus |
| [16-bit Processor](https://github.com/Jonathan-Moradi/16-bit-processor-verilog) | Custom instruction set with register file, ALU and FSM control unit | Verilog, ModelSim |
| [DMA Controller](https://github.com/Jonathan-Moradi/dma-controller-vhdl) | FSM that moves 16-bit words between two memories without the CPU | VHDL, ModelSim |
| UniPilot (BSc final project) | Autonomous robot: LiDAR SLAM mapping, obstacle avoidance and YOLO object detection | ROS2, Raspberry Pi 5 |

---

## 🔧 Tech Stack

**Digital design**  
`Verilog` `VHDL` `FSMs` `Pipelining` `Clock domain crossing` `Clock gating` `Static timing analysis`

**FPGA & EDA**  
`AMD Vivado` `Intel Quartus Prime` `ModelSim` `Zynq-7000` `Cyclone IV`

**Embedded & Systems**  
`C` `C++` `Python` `Raspberry Pi` `ROS2` `MAVLink`

**Protocols**  
`UART` `SPI` `I2C` `USB` `TCP/IP`

**Lab Equipment**  
`Oscilloscope` `Spectrum Analyzer` `Logic Analyzer` `Signal Generator`
