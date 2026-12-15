[[C9- newborn care]]
#(Mark-Weightage Calibration: 5 Marks)

# Newborn Resuscitation (Neonatal Resuscitation Protocol) [⭐ High-Yield]

---

### 1. Definition [⭐ High-Yield]

- **Neonatal Resuscitation**: Neonatal resuscitation is a standardized series of emergency physiological and medical procedures performed immediately at birth to establish adequate alveolar ventilation, inflation, and systemic circulation in a newborn who fails to initiate spontaneous, effective breathing.
- **The "Golden Minute"**: The first **60 seconds** after birth, during which initial assessment, drying, warming, positioning, airway clearing, and tactile stimulation must be completed, and positive pressure ventilation (PPV) initiated if the infant remains non-breathing or apneic.
- **Primary vs. Secondary Apnea**:
    - _Primary Apnea_: Brief period of rapid breathing followed by cessation of respiration; heart rate falls but neuromuscular tone is preserved; baby **responds to tactile stimulation**.
    - _Secondary Apnea_: Continued hypoxia causes deep gasping followed by secondary apnea; heart rate and blood pressure drop continuously; baby is limp and **does NOT respond to tactile stimulation**, requiring immediate **Positive Pressure Ventilation (PPV)**.

---

### 2. Initial Assessment & Pre-Birth Questions [⭐ High-Yield]

#### A. Four Pre-Birth Questions (Anticipation & Preparation)

Before delivery, the resuscitation team must review:

1. **What is the expected gestational age?**
2. **Is the amniotic fluid clear?** (Presence of meconium-stained liquor)
3. **Are there any maternal or fetal risk factors present?**
4. **What is the umbilical cord management plan?**

#### B. Three Rapid Assessment Questions at Birth

Immediately at delivery, evaluate three parameters:

1. **Term gestation?**
2. **Good muscle tone?** (Flexed posture and active movements)
3. **Breathing or crying?**

> **Decision Rule**: If the answer to all 3 questions is **"YES"**, the baby stays with the mother for routine care (warmth, drying, skin-to-skin contact, cord clamping delayed 30–60s). If **"NO"** to any question, move immediately to the **Initial Steps** of resuscitation under a radiant warmer.

---

### 3. Pathophysiology Flowchart of Perinatal Asphyxia [⭐ High-Yield]

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[Perinatal Hypoxia / Interrupted Uteroplacental Blood Flow]:::primary --> B[Primary Apnea: Respiration Ceases, Mild Drop in HR]:::warning
B -->|Tactile Stimulation Fails| C[Secondary Apnea: Deep Gasping -> Apnea, Flaccidity, Severe Bradycardia]:::danger

C --> D[Alveolar Fluid Retention & Persistence of High Pulmonary Vascular Resistance PVR]:::danger
D --> E[Right-to-Left Shunting via Ductus Arteriosus & Foramen Ovale]:::danger

E --> F[Severe Systemic Hypoxemia, Acidosis, & Myocardial Depression]:::danger
F --> G[Indication for Immediate Positive Pressure Ventilation PPV & Cardiac Support]:::success
```

---

### 4. Neonatal Resuscitation Algorithm (Step-by-Step TABC Protocol) [⭐ High-Yield]

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[Birth: Term? Tone? Crying?]:::primary -->|No to Any| B[Golden Minute: Warm, Position, Clear Airway, Dry, Stimulate]:::warning

B --> C{Assess HR & Respiration at 60 sec}:::primary
C -->|HR >=100 & Breathing| D[Routine Care / Oxygen / CPAP if Labored]:::success
C -->|Apnea / Gasping OR HR <100 bpm| E[Positive Pressure Ventilation PPV for 30 sec]:::danger

E --> F{Assess HR after 30 sec PPV}:::primary
F -->|HR >=100 bpm| G[Post-Resuscitation Care]:::success
F -->|HR 60 to 99 bpm| H[Check Chest Rise -> Perform MR SOPA Corrective Steps]:::warning
F -->|HR <60 bpm| I[Intubate + Chest Compressions 3:1 with 100% O2 for 60 sec]:::danger

I --> J{Assess HR after 60 sec CC}:::primary
J -->|HR <60 bpm| K[IV Epinephrine 1:10,000 0.2 mL/kg via Umbilical Vein]:::danger
J -->|HR >=60 bpm| L[Discontinue Compressions, Continue PPV]:::success
```

#### Step 1: Initial Steps (Golden Minute — First 60 Seconds) [⭐ High-Yield]

1. **Provide Warmth**: Place infant under an overhead radiant warmer.
2. **Position Airway**: Place on back with head in slight extension (**"Sniffing Position"**); elevate shoulders by 2 to 3 cm using a rolled towel.
3. **Clear Airway (If Necessary)**: Wipe or suction mouth first, then nose (**"M" before "N"**) using a bulb syringe or suction catheter (pressure **80 to 100 mmHg / 100 to 130 cm H₂O**). _(Routine suctioning in clear, vigorous infants is discontinued)_.
4. **Dry & Remove Wet Linen**: Thoroughly dry body and head to prevent evaporative heat loss.
5. **Tactile Stimulation**: Gentle rubbing of the back or flicking the soles of the feet.

#### Step 2: Positive Pressure Ventilation (PPV) [⭐ High-Yield]

- **Indications**: Apnea, gasping respiration, OR heart rate **<100 beats/min** after initial steps.
- **Equipment & Size**: Self-inflating resuscitation bag (volume **240 to 750 mL**) with an appropriately sized face mask covering mouth and nose (sparing eyes).
- **Ventilation Rate**: **40 to 60 breaths/min** (Rhythm: _"Squeeze, two, three..."_).
- **Inflation Pressures**:
    - _First Breath Pressure_: **30 to 40 cm H₂O** (higher pressure required to open fluid-filled, non-compliant alveoli).
    - _Subsequent Breaths_: **15 to 20 cm H₂O** (prevents barotrauma and alveolar rupture).
- **Oxygen Concentration (FiO₂)**:
    - _Term Neonates (≥35 weeks GA)_: Start PPV with **Room Air (21% O₂)**.
    - _Preterm Neonates (<35 weeks GA)_: Start PPV with **21% to 30% O₂** and titrate based on pulse oximetry target saturations.

#### Targeted Pre-Ductal (Right Hand) SpO₂ Saturations [⭐ High-Yield]

|Time Post-Birth [⭐ High-Yield]|Target SpO₂ (%) [⭐ High-Yield]|
|:--|:--|
|**1 Minute**|**60% to 65%**|
|**2 Minutes**|**65% to 70%**|
|**3 Minutes**|**70% to 75%**|
|**4 Minutes**|**75% to 80%**|
|**5 Minutes**|**80% to 85%**|
|**10 Minutes**|**85% to 95%**|

#### Step 3: Ventilation Corrective Steps — MR SOPA [⭐ High-Yield]

If heart rate remains **<100 bpm** or chest is not rising during PPV, perform **MR SOPA** in sequence:

|Step Letter [⭐ High-Yield]|Corrective Action [⭐ High-Yield]|Clinical Technique / Adjustment [⭐ High-Yield]|
|:--|:--|:--|
|**M** [⭐ High-Yield]|**Mask Repositioning**|Re-apply face mask to establish an airtight seal over mouth and nose.|
|**R** [⭐ High-Yield]|**Readjust Head Position**|Reposition head into sniffing position (slight extension).|
|**S** [⭐ High-Yield]|**Suction Airway**|Clear secretions from mouth and nose using bulb syringe or suction.|
|**O** [⭐ High-Yield]|**Open Mouth**|Open mouth slightly and lift jaw forward.|
|**P** [⭐ High-Yield]|**Pressure Increase**|Increase PIP in steps of 5 cm H₂O (max 40 cm H₂O) until visible chest rise occurs.|
|**A** [⭐ High-Yield]|**Alternate Airway**|Insert Endotracheal Tube (ETT) or Laryngeal Mask Airway (LMA).|

#### Step 4: Chest Compressions (CC) [⭐ High-Yield]

- **Indication**: Heart rate **<60 beats/min** despite **30 seconds of effective PPV** that produces chest movement.
- **Technique**: **Two-Thumb Technique** (preferred over two-finger method) where thumbs compress the lower third of the sternum (just below intermammary line) with fingers encircling the torso.
- **Depth & Ratio**:
    - Compress sternum to **one-third (1/3rd) of the anteroposterior (AP) chest diameter**.
    - **Compression-to-Ventilation Ratio = 3 : 1** (90 compressions + 30 breaths = **120 total events/min**).
- **Oxygen**: Increase FiO₂ to **100% O₂** during chest compressions.

#### Step 5: Advanced Airways (Endotracheal Intubation Cut-Offs) [⭐ High-Yield]

|Weight (kg) [⭐ High-Yield]|Gestational Age (Weeks) [⭐ High-Yield]|ETT Inner Diameter (mm) [⭐ High-Yield]|Laryngoscope Blade Size [⭐ High-Yield]|
|:--|:--|:--|:--|
|**<1.0 kg**|**<28 weeks**|**2.5 mm**|Size 00 / 0 (Straight Miller)|
|**1.0 to 2.0 kg**|**28 to 34 weeks**|**3.0 mm**|Size 0 (Straight Miller)|
|**2.0 to 3.0 kg**|**34 to 38 weeks**|**3.5 mm**|Size 1 (Straight Miller)|
|**>3.0 kg**|**>38 weeks**|**4.0 mm**|Size 1 (Straight Miller)|

_(Insertion Depth Formula: **Naso-Tragal Length [NTL] + 1 cm** or Weight in kg + 6 cm)_.

---

### 5. Assessment Tools: APGAR Score [⭐ High-Yield]

Evaluated at **1 minute** and **5 minutes** after birth to assess overall physiological transition. _(Note: APGAR score is NOT used to guide initial resuscitation decisions!)_.

|Sign [⭐ High-Yield]|Score 0 [⭐ High-Yield]|Score 1 [⭐ High-Yield]|Score 2 [⭐ High-Yield]|
|:--|:--|:--|:--|
|**A - Appearance (Color)**|Blue or pale all over|Body pink, extremities blue (Acrocyanosis)|Completely pink all over|
|**P - Pulse (Heart Rate)**|Absent (Nil)|Slow (<100 beats/min)|Normal (**>100 beats/min**)|
|**G - Grimace (Reflex)**|No response|Grimace / weak response|Cough, sneeze, or vigorous cry|
|**A - Activity (Muscle Tone)**|Limp (Flaccid)|Some flexion of extremities|Active flexed movements|
|**R - Respiration (Effort)**|Absent|Irregular, slow gasping|Good strong cry|

- **Interpretation**: **7 to 10** = Normal/Healthy; **4 to 6** = Moderate Asphyxia; **0 to 3** = Severe Asphyxia.

---

### DOSAGE RULE: Resuscitation Pharmacotherapy Table

|Name [⭐ High-Yield]|Mechanism of Action (Textbook Page) [⭐ High-Yield]|Dose [⭐ High-Yield]|Dosage / Route [⭐ High-Yield]|Frequency [⭐ High-Yield]|Features & Monitoring [⭐ High-Yield]|Side Effects [⭐ High-Yield]|When to Start / Stop [⭐ High-Yield]|
|:--|:--|:--|:--|:--|:--|:--|:--|
|**Epinephrine (Adrenaline 1:10,000)**|Alpha-1 vasoconstriction increases coronary perfusion; Beta-1 inotropic/chronotropic cardiac stimulation _(OP Ghai p.126; Marrow p.8)_|**0.2 mL/kg**(0.02 mg/kg) of 1:10,000 solution _(Range: 0.1–0.3 mL/kg)_|**IV via Umbilical Vein**(preferred); ET route (0.5–1 mL/kg) if no IV access|Repeat **every 3 to 5 minutes**if HR remains <60 bpm|Flushed with 3 mL normal saline; monitor cardiac rhythm|Tachycardia, arrhythmias, severe hypertension|**Start**: HR <60 bpm after 30s PPV + 60s CC. **Stop**: When HR ≥60 bpm.|
|**Normal Saline (0.9% NaCl)**|Isotonic crystalloid volume expander; restores intravascular volume and tissue perfusion _(OP Ghai p.126; Marrow p.7)_|**10 mL/kg**|Slow IV push via Umbilical Vein over 5–10 minutes|Single bolus; repeat once if shock persists|Indicated for acute blood loss (placental abruption, cord tear) or hypovolemic shock|Fluid overload, pulmonary edema, IVH in preterms|**Start**: Signs of hypovolemic shock or blood loss. **Stop**: Single/double bolus.|

---

### Clinical Pearl

> **Establishing adequate positive pressure ventilation (PPV) to inflate the lungs is the single most critical and effective step in neonatal resuscitation.** Over 90% of asphyxiated neonates respond promptly to effective PPV alone with a rapid surge in heart rate, rendering chest compressions and epinephrine unnecessary in the vast majority of cases.

---

### Exam Trap

- **The Mix-up**: Performing **Bag-and-Mask Ventilation** in a neonate born with **Congenital Diaphragmatic Hernia (CDH)**.
- **Distinguishing Fact**: **Bag-and-mask ventilation is STRICTLY CONTRAINDICATED in Congenital Diaphragmatic Hernia.** Forcing air via mask inflates the herniated abdominal bowel loops inside the thoracic cavity, causing rapid lung compression, mediastinal shift, and fatal respiratory failure. Neonates with CDH who fail to breathe must be **intubated immediately**.

---

### Diagram Guide: Visual Reference

### Diagram 1: Two-Thumb Technique for Neonatal Chest Compressions

(Cross-reference in text: "See Diagram 1 for chest compression technique.")

- **Type**: Clinical procedural diagram.
- **Outline shape to draw**: Infant torso with two thumbs positioned over the lower third of the sternum.
- **Labels in order**:
    1. **Lower 1/3rd of Sternum**: Placement site just above the xiphoid process.
    2. **Two Thumbs**: Placed side-by-side or overlapping over the sternum.
    3. **Encircling Fingers**: Hands supporting the infant's back.
- **Arrows/connections**: Vertical Compression Downward → Depresses Sternum 1/3rd AP Diameter → Relieves Pressure for Complete Recoil.
- **Extra Mark Annotation**: 3:1 ratio provides 90 compressions and 30 ventilations per minute (120 events/min).

### Diagram 2: Position of Head for Airway Opening ("Sniffing Position")

(Cross-reference in text: "See Diagram 2 for sniffing position.")

- **Type**: Anatomical positioning diagram.
- **Outline shape to draw**: Sagittal profile of infant head and neck showing shoulder roll placement.
- **Labels in order**:
    1. **Rolled Towel Under Shoulders**: Elevates shoulders by 2 to 3 cm.
    2. **Slight Neck Extension ("Sniffing Position")**: Aligns pharyngeal and laryngeal axes.
    3. **Incorrect Positions**: Hyperextension (closes airway) and Flexion (chokes airway) marked with red crosses.
- **Arrows/connections**: Shoulder Roll → Slight Extension → Patent Airway Alignment.
- **Extra Mark Annotation**: Avoid hyperextension or flexion as both exacerbate upper airway obstruction in neonates.

---

### 6. Complications & Post-Resuscitation Care [⭐ High-Yield]

- **Pulmonary Complications**: Pneumothorax, air leak syndromes, and pulmonary hemorrhage secondary to high inflation pressures.
- **Hyperoxic Retinal & Tissue Injury**: Uncontrolled 100% oxygen usage in preterms induces free radical damage, worsening **Retinopathy of Prematurity (ROP)** and Bronchopulmonary Dysplasia (BPD).
- **Hypoxic Ischemic Encephalopathy (HIE)**: Multi-organ dysfunction requiring monitoring of blood glucose (75–100 mg/dL), electrolytes, and therapeutic hypothermia (33.5°C to 34.5°C for 72 hours) in term infants with Stage 2/3 HIE.

---

### 7. Mnemonic / Memory Palace [⭐ High-Yield]

#### Mnemonic 1: M-R-S-O-P-A (Corrective Ventilation Steps)

- **M** - **Mask Repositioning**: Re-establish airtight facial seal
- **R** - **Readjust Head**: Place in sniffing position
- **S** - **Suction Airway**: Clear mouth then nose
- **O** - **Open Mouth**: Lift jaw and open mouth slightly
- **P** - **Pressure Increase**: Elevate PIP in steps of 5 cm H₂O (max 40)
- **A** - **Alternate Airway**: Intubate with ETT or place LMA

#### Mnemonic 2: T-A-B-C (Core Resuscitation Sequence)

- **T** - **Temperature**: Provide warmth under radiant warmer
- **A** - **Airway**: Position in sniffing posture and clear secretions
- **B** - **Breathing**: Initiate PPV for apnea or HR <100 bpm
- **C** - **Circulation**: Start chest compressions (3:1 ratio) for HR <60 bpm

---

### Quick Revision

- **The Golden Minute**: First 60 seconds to complete initial steps and start PPV if apneic or HR <100 bpm.
- **Initial Steps (TABC)**: Warmth, sniffing position, suction mouth then nose ("M" before "N"), dry, and tactile stimulation.
- **PPV Parameters**: Rate 40–60/min; starting pressure 30–40 cm H₂O (subsequent 15–20); room air (21% O₂) for term infants.
- **Chest Compressions**: Indicated if HR <60 bpm after 30s effective PPV; **2-thumb technique**, **3:1 ratio** (90 CC + 30 PPV = 120 events/min) with **100% O₂**.
- **Epinephrine**: Given IV (1:10,000 solution) at **0.2 mL/kg** if HR <60 bpm despite 30s PPV + 60s CC.

---

### One-Line Exam Opener

- **Neonatal resuscitation is an emergency step-by-step physiological protocol executed within the "Golden Minute" at birth—focusing primarily on establishing effective alveolar ventilation via positive pressure ventilation (PPV at 40–60 breaths/min), supported by chest compressions at a 3:1 ratio for heart rate <60 bpm, and IV epinephrine (0.2 mL/kg of 1:10,000) for persistent severe bradycardia.**

---

🧩 I could create a clinical case-based quiz on neonatal resuscitation scenarios and APGAR scoring to help test your recall before the exam.