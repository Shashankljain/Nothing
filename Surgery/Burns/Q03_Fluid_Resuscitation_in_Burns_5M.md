[[C8 - Burns]]

## Q3. Fluid resuscitation in burns (50% burns in 50 kg patient). — 5 Marks

### Definition & Objectives
- **Burn Fluid Resuscitation:** The administration of intravenous crystalloid fluids to restore intravascular volume, maintain organ perfusion, and prevent burn shock during the first 24–48 hours post-injury.
- Indicated in all adult burns **>20% TBSA** (and pediatric burns >10% TBSA).

---

### Resuscitation Formula (Parkland / Baxter Formula)
- **Standard Formula:** **Total Volume (mL) in 1st 24 Hours = 4 mL × Body Weight (kg) × % TBSA Burn**
- **Fluid of Choice:** **Ringer's Lactate (RL)** (Isotonic crystalloid; lactate buffers acidosis and prevents hyperchloremic acidosis seen with Normal Saline).

---

### Detailed Calculation for Specific Case: 50% TBSA Burn in 50 kg Patient

#### 1. Total 24-Hour Volume Calculation:
- Volume = 4 mL × 50 kg × 50 (% TBSA) = **10,000 mL (10 Liters) of Ringer's Lactate**

#### 2. Administration Schedule:
- **First 8 Hours (from time of injury):**
  - Administer **50% of total volume** = **5,000 mL**
  - Rate = 5,000 mL ÷ 8 hours = **625 mL/hr**
- **Next 16 Hours:**
  - Administer **remaining 50% of total volume** = **5,000 mL**
  - Rate = 5,000 mL ÷ 16 hours = **312.5 mL/hr**

---

### Flowchart: Burn Resuscitation Management Protocol
```mermaid
flowchart TD
classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[50% TBSA Burn in 50 kg Patient]:::primary --> B[Calculate Parkland Volume: 4 mL x 50 x 50 = 10,000 mL RL]:::primary
B --> C[Insert 2 Large-Bore IV Lines & Foley Catheter]:::warning
C --> D[First 8 Hours: Give 5,000 mL RL at 625 mL/hr]:::warning
D --> E[Next 16 Hours: Give 5,000 mL RL at 312.5 mL/hr]:::warning
E --> F{Monitor Urine Output}:::warning
F -->|Target: 0.5 - 1.0 mL/kg/hr| G[Maintain Current Rate]:::success
F -->|<0.5 mL/kg/hr| H[Increase Infusion Rate by 20-30%]:::danger
F -->|>1.0 mL/kg/hr| I[Decrease Infusion Rate by 20%]:::warning
```

---

### Monitoring & Endpoints of Resuscitation
1. **Urine Output (Gold Standard):**
   - Adult Target: **0.5–1.0 mL/kg/hr** (For 50 kg patient = **25–50 mL/hr**).
   - Electrical Burn Target: 1.0–1.5 mL/kg/hr (to clear myoglobinuria).
2. **Hemodynamic Targets:** Mean Arterial Pressure (MAP) ≥65 mmHg, Heart Rate <110/min, Sensorium normal, Hematocrit normalizing.

---

### Second 24 Hours Management (Day 2)
- Microvascular capillary leak resolves after 24 hours.
- Administer **Colloids (5% Albumin):** 0.3–0.5 mL × kg × % TBSA (for 50 kg/50% = 750–1250 mL albumin).
- Maintenance Crystalloid: D5W (5% Dextrose) to replace evaporative water loss.

---

### Mnemonic / Memory Palace
- **Mnemonic:** **F-L-U-I-D**
  - **F:** **F**our mL × Weight × % TBSA
  - **L:** **L**actated Ringer's is fluid of choice
  - **U:** **U**rine output target = 0.5 mL/kg/hr
  - **I:** **I**nitial 50% given in 8 hours
  - **D:** **D**ay 2 add albumin colloids

---

### Quick Revision
- Parkland formula for 50 kg patient with 50% burn = 10,000 mL RL in 24 hours.
- 5,000 mL in first 8 hours (625 mL/hr); 5,000 mL over next 16 hours (312.5 mL/hr).
- Fluid of choice: Ringer's Lactate.
- Monitor hourly urine output via Foley catheter (25–50 mL/hr target).

### One-Line Exam Opener
- *"Fluid resuscitation in a 50 kg patient with 50% TBSA burn requires 10,000 mL of Ringer's Lactate in the first 24 hours based on the Parkland formula, guided by hourly urine output."*

### Clinical Pearl
- Never adjust Parkland infusion rates based on BP alone; adjust fluid rate up or down by 20–30% hourly based strictly on **urine output**.

### Exam Trap
- **Mistake:** Calculating fluid timing starting from hospital arrival time.
- **Fact:** The 8-hour clock begins at the **time of burn occurrence**. Any elapsed pre-hospital time reduces the window over which the first half must be infused!
