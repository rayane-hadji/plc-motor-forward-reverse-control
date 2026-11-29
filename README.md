# Project_1: Motor Forward/Reverse Control with HMI (TIA Portal V18)

## Overview
This project implements a **motor direction control system** using a **Siemens S7-1200/1500 PLC** programmed in **TIA Portal V18**. The system controls a motor in **Forward**, **Reverse**, and **Stop** modes via an **HMI interface** (WinCC) with three pushbuttons. The project was tested using **S7-PLCSIM V18** for PLC simulation and WinCC Runtime for HMI co-simulation.

---

## System Description

### Motor Control Logic
The PLC program uses **ladder logic (LAD)** with interlocking to prevent simultaneous forward/reverse activation:

| Command | Input | Output | Description |
|---------|-------|--------|-------------|
| **FORWARD** | I0.0 | Q0.0 | Motor runs forward (contactor K1) |
| **REVERSE** | I0.1 | Q0.1 | Motor runs reverse (contactor K2) |
| **STOP** | I0.2 | — | Stops motor (resets both outputs) |

**Safety Interlock**: Normally closed contacts of Q0.1 in Forward rung and Q0.0 in Reverse rung prevent both contactors from energizing simultaneously.

---

## Hardware & Software

### Software
| Tool | Version | Purpose |
|------|---------|---------|
| **TIA Portal** | V18 | PLC programming (LAD), HMI configuration (WinCC) |
| **PLCSIM** | V18 | PLC simulation without hardware |
| **WinCC (TIA Portal)** | V18 | HMI screen design, runtime simulation |

### Target Hardware (Simulated)
| Component | Details |
|-----------|---------|
| **PLC** | Siemens S7-1200/1500 (CPU 121x/151x) |
| **HMI** | SIMATIC HMI (configured in WinCC) |
| **Digital Inputs** | I0.0 (Forward), I0.1 (Reverse), I0.2 (Stop) |
| **Digital Outputs** | Q0.0 (Forward contactor), Q0.1 (Reverse contactor) |

---

## PLC Program Structure (Ladder Logic)

### Main OB (OB1 — Cyclic Program)
- **Network 1**: Forward logic — I0.0 AND NOT Q0.1 → Q0.0 (with seal-in)
- **Network 2**: Reverse logic — I0.1 AND NOT Q0.0 → Q0.1 (with seal-in)
- **Network 3**: Stop logic — I0.2 → Resets Q0.0 and Q0.1

### Tag Table (PLC Variables)
| Tag Name | Address | Type | Description |
|----------|---------|------|-------------|
| `Forward_PB` | I0.0 | Bool | Forward pushbutton (HMI) |
| `Reverse_PB` | I0.1 | Bool | Reverse pushbutton (HMI) |
| `Stop_PB` | I0.2 | Bool | Stop pushbutton (HMI) |
| `Motor_FWD` | Q0.0 | Bool | Forward contactor output |
| `Motor_REV` | Q0.1 | Bool | Reverse contactor output |

---

## HMI Development (WinCC)

### HMI Screen Design
- **3 Buttons** with momentary action:
  - **FORWARD** → Sets `Forward_PB` (I0.0)
  - **REVERSE** → Sets `Reverse_PB` (I0.1)
  - **STOP** → Sets `Stop_PB` (I0.2)
- **2 Indicator Lights** (circles/lamps):
  - **Green** → `Motor_FWD` (Q0.0) — Motor running forward
  - **Red** → `Motor_REV` (Q0.1) — Motor running reverse

### Simulation Procedure
1. Start **PLCSIM** (PLC simulation) → Set to RUN
2. Start **WinCC Runtime Simulation** (HMI simulation)
3. Press FORWARD → Green indicator ON, Q0.0 = 1
4. Press REVERSE (while forward) → No change (interlock active)
5. Press STOP → Both indicators OFF
6. Press REVERSE → Red indicator ON, Q0.1 = 1

---

## Project Files

| File / Folder | Description |
|---------------|-------------|
| `Motor Forward-Reverse Control/` | **Complete TIA Portal V18 project folder** |
| `Motor Forward-Reverse Control/TEST_PROJECT.ap18` | TIA Portal project archive (import via "Retrieve Project") |
| `Motor Forward-Reverse Control/System/` | System data (PEData, compile results) |
| `Motor Forward-Reverse Control/Vci/`, `XRef/` | Version control and cross-reference databases |
| `Motor Forward-Reverse Control/IM/` | Index manager (search index, HMI generated files) |
| `Motor Forward-Reverse Control/AdditionalFiles/PLCM/` | PLCM archive |
| `Img_1.jpg` | Screenshot 1 — Ladder logic (Forward network) |
| `Img_2.jpg` | Screenshot 2 — Ladder logic (Reverse network) |
| `Img_3.jpg` | Screenshot 3 — Ladder logic (Stop network) |
| `Img_4.jpg` | Screenshot 4 — HMI screen design (buttons + indicators) |
| `Img_5.jpg` | Screenshot 5 — Tag table / Variable declaration |
| `Img_6.jpg` | Screenshot 6 — Simulation running (PLCSIM + WinCC) |

---

## How to Open / Run

### Prerequisites
- **TIA Portal V18** (or compatible V17/V19 with conversion)
- **PLCSIM V18** for simulation

### Steps
1. **Import Project**:
   - Open TIA Portal → "Retrieve Project"
   - Select `Motor Forward-Reverse Control/TEST_PROJECT.ap18`
   - Choose destination folder → Retrieve

2. **Open Project**:
   - Open retrieved project in TIA Portal
   - Verify hardware configuration (CPU, I/O addresses)

3. **Simulate PLC**:
   - Menu: **Online** → **Simulation** → **Start**
   - PLCSIM window opens → Set to **RUN** mode

4. **Simulate HMI**:
   - In TIA Portal: Right-click HMI device → **Start Simulation**
   - WinCC Runtime opens → Test FORWARD/REVERSE/STOP buttons

5. **Monitor Logic**:
   - Open **Main [OB1]** in LAD editor
   - Enable **Monitoring** (glasses icon) to watch live I/O states

---

## Learning Outcomes
- ✅ TIA Portal V18 project creation and archive/retrieve workflow
- ✅ Ladder Logic (LAD) with interlocking (forward/reverse mutual exclusion)
- ✅ Seal-in (latching) logic for motor control
- ✅ PLC tag management and symbolic addressing
- ✅ WinCC HMI design: buttons, indicator lamps, tag binding
- ✅ PLC-HMI co-simulation with PLCSIM + WinCC Runtime
- ✅ Industrial motor control safety practices (interlocking)

---

## Project Structure
```
Project_1/
├── Motor Forward-Reverse Control/        # TIA Portal project folder
│   ├── TEST_PROJECT.ap18                 # Project archive (import via "Retrieve")
│   ├── System/                           # Compiled system data (PEData, etc.)
│   ├── Vci/                              # Version control info
│   ├── XRef/                             # Cross-reference database
│   ├── IM/                               # Index manager (search, HMI generates)
│   │   ├── HMI/                          # HMI device folders
│   │   ├── SearchIndex/                  # Search index files
│   │   └── SPL/                          # SPL options
│   └── AdditionalFiles/
│       └── PLCM/                         # PLCM archive
├── Img_1.jpg                             # Forward rung ladder logic
├── Img_2.jpg                             # Reverse rung ladder logic
├── Img_3.jpg                             # Stop rung ladder logic
├── Img_4.jpg                             # HMI screen design
├── Img_5.jpg                             # Tag table
├── Img_6.jpg                             # Co-simulation running
└── README.md
```

---

## Author
**Hadji Rayane**  
