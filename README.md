# RISC vs CISC Architecture Performance Comparison Simulator

An interactive, zero-dependency, single-file offline web simulator that compares a **5-stage Load-Store RISC pipeline** against a **variable-length microcoded CISC processor** cycle-by-cycle under the **Iron Law of Processor Performance**.

Built by **Group No. 7 (Section CSE-1, B.Tech CSE, Semester V — Odd Semester 2026–2027)** at **Uttaranchal Institute of Technology (UIT), Uttaranchal University, Dehradun**, under the guidance of **Prof. Sumedha Bhardwaj**

---

## 🚀 Live Working Model

**[Click Here to Open the RISC vs CISC Simulator](https://rajwant-raj.github.io/COA_Project/)**

The simulator runs directly in your browser without requiring installation or external dependencies.

---

## 📸 Simulator Screenshots

### 1. Live Working Model — Array Sum

**Output:** `A + B + C + D = 18`

**Performance:** RISC Faster by 1.73×

![RISC vs CISC Array Sum Simulator](./simulator_arraysum.png)

### 2. Recorded Scenario Comparison — Memory Multiply

**Output:** `A × B = 24`

![RISC vs CISC Memory Multiply Scenario](./simulator_scenarios.png)

---

## ✨ Key Features

- **Dual-ISA Cycle-by-Cycle Execution:** Simulates identical arithmetic workloads concurrently on a fixed-width 4-byte Load-Store RISC core (`IF`, `ID`, `EX`, `MEM`, `WB`) and a variable-length (5–6 byte) microcoded CISC core (`F`, `D`, `EA`, `RD`, `EX1/EX2`, `WR`).

- **Load-Use Hazard Detection & Pipelining Toggle:** Automatically detects Load-Use Read-After-Write (RAW) hazards and inserts a 1-cycle `STALL` bubble. Also supports switching between **5-Stage Pipelined (with Forwarding)** and **Non-Pipelined Multi-Cycle** execution (`CPI = 5.00`).

- **Independent Clock Scaling:** Adjust RISC and CISC clock frequencies independently between `0.2 GHz` and `6.0 GHz` to observe break-even clock ratios and hardware trade-offs.

- **Live SVG Hardware Datapath:** Visualizes active pipeline stages, registers (`R1–R4`), and memory (`A, B, C, D, OUT`) during execution.

- **Interactive Playback:** Supports Previous, Next, Auto-play (550 ms interval), Pause, Run All, and Reset Trace.

- **Performance Comparison:** Displays execution time, instruction count, code size, CPI, MIPS, speedup, and cycle-by-cycle execution traces.

- **100% Offline Single-File Architecture:** Developed using pure HTML5, CSS3, and Vanilla JavaScript. No external libraries, build steps, or internet connection required.

---

## 🚀 Quick Start

1. Download or clone this repository.
2. Locate the `index.html` file.
3. Double-click the file to open it in Chrome, Edge, Firefox, or Safari.
4. Keep the default memory operands (`A = 6, B = 4, C = 5, D = 3`) or enter custom integers in the range `[-999, 999]`.
5. Choose a **Workload Preset** or select one of the **Quick Scenarios**.
6. Click **Build Simulation**.
7. Use **Next**, **Auto-play**, or **Run All** to observe processor execution.

---

## 📊 Built-In Workloads & Verified Outputs

**Configuration:** 2.0 GHz, Pipelined RISC.

| Workload Preset | Formula & Output | RISC IC / Size | CISC IC / Size | RISC Cycles (Stalls) | CISC Cycles | RISC vs CISC Time | Winner & Speedup |
|---|---|---|---|---|---|---|---|
| **Memory Multiply** | `A × B = 24` | 4 / 16 B | 1 / 6 B | 9 (1 stall) | 8 | 4.50 ns vs 4.00 ns | **CISC 1.13×** |
| **Array Sum** | `A + B + C + D = 18` | 8 / 32 B | 4 / 20 B | 15 (3 stalls) | 26 | 7.50 ns vs 13.00 ns | **RISC 1.73×** |
| **Dot Product** | `A×B + C×D = 39` | 8 / 32 B | 3 / 18 B | 12 (0 stalls) | 23 | 6.00 ns vs 11.50 ns | **RISC 1.92×** |
| **Expression Eval** | `(A+B) − (C+D) = 2` | 8 / 32 B | 3 / 18 B | 12 (0 stalls) | 21 | 6.00 ns vs 10.50 ns | **RISC 1.75×** |

### Quick Hardware Scenarios — Memory Multiply

**Output:** `A × B = 24`

| Scenario Preset | RISC Mode & Clock | CISC Clock | RISC Time | CISC Time | Verdict |
|---|---|---|---|---|---|
| **Equal 2.0 GHz Clock** | 5-Stage Pipelined @ 2.0 GHz | 2.0 GHz | 4.50 ns (9 cyc) | 4.00 ns (8 cyc) | **CISC 1.13×** |
| **High-Clock RISC** | 5-Stage Pipelined @ 3.0 GHz | 2.0 GHz | 3.00 ns (9 cyc) | 4.00 ns (8 cyc) | **RISC 1.33×** |
| **RISC Without Pipelining** | Non-Pipelined @ 2.0 GHz | 2.0 GHz | 10.00 ns (20 cyc) | 4.00 ns (8 cyc) | **CISC 2.50×** |
| **Break-Even Tie Point** | 5-Stage Pipelined @ 2.25 GHz | 2.0 GHz | 4.00 ns (9 cyc) | 4.00 ns (8 cyc) | **Exact Tie** |

### Key Observations

- **Code Density:** CISC reduces static program size by **37.5% to 62.5%** across the four workloads (`6–20 B` vs. `16–32 B`).
- **Scheduling Impact:** Array Sum and Dot Product both execute 8 RISC instructions (`32 B`). However, scheduling all 4 `LOAD` instructions before ALU operations eliminates 3 Load-Use stalls (`15 → 12` cycles), improving RISC speedup from **1.73× to 1.92×**.
- **Performance Trade-off:** CISC can execute certain workloads faster because of its lower instruction count, while RISC benefits from pipelining and instruction-level parallelism.

---

## 🏗️ Project Architecture & Core Functions

| Function | Role in the Simulator |
|---|---|
| `prepare()` | Validates integer operands (`[-999, 999]`) and clock speeds (`[0.2, 6.0] GHz`), builds dual programs, and initializes traces. |
| `buildPrograms(preset)` | Returns fixed 4-byte RISC Load-Store instructions and variable 5–6 byte CISC micro-operation sequences (`uops` + `exec`). |
| `simulateRISC(insts, initMem, pipelined)` | Schedules 5-stage pipeline overlaps or sequential 5-cycle execution, inserts Load-Use stalls, and records `R1–R4` and `[OUT]` per cycle. |
| `simulateCISC(insts, initMem)` | Steps through each instruction's micro-operations (`F..WR`) and commits direct memory updates on the final `WR` cycle. |
| `move(next)` / `render()` | Advances or rewinds the cycle cursor, computes Iron Law metrics (`CPI`, `ns`, `MIPS`, speedup/tie verdict), and refreshes the UI. |
| `updateDiagram(rStep, cStep)` | Highlights active RISC pipeline stages and CISC datapath blocks in the live SVG diagram. |
| `renderBars()` / `fillTable()` | Updates proportional comparison bars (`Execution Time`, `IC`, `Code Size`) and the Assembly, Metrics, and Cycle Trace tabs. |

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `index.html` | Standalone offline RISC vs CISC working simulator. |
| `simulator_arraysum.png` | Screenshot of the Array Sum simulation. |
| `simulator_scenarios.png` | Screenshot of recorded hardware scenario comparisons. |
| `RISC_vs_CISC_Performance_Simulator_Report_Group7.pdf` | 20-page formal COA project report (ready for print/submission). |
| `RISC_vs_CISC_Performance_Simulator_Report_Group7.docx` | Editable Microsoft Word version of the project report. |
| `RISC_vs_CISC_Performance_Simulator_Presentation_Group7.pptx` | PowerPoint presentation covering the project overview, RISC and CISC architecture, simulation methodology, performance results, comparison, and conclusion. |
| `README.md` | Project overview, screenshots, verified benchmark results, and usage guide. |

---

## 👥 Project Team — Group No. 7 (CSE-1)

**Faculty Coordinator:** Prof. Sumedha Bhardwaj, Department of CSE, UIT, Uttaranchal University.

| S. No. | Class Roll No. | Group Member Name |
|---:|---:|---|
| 1 | 61 | Raghav Kaushik |
| 2 | 62 | Rahul Kaintura |
| 3 | 63 | Rahul Sinha |
| 4 | 64 | Rajwant Raj |
| 5 | 65 | Ravindra Singh Khattri |
| 6 | 66 | Rishabh Dixit |
| 7 | 67 | Rishi Rana |
| 8 | 68 | Ritika |
| 9 | 69 | Riya Bharti |
| 10 | 70 | Riza Kausar |

---

## 📚 References

1. D. A. Patterson and D. R. Ditzel, [The Case for the Reduced Instruction Set Computer](https://www.cs.utexas.edu/~fussell/courses/cs352h/papers/risc.pdf), *ACM SIGARCH Computer Architecture News*, 1980.

2. UC Berkeley EECS 252 Lecture 01, [Introduction & The Iron Law of Performance](https://courses.e-ce.uth.gr/CE538/lectures/Lecture01_Introduction.pdf).

3. GeeksforGeeks, [Computer Organization | RISC and CISC Architecture](https://www.geeksforgeeks.org/computer-organization-architecture/computer-organization-risc-and-cisc/).

4. ChipXpert, [RISC vs CISC Architecture Comparison](https://chipxpert.in/risc-vs-cisc-architecture-comparison/).

5. M. Petersen, [Ripes: A Visual Computer Architecture Simulator for RISC-V](https://github.com/mortbopet/ripes).

---

**Developed as part of the Computer Organization and Architecture (COA) Project.**

**Uttaranchal Institute of Technology (UIT), Uttaranchal University, Dehradun**
