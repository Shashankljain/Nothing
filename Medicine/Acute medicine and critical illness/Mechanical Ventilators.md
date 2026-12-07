[[C10-acute medicine and critical illness]]
# Mechanical Ventilators

**Exam Mark-Weightage Calibration:** **5 Marks / Answer Depth** _(Formatted for ~3 pages written answer reproduction under exam conditions with all mandatory subheadings, Obsidian-compatible Mermaid flowchart, diagram guides, dosage rules, exam trap, clinical pearl, and memory palace)._

---

## 1. Definition [⭐ High-Yield]

A **mechanical ventilator** is an advanced positive-pressure organ support device designed to partially or completely substitute spontaneous pulmonary ventilation, maintaining arterial oxygenation (PaO₂ ≥60 mmHg) and alveolar carbon dioxide clearance (PaCO₂ 35–45 mmHg) while reducing the metabolic work of breathing in critically ill patients [Davidson 1 p. 201, 202]. It delivers controlled mixtures of pressurized air and oxygen through an artificial airway—either invasively via an endotracheal/tracheostomy tube (Invasive Mechanical Ventilation) or non-invasively via a sealed facial mask (Non-Invasive Ventilation) [Davidson 1 p. 202, Kdt 2 p. 212].

---

## 2. Classification & Modes of Mechanical Ventilation [⭐ High-Yield]

Mechanical ventilators are categorized based on **interface type** and **breath delivery control mechanisms** [Davidson 1 p. 202]:

```
                            ┌──────────────────────────────────────────┐
                            │    CLASSIFICATION OF VENTILATOR MODES    │
                            └────────────────────┬─────────────────────┘
                                                 │
   ┌─────────────────────────────────────────────┴─────────────────────────────────────────────┐
   ▼                                                                                           ▼
┌──────────────────────────────┐                                            ┌──────────────────────────────┐
│ A. MANDATORY / CONTROLLED    │                                            │ B. SPONTANEOUS / SUPPORTED   │
│    MODES (Full Support)      │                                            │    MODES (Partial Support)   │
├──────────────────────────────┤                                            ├──────────────────────────────┤
│ 1. Volume Control (VCV / CMV)│                                            │ 1. Pressure Support (PSV):   │
│    • Fixed Tidal Volume (Vt) │                                            │    • Patient triggers breath;│
│    • Variable Peak Pressure  │                                            │      ventilator boosts flow   │
│ 2. Pressure Control (PCV):   │                                            │    • Used in weaning         │
│    • Fixed Peak Pressure     │                                            │ 2. Continuous Positive       │
│    • Variable Tidal Volume   │                                            │    Airway Pressure (CPAP):   │
│ 3. Synchronized Intermittent │                                            │    • Constant airway pressure│
│    Mandatory (SIMV):         │                                            │      throughout cycle        │
│    • Delivers set mandatory  │                                            │ 3. Bi-level Positive Airway  │
│      breaths + allows inter- │                                            │    Pressure (BiPAP / NIV):   │
│      spersed spontaneous     │                                            │    • High IPAP + Low EPAP    │
└──────────────────────────────┘                                            └──────────────────────────────┘
```

### A. Invasive Mandatory Modes (Full Support)

1. **Volume Control Ventilation (VCV) / Continuous Mandatory Ventilation (CMV):** The ventilator delivers a **preset Tidal Volume (Vt)** at a fixed rate, regardless of patient effort. Airway pressure varies according to total lung compliance [Davidson 1 p. 202].
2. **Pressure Control Ventilation (PCV):** The ventilator delivers air up to a **preset Peak Inspiratory Pressure (PIP)**for a set time duration. Delivered volume varies depending on lung resistance and compliance [Davidson 1 p. 202].
3. **Synchronized Intermittent Mandatory Ventilation (SIMV):** Delivers a preset number of mandatory volume- or pressure-controlled breaths synchronized with the patient's spontaneous breathing efforts, allowing unassisted or pressure-supported spontaneous breaths between cycles [Davidson 1 p. 202].

---

### B. Invasive & Non-Invasive Spontaneous Modes (Partial Support)

1. **Pressure Support Ventilation (PSV):** Every breath is patient-initiated (triggered); the ventilator supplies a preset positive pressure to assist inspiration, while the patient determines the rate, volume, and inspiratory time. This mode is the cornerstone of ventilator weaning [Davidson 1 p. 202, 204].
2. **Continuous Positive Airway Pressure (CPAP):** Maintains a constant continuous positive pressure (5–10 cmH₂O) throughout both inspiration and expiration during spontaneous breathing, recruiting atelectatic alveoli without assisting inspiratory effort [Davidson 1 p. 202].
3. **Bi-level Positive Airway Pressure (BiPAP / NIV):** Non-invasive support delivering two distinct pressure levels: a higher **Inspiratory Positive Airway Pressure (IPAP, 15–25 cmH₂O)** to offload respiratory muscles, and a lower **Expiratory Positive Airway Pressure (EPAP, 4–10 cmH₂O)** to maintain alveolar recruitment [Davidson 1 p. 202].

---

## 3. Working Mechanism & Physiological Principles (with Flowchart) [⭐ High-Yield]

### Working Sequence

1. **Triggering:** The ventilator senses patient effort via pressure or flow drops in the circuit (flow-triggering is preferred to reduce work of breathing) or initiates mandatory breaths based on a timer [Davidson 1 p. 202].
2. **Inspiratory Phase & Gas Delivery:** Positive pressure pushes gas into the central airways and alveoli, reversing the normal physiological negative-pressure intrapleural gradient [Davidson 1 p. 202].
3. **Cycling:** The transition from inspiration to expiration occurs when a set volume, pressure, time, or flow threshold is achieved [Davidson 1 p. 202].
4. **Expiratory Phase & PEEP Application:** Passive expiration occurs through elastic recoil of the chest wall. **Positive End-Expiratory Pressure (PEEP, 5–15 cmH₂O)** is maintained at the end of expiration to prevent end-expiratory alveolar collapse (**atelectotrauma**) and improve Functional Residual Capacity (FRC) [Davidson 1 p. 202, 204].

### Pathophysiology Flowchart

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px

A[Patient Respiratory Failure / High Work of Breathing]:::primary --> B[Triggering: Patient Flow Sensor / Timer Threshold]:::primary
B --> C[Positive Pressure Flow Delivery into Central Airways]:::warning

C --> D[Alveolar Expansion & Reversal of Intrapleural Pressure Gradient]:::warning
D --> E[Cycling Transition: Volume / Pressure / Time Target Reached]:::warning
E --> F[Passive Expiration via Elastic Recoil of Lung Parenchyma]:::danger

F --> G[Application of PEEP 5–15 cmH₂O at End-Expiration]:::success
G --> H[Prevention of Alveolar Collapse + ↑ FRC + Offloading Diaphragmatic Effort]:::success
```

---

## 4. Clinical Indications & Patient Selection [⭐ High-Yield]

1. **Acute Hypoxemic Respiratory Failure (Type I):** Severe arterial hypoxemia (**PaO₂ <60 mmHg / <8.0 kPa**) despite high-flow supplemental oxygen (e.g., Severe ARDS, lobar pneumonia, acute cardiogenic pulmonary edema) [Davidson 1 p. 190, 198, 202].
2. **Acute Hypercapnic Respiratory Failure (Type II):** Severe hypercapnia (**PaCO₂ >50 mmHg / >6.6 kPa**) with uncompensated respiratory acidosis (**pH <7.30 / H⁺ >50 nmol/L**) (e.g., acidotic COPD exacerbation, near-fatal asthma) [Davidson 1 p. 190, 202, 565].
3. **Loss of Airway Protection:** Inability to protect the tracheobronchial tree from aspiration due to depressed consciousness (**Glasgow Coma Scale score ≤8**), severe bulbar palsy, or trauma [Davidson 1 p. 194, 201].
4. **Neuromuscular Respiratory Exhaustion:** Impending diaphragmatic failure indicated by Vital Capacity **<15 mL/kg** or Maximum Inspiratory Pressure **<20 cmH₂O** (e.g., Guillain-Barré syndrome, Myasthenia gravis crisis) [Davidson 1 p. 201].

---

## 5. Initial Ventilator Settings & Parameters [⭐ High-Yield]

```
                     ┌──────────────────────────────────────────────┐
                     │     INITIAL VENTILATOR SETTINGS PROTOCOL     │
                     └──────┬───────────────────────────────────────┘
                            │
   ┌────────────────────────┼────────────────────────┬────────────────────────┐
   ▼                        ▼                        ▼                        ▼
┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────────┐
│ A. TIDAL VOLUME (Vt) │ │ B. PEEP & FiO₂       │ │ C. RESPIRATORY RATE  │ │ D. PLATEAU PRESSURE  │
│                      │ │    TARGETS           │ │    & I:E RATIO       │ │    SAFETY LIMIT      │
├──────────────────────┤ ├──────────────────────┤ ├──────────────────────┤ ├──────────────────────┤
│ • 6 mL/kg Predicted  │ │ • PEEP: 5–15 cmH₂O   │ │ • Rate: 12–20/min    │ │ • Plateau Pressure:  │
│   Body Weight (PBW)  │   (Recruits alveoli) │   (Adjusted for target│   Keep strictly      │
│   in ARDS / Lung     │ │ • FiO₂: Titrate to   │   PaCO₂ & pH >7.20)  │   <30 cmH₂O to prevent│
│   protective mode    │   achieve SaO₂       │ • I:E Ratio: 1:2     │   barotrauma /       │
│ • 8 mL/kg in normal  │   92% to 95%         │   (1:3 in asthma/COPD│   volutrauma         │
│   lung mechanics     │                      │   to prevent auto-PEEP│                      │
└──────────────────────┘ └──────────────────────┘ └──────────────────────┘ └──────────────────────┘
```

|Parameter|Standard Initial Setting|Target Objective / Safety Limit|Clinical Significance|
|:--|:--|:--|:--|
|**Tidal Volume (Vt)**[Davidson 1 p. 202]|**6 mL/kg Predicted Body Weight (PBW)**|Avoid overdistension|Prevents volutrauma in injured lungs [Davidson 1 p. 202, 204]|
|**PEEP** [Davidson 1 p. 202]|**5 to 15 cmH₂O**|Recruits atelectatic alveoli|Improves FRC and PaO₂ [Davidson 1 p. 202]|
|**FiO₂** [Davidson 1 p. 202]|**1.0 (100%) initially, then titrate**|Target SaO₂ 92–95%|Avoids hyperoxic tissue injury [Davidson 1 p. 202]|
|**Respiratory Rate**[Davidson 1 p. 202]|**12 to 20 breaths/min**|Maintain pH >7.20|Regulates minute ventilation and PaCO₂ [Davidson 1 p. 202]|
|**Plateau Pressure**[Davidson 1 p. 202]|Monitored during inspiratory hold|**Strictly <30 cmH₂O**|Prevents barotrauma [Davidson 1 p. 202, 204]|

---

## 6. Comparison Table: Volume Control Ventilation (VCV) vs. Pressure Control Ventilation (PCV) [⭐ High-Yield]

|Feature|Volume Control Ventilation (VCV)|Pressure Control Ventilation (PCV)|
|:--|:--|:--|
|**Primary Preset Variable**|**Tidal Volume (Vt)** is fixed [Davidson 1 p. 202]|**Peak Inspiratory Pressure (PIP)** is fixed [Davidson 1 p. 202]|
|**Variable Parameter**|Peak airway pressure varies with lung compliance|**Tidal volume varies** with changing compliance/resistance|
|**Flow Waveform**|Constant / Square flow delivery|Decelerating flow delivery (better gas distribution)|
|**Primary Indication**|Normal lung mechanics, drug overdose, postoperative|**Severe ARDS, low lung compliance, high peak pressures** [Davidson 1 p. 198, 202]|
|**Risk Profile**|Risk of **Barotrauma** if lung compliance worsens [Davidson 1 p. 204]|Risk of **Volutrauma / Hypoventilation** if compliance drops|

---

## 7. Pharmacotherapy Protocols (Dosage Rules for ICU Sedation & Paralysis) [⭐ High-Yield]

#### 1. Propofol (Short-Acting Sedative & Hypnotic Agent)

- **Name:** Propofol [Davidson 1 p. 202, 204, Kdt 2 p. 409, 410].
- **Mechanism of Action:** (KD Tripathi Textbook p. 409, 410; Davidson p. 204). Potentiates central **GABA-A receptor**-mediated neuronal inhibition, producing rapid sedation, hypnosis, and amnesia to facilitate endotracheal tube tolerance and eliminate ventilator dyssynchrony [Davidson 1 p. 204, Kdt 2 p. 409, 410].
    
    ```
    Propofol → Potentiates Central GABA-A Receptors → Enhances Cl⁻ Influx → Produces Rapid ICU Sedation & Tube Tolerance
    ```
    
- **Receptors Target:** Central GABA-A receptors [Kdt 2 p. 410].
- **Dose:**
    - **Induction:** **1.5 to 2.5 mg/kg IV bolus** [Kdt 2 p. 410].
    - **ICU Sedation Maintenance:** Subanaesthetic continuous IV infusion at **25 to 50 μg/kg/min** (0.3 to 3.0 mg/kg/hour), titrated to Richmond Agitation-Sedation Scale (RASS) score -1 to -2 [Davidson 1 p. 204, Kdt 2 p. 410].
- **Dosage / Route:** Continuous Intravenous (IV) infusion via dedicated line [Davidson 1 p. 204, Kdt 2 p. 410].
- **Frequency:** Continuous infusion [Davidson 1 p. 204].
- **Features:** Rapid onset (30 seconds) and short elimination half-life; ideal agent for daily sedation holds and extubation readiness testing [Davidson 1 p. 204, Kdt 2 p. 410].
- **Side Effects:** Hypotension (systemic vasodilation), bradycardia, respiratory depression, hypertriglyceridemia, and Propofol Infusion Syndrome (PRIS: metabolic acidosis, rhabdomyolysis, cardiac failure with prolonged high doses >5 mg/kg/hr) [Davidson 1 p. 204, Kdt 2 p. 410].
- **When to Start / Stop:** Initiate immediately upon endotracheal intubation; conduct daily "sedation breaks" to assess readiness for weaning [Davidson 1 p. 204].

#### 2. Midazolam (Water-Soluble Benzodiazepine Sedative)

- **Name:** Midazolam [Davidson 1 p. 204, Kdt 2 p. 411].
- **Mechanism of Action:** (KD Tripathi Textbook p. 411). Binds benzodiazepine receptors on GABA-A complex, increasing frequency of chloride channel opening, producing potent sedation, anxiolysis, and anterograde amnesia [Kdt 2 p. 411].
- **Receptors Target:** Benzodiazepine / GABA-A receptor complex [Kdt 2 p. 411].
- **Dose:** Continuous IV infusion at **0.02 to 0.1 mg/kg/hour** (1 to 5 mg/hour) [Kdt 2 p. 411].
- **Dosage / Route:** Intravenous (IV) continuous infusion [Kdt 2 p. 411].
- **Frequency:** Continuous infusion.
- **Features:** Water-soluble, non-irritating to veins; preferred when deep sedation or anticonvulsant activity is required [Kdt 2 p. 411].
- **Side Effects:** Hypotension, prolonged sedation (accumulates in adipose tissue and renal failure), delirium [Davidson 1 p. 204, Kdt 2 p. 411].
- **When to Start / Stop:** Use for deep sedation or when propofol is contraindicated; taper gradually to avoid withdrawal.

#### 3. Cisatracurium Besylate (Non-Depolarizing Neuromuscular Blocker)

- **Name:** Cisatracurium Besylate [Davidson 1 p. 202, 204, Kdt 2 p. 211].
- **Mechanism of Action:** Competitive antagonist at nicotinic acetylcholine receptors at the neuromuscular junction, eliminating patient respiratory effort and ventilator dyssynchrony [Davidson 1 p. 202, 204, Kdt 2 p. 211].
- **Dose:** **15 mg IV bolus**, followed by continuous IV infusion at **1 to 3 μg/kg/min** [Davidson 1 p. 202, 204].
- **Features:** Undergoes organ-independent Hofmann elimination (safe in hepatic and renal failure); reduces ventilator-induced lung injury (VILI) in severe ARDS [Davidson 1 p. 202, 204].

---

## 8. Complications of Mechanical Ventilation [⭐ High-Yield]

1. **Ventilator-Induced Lung Injury (VILI) [⭐ Core Pathologic Complication]:**
    - **Volutrauma:** Alveolar distension damage caused by high tidal volumes [Davidson 1 p. 204].
    - **Barotrauma:** Alveolar rupture leading to pneumothorax, pneumomediastinum, and subcutaneous emphysema caused by high plateau pressures (>30 cmH₂O) [Davidson 1 p. 200, 204].
    - **Atelectotrauma:** Shear-stress injury from cyclic opening and collapse of alveoli during tidal breathing [Davidson 1 p. 204].
    - **Biotrauma:** Systemic release of inflammatory cytokines (TNF-α, IL-6) triggered by alveolar mechanical stress [Davidson 1 p. 204].
2. **Ventilator-Associated Pneumonia (VAP):** Nosocomial pulmonary infection developing >48 hours post-intubation due to micro-aspiration of pooled secretions above the endotracheal cuff [Davidson 1 p. 198, 204].
3. **Hemodynamic Compromise:** High intrathoracic pressure decreases right atrial venous return (preload) and increases right ventricular afterload, causing hypotension [Davidson 1 p. 199, 202].
4. **ICU-Acquired Weakness:** Critical illness polyneuropathy and myopathy resulting from prolonged immobilization, steroid use, and neuromuscular blockade [Davidson 1 p. 204].

---

## 9. Weaning & Extubation Protocol [⭐ High-Yield]

```
                     ┌──────────────────────────────────────────────┐
                     │          WEANING & EXTUBATION PROTOCOL       │
                     └──────┬───────────────────────────────────────┘
                            │
   ┌────────────────────────┼────────────────────────┬────────────────────────┐
   ▼                        ▼                        ▼                        ▼
┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────────┐
│ A. WEANING READINESS │ │ B. SPONTANEOUS       │ │ C. RAPID SHALLOW     │ │ D. EXTUBATION        │
│    CRITERIA          │ │    BREATHING TRIAL   │ │    BREATHING INDEX   │ │    CRITERIA          │
├──────────────────────┤ ├──────────────────────┤ ├──────────────────────┤ ├──────────────────────┤
│ • Primary disease    │ │ • Lower support to   │ │ • RSBI = f ÷ Vt (L)  │ │ • Intact cough &     │
│   resolving          │   PSV 5–8 cmH₂O &      │ • RSBI <105          │   gag reflexes       │
│ • PaO₂/FiO₂ >200 on  │   PEEP 5 cmH₂O for     │   predicts successful│ • Minimal secretions │
│   PEEP ≤5 cmH₂O      │   30 to 120 minutes    │   extubation         │ • Hemodynamically    │
│ • Hemodynamic stability│ • Monitor for distress│ • RSBI >105          │   stable without     │
│ • Alert / RASS 0 to -1│  (RR >35, SpO₂ <90%)  │   indicates failure  │   vasopressors       │
└──────────────────────┘ └──────────────────────┘ └──────────────────────┘ └──────────────────────┘
```

1. **Daily Readiness Assessment:** Resolution of underlying illness, stable hemodynamics without vasopressors, adequate oxygenation (**PaO₂/FiO₂ >200 on PEEP ≤5 cmH₂O**), and intact conscious level [Davidson 1 p. 204].
2. **Spontaneous Breathing Trial (SBT):** Reduce ventilator support to minimal levels (Pressure Support 5–8 cmH₂O, PEEP 5 cmH₂O) or T-piece for 30–120 minutes while observing for distress [Davidson 1 p. 204].
3. **Rapid Shallow Breathing Index (RSBI):** Calculated as **Respiratory Rate (f) ÷ Tidal Volume in Liters (Vt)**. An **RSBI <105 breaths/min/L** indicates successful weaning potential, whereas **RSBI >105** indicates high likelihood of failure [Davidson 1 p. 204].
4. **Extubation:** Deflate endotracheal cuff and remove tube if the patient maintains a strong cough, minimal secretions, clear airway patency, and intact bulbar reflexes [Davidson 1 p. 204].

---

## 10. Clinical Pearl

> **Clinical Pearl:** Always maintain a strict **Lung-Protective Ventilation Strategy** when setting up a mechanical ventilator! Setting a low tidal volume of **6 mL/kg Predicted Body Weight (PBW)** and keeping the **Plateau Pressure <30 cmH₂O** reduces volutrauma and barotrauma, significantly lowering ICU mortality in severe ARDS [Davidson 1 p. 202, 204]!

---

## 11. Exam Trap

### Exam Trap

- **The Mix-Up:** Calculating ventilator Tidal Volume based on the patient's _actual total body weight_ instead of _Predicted Body Weight (PBW)_.
- **Distinguishing Fact:** Actual body weight in obese patients reflects adipose tissue, NOT lung parenchyma volume. Setting tidal volumes using actual weight causes massive alveolar overdistension (**volutrauma**) and acute barotrauma [Davidson 1 p. 202, 204].
- **Resolution:** **Always calculate Predicted Body Weight (PBW) based on height and biological sex** before setting initial tidal volume targets (6 mL/kg PBW) [Davidson 1 p. 202]!

---

## 12. Diagram Guide

### Diagram 1 : The Mechanical Ventilator Waveform Screen

_(Reference in text: See Section 2 & 5 - Settings & Modes)_

- **Type:** Clinical Ventilator Display Schema.
- **Outline Shape to Draw:** Dual-graph trace showing Pressure-Time and Flow-Time curves.
- **Labels in Order:**
    1. **Peak Inspiratory Pressure (PIP):** Maximum pressure during inspiration.
    2. **Plateau Pressure:** Pressure during inspiratory hold (Must remain <30 cmH₂O).
    3. **PEEP Level:** Baseline positive pressure maintained during expiration (5–15 cmH₂O).
    4. **Expiratory Flow Curve:** Decelerating return to baseline.
- **Extra Mark Annotation:** _"Plateau pressure reflects true static alveolar compliance; maintaining plateau pressure <30 cmH₂O prevents barotrauma."_.

---

### Diagram 2 : The Spectrum of Ventilator-Induced Lung Injury (VILI)

_(Reference in text: See Section 8 - Complications)_

- **Type:** Pathophysiological Mechanisms Diagram.
- **Outline Shape to Draw:** 4 interconnected boxes displaying mechanisms of VILI.
- **Labels in Order:**
    1. **Volutrauma:** High Tidal Volume (>8–10 mL/kg) → Overdistension.
    2. **Barotrauma:** High Plateau Pressure (>30 cmH₂O) → Pneumothorax.
    3. **Atelectotrauma:** Absence of PEEP → Cyclic collapse and shear stress.
    4. **Biotrauma:** Systemic cytokine release (TNF-α, IL-6) → Multi-organ failure.
- **Extra Mark Annotation:** _"Low tidal volumes (6 mL/kg PBW) and adequate PEEP prevent the four mechanisms of ventilator-induced lung injury."_.

---

## 13. Mnemonic / Memory Palace

### Mnemonic for Indications & Settings of Mechanical Ventilation: "P-R-O-T-E-C-T" [⭐ High-Yield]

- **P** — **P**EEP elevated (5–15 cmH₂O) to recruit alveoli [Davidson 1 p. 202]
- **R** — **R**ate set to 12–20 breaths/min to target pH >7.20 [Davidson 1 p. 202]
- **O** — **O**xygen FiO₂ titrated for SaO₂ 92–95% [Davidson 1 p. 202]
- **T** — **T**idal volume LOW (6 mL/kg Predicted Body Weight) [Davidson 1 p. 202]
- **E** — **E**xtubation evaluation via Rapid Shallow Breathing Index (RSBI <105) [Davidson 1 p. 204]
- **C** — **C**omplication prevention (Keep Plateau Pressure <30 cmH₂O) [Davidson 1 p. 202, 204]
- **T** — **T**ube tolerance sedation with Propofol infusion (25–50 μg/kg/min) [Davidson 1 p. 204, Kdt 2 p. 410]

### Memory Palace: "The ICU Ventilator Suite"

Visualize walking through 3 loci in an intensive care room:

1. **Locus 1 (The Mechanical Console):** A digital ventilator screen displaying **Volume Control Mode**, showing a target **Tidal Volume = 420 mL** (6 mL/kg PBW), **PEEP = 10 cmH₂O**, and a green safety light indicating **Plateau Pressure = 24 cmH₂O** (<30 cmH₂O).
2. **Locus 2 (The Sedation Pump):** A syringe driver infusing clear **Propofol (25 μg/kg/min)** to maintain a calm, tube-tolerant patient (**RASS score -1**).
3. **Locus 3 (The Weaning Monitor):** A digital clipboard calculating **RSBI = 65** (<105 breaths/min/L) during a **30-minute Spontaneous Breathing Trial**, signaling successful extubation readiness.

---

## 14. Quick Revision

- **Definition:** Positive-pressure organ support modality delivering controlled gas exchange to relieve respiratory failure [Davidson 1 p. 201, 202].
- **Mandatory vs Spontaneous Modes:** Volume Control (VCV) and Pressure Control (PCV) provide full support; Pressure Support (PSV) and BiPAP provide partial support [Davidson 1 p. 202].
- **Core Protective Settings:** **Tidal volume 6 mL/kg PBW**, **PEEP 5–15 cmH₂O**, and **Plateau pressure <30 cmH₂O**[Davidson 1 p. 202, 204].
- **First-Line Sedative:** **Propofol continuous IV infusion** (25–50 μg/kg/min) [Davidson 1 p. 204, Kdt 2 p. 410].
- **Weaning Indicator:** **Rapid Shallow Breathing Index (RSBI) <105 breaths/min/L** during a spontaneous breathing trial [Davidson 1 p. 204].

---

## 15. One-Line Exam Opener

> **A mechanical ventilator is an advanced positive-pressure organ support device that assists or replaces spontaneous breathing in acute hypoxemic or hypercapnic respiratory failure, operated via volume- or pressure-controlled modes using lung-protective targets (6 mL/kg predicted body weight tidal volume, plateau pressure <30 cmH₂O, and PEEP), managed alongside propofol sedation and systematic weaning protocols.**

---

💡 _Next steps: Would you like to review practice exam questions on ventilator mode selection and trouble-shooting high-pressure alarms, or explore a high-yield study set on ICU critical care medicine?_