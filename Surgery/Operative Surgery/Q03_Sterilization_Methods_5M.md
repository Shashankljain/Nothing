[[C55 - Operative Surgery]]

## Q3. Sterilization Methods (for Surgical Instruments) — 5 Marks

### One-Line Exam Opener
Sterilization is the complete destruction of all viable microorganisms including spores, executed via physical methods (heat, radiation) or chemical agents (gas, liquids) tailored to instrument material.

### Definition & Classification
- **Sterilization** achieves an absolute level of sterility (Sterility Assurance Level ≤10⁻⁶).
- Classified into **Physical** and **Chemical** methods based on physical state and thermal tolerance of items.

### Summary Comparison Table of Methods
| Method | Agent / Condition | Mechanism | Primary Applications | Biological Indicator |
| :--- | :--- | :--- | :--- | :--- |
| **Autoclave (Moist Heat)** | Steam at 121°C, 15 psi, 15–20 min | Protein coagulation & denaturation | Metallic instruments, drapes, gowns, glass | *Geobacillus stearothermophilus* |
| **Hot Air Oven (Dry Heat)** | Hot air at 160°C for 2 hours | Protein oxidation & desiccation | Glass syringes, oils, powders, bone drills | *Bacillus atrophaeus* |
| **Ethylene Oxide (EtO Gas)** | EtO gas 45–55°C, 2–5 h + aeration | Alkylation of DNA/RNA & proteins | Heat-sensitive optics, plastics, pacemakers | *Bacillus atrophaeus* |
| **Gas Plasma** | H₂O₂ plasma at 45–50°C, 45 min | Free radical oxidation | Endoscopes, delicate power cables | *Geobacillus stearothermophilus* |
| **Glutaraldehyde (2%)** | 2% Buffered liquid Cidex (10 h) | Alkylation of cell wall/nucleic acid | Flexible fiberoptic endoscopes (high-level disinfection) | *Clostridium sporogenes* |
| **Ionizing Radiation** | Gamma rays / Electron beam | DNA strand breakage | Single-use disposable syringes, sutures, gloves | *Bacillus pumilus* |

### Flowchart: Instrument Sterilization Selection Algorithm
```mermaid
flowchart TD
classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px

A[Surgical Instrument to Sterilize] :::primary --> B{Heat & Moisture Tolerant?} :::warning
B -->|Yes| C[Autoclave 121°C, 15 psi, 20 min] :::success
B -->|No| D{Lumen / Optical Fiber Device?} :::warning
D -->|Optics / Plastics| E[Ethylene Oxide / Gas Plasma / 2% Glutaraldehyde] :::success
D -->|Anhydrous Oils / Glass| F[Hot Air Oven 160°C for 2 hours] :::success
```

### Clinical Pearl
- **2% Glutaraldehyde (Cidex)** achieves *disinfection* in 20 minutes, but requires **10 hours of immersion** for true *sterilization* (sporicidal action).

### Exam Trap
- Boiling water (100°C for 20 min) is **not** a sterilization method—it is only high-level disinfection because it fails to kill bacterial endospores (e.g. *Clostridium tetani*).

### Mnemonic / Memory Palace
- **P-C-H-G**: **P**hysical (Steam), **C**hemical (EtO), **H**ot air (Oven), **G**as plasma (H₂O₂).
- *Memory Palace:* A surgical tray sorting room—metal forceps go into the steam chamber, fine laparoscopes into the gas unit, and glass vials into the dry oven.

---

### Quick Revision
- Autoclave = choice for metal/linen (121°C, 15 psi, 20 min).
- Hot Air Oven = for glass/oils (160°C, 2 hours).
- Gas / Plasma = for heat-labile optics & plastics.
- Ionizing Gamma Radiation = for mass commercial disposable sutures/catheters.
