[[C7-Nutrition]]
# WHO Classification of Undernutrition and 10 Steps of Management of SAM [⭐ High-Yield]

---

### 1. Definition [⭐ High-Yield]

- **Undernutrition**: Undernutrition is a clinical state resulting from inadequate intake, poor absorption, or excessive loss of essential macronutrients and micronutrients, manifesting as wasting, stunting, underweight, or clinical syndromes such as Marasmus and Kwashiorkor.
- **Severe Acute Malnutrition (SAM)**: Defined by the World Health Organization (WHO) and UNICEF in children aged **6 to 59 months** as the presence of **any ONE** of the following three diagnostic criteria:
    1. **Severe Wasting**: Weight-for-Height / Length **<-3 Standard Deviations (<-3 SDS)** on standard WHO child growth charts.
    2. **Bipedal Edema**: Symmetrical pitting edema involving both feet and lower legs (Edematous SAM / Kwashiorkor).
    3. **Mid-Upper Arm Circumference (MUAC)**: **<11.5 cm (<115 mm)** in children aged 6 to 59 months.

---

### 2. WHO Classification of Undernutrition Types [⭐ High-Yield]

The WHO classifies childhood undernutrition into three distinct anthropometric categories based on Z-scores / Standard Deviation Scores (SDS) relative to the WHO Child Growth Standards median reference:

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[WHO Classification of Undernutrition]:::primary --> B1[1. Wasting Low Weight-for-Height]:::danger
A --> B2[2. Stunting Low Height-for-Age]:::warning
A --> B3[3. Underweight Low Weight-for-Age]:::primary

B1 --> C1[Indicates Acute Malnutrition<br>Moderate: -2 to -3 SDS<br>Severe: <-3 SDS]:::danger
B2 --> C2[Indicates Chronic Malnutrition<br>Moderate: -2 to -3 SDS<br>Severe: <-3 SDS]:::warning
B3 --> C3[Composite Growth Deficit<br>Moderate: -2 to -3 SDS<br>Severe: <-3 SDS]:::primary
```

#### Detailed WHO Anthropometric Matrix [⭐ High-Yield]

|Undernutrition Type|Anthropometric Parameter|Physiological Implication|Moderate Category (-2 to -3 SDS)|Severe Category (<-3 SDS)|
|:--|:--|:--|:--|:--|
|**Wasting** [⭐ High-Yield]|**Low Weight-for-Height / Length**|Indicates **acute severe weight loss**or recent severe illness|Moderate Wasting (-2 SDS to -3 SDS)|**Severe Wasting (<-3 SDS)**|
|**Stunting** [⭐ High-Yield]|**Low Height-for-Age / Length-for-Age**|Indicates **chronic long-term growth failure** and deprivation|Moderate Stunting (-2 SDS to -3 SDS)|**Severe Stunting (<-3 SDS)**|
|**Underweight**[⭐ High-Yield]|**Low Weight-for-Age**|**Composite index** reflecting wasting, stunting, or both|Moderate Underweight (-2 SDS to -3 SDS)|**Severe Underweight (<-3 SDS)**|

---

### 3. Pathophysiology of Reductive Adaptation in SAM [⭐ High-Yield]

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[Severe Nutrient Starvation]:::primary --> B[Reductive Adaptation: Downregulation of Cellular Metabolism]:::danger
B --> C1[Membrane Na+/K+ Pump Failure -> Intracellular Na+ Accumulation & Total Body K+/Mg2+ Loss]:::danger
B --> C2[Immune System Collapse -> Occult Systemic Infections Without Fever]:::danger
B --> C3[Myocardial Atrophy & Reduced Renal Concentrating Capacity]:::warning
C1 --> D[High Risk of Fluid Overload Heart Failure & Refeeding Syndrome]:::danger
D --> E[Correction via WHO 10-Step Stabilization Protocol]:::success
```

- **Reductive Adaptation**: In severe acute malnutrition, cellular activities slow down to conserve minimal basal energy.
- Membrane Na⁺/K⁺ ATPase pumps fail, causing intracellular sodium accretion and severe total body potassium and magnesium depletion.
- Immune defenses collapse, leading to occult systemic bacteremia without classic fever or leukocytosis.

---

### 4. The Ten Steps of Management of Severe Acute Malnutrition (SAM) [⭐ High-Yield]

Hospitalized inpatient management of complicated SAM follows the **WHO 10-Step Protocol**, divided into two consecutive phases over a 2 to 6 week period:

1. **Stabilization Phase (Days 1 to 7)**: Focuses on restoring metabolic homeostasis, treating acute complications, and initiating cautious feeding (Steps 1 to 7).
2. **Rehabilitation Phase (Weeks 2 to 6)**: Focuses on aggressive catch-up growth, tissue rebuilding, and sensory stimulation (Steps 8 to 10).

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[WHO 10-Step Inpatient Management of SAM]:::primary --> B1[Phase 1: Stabilization Days 1-7]:::danger
A --> B2[Phase 2: Rehabilitation Weeks 2-6]:::success

B1 --> C1[Step 1: Treat/Prevent Hypoglycemia Blood glucose <54 mg/dL]:::danger
B1 --> C2[Step 2: Treat/Prevent Hypothermia Axillary temp <35.0°C]:::danger
B1 --> C3[Step 3: Treat/Prevent Dehydration ReSoMal 5-10 mL/kg/hr]:::warning
B1 --> C4[Step 4: Correct Electrolyte Imbalance K+ & Mg2+ Supplementation]:::warning
B1 --> C5[Step 5: Treat/Prevent Infections IV Ampicillin + Gentamicin]:::danger
B1 --> C6[Step 6: Correct Micronutrient Deficiencies Vit A, Zinc, Folate NO IRON]:::warning
B1 --> C7[Step 7: Initiate Cautious Feeding Starter Diet F-75 2-hourly]:::primary

B2 --> D1[Step 8: Achieve Catch-up Growth F-100 / RUTF + Oral Iron 3 mg/kg/day]:::success
B2 --> D2[Step 9: Provide Sensory Stimulation & Emotional Play Therapy]:::success
B2 --> D3[Step 10: Prepare for Follow-up & Discharge Deworming Albendazole]:::primary
```

---

### Detailed Breakdown of the 10 Essential Management Steps [⭐ High-Yield]

#### Step 1: Treat / Prevent Hypoglycemia (Blood Glucose <54 mg/dL / <3 mmol/L) [⭐ High-Yield]

- _Asymptomatic_: Give **50 mL of 10% glucose or sucrose solution** orally or via nasogastric tube (NGT), followed immediately by the first F-75 feed.
- _Symptomatic (Lethargy, Seizures, Coma)_: Administer **5 mL/kg of IV 10% Dextrose STAT**, followed by 50 mL of 10% dextrose via NGT, then start 2-hourly F-75 feeds day and night.

#### Step 2: Treat / Prevent Hypothermia (Axillary Temp <35.0°C / Rectal <35.5°C) [⭐ High-Yield]

- Clothe the child warmly, cover the head with a cap, provide skin-to-skin **Kangaroo Mother Care**, or place under an overhead radiant warmer.
- Feed 2-hourly day and night.
- _Warning_: Avoid rapid rewarming to prevent metabolic dysequilibrium syndrome.

#### Step 3: Treat / Prevent Dehydration [⭐ High-Yield]

- **Skin pinch test is completely unreliable** in SAM due to loss of subcutaneous fat.
- **Standard WHO-ORS is CONTRAINDICATED** (high sodium causes fatal congestive heart failure).
- **Use ReSoMal (Rehydration Solution for Malnutrition)**: Contains lower sodium (45 mEq/L), higher potassium (40 mEq/L), and higher glucose (125 mOsm/L).
- _ReSoMal Dose_: **5 to 10 mL/kg/hr** oral/NGT for the first 2 hours, then 5–10 mL/kg on alternate hours with F-75 for up to 10–12 hours.
- _Hypovolemic Shock_: Give IV Ringer's Lactate with 5% Dextrose at **15 mL/kg over 1 hour** under strict monitoring.

#### Step 4: Correct Electrolyte Imbalance [⭐ High-Yield]

- Total body sodium is elevated despite low serum sodium; **do NOT add extra salt to feeds**.
- Supplemental **Potassium**: Give **3 to 4 mEq/kg/day** orally for at least 2 weeks.
- Supplemental **Magnesium**: Give **0.4 to 0.6 mEq/kg/day** orally (or 50% MgSO₄ 0.3 mL/kg IM on Day 1).

#### Step 5: Treat / Prevent Infections [⭐ High-Yield]

- Assume all SAM patients have severe systemic infections, even if fever is absent.
- _Empiric Parenteral Antibiotic Regimen_: **IV Ampicillin (50 mg/kg 6-hourly)** plus **IV/IM Gentamicin (7.5 mg/kg once daily)** for 7 days. Switch to IV Ceftriaxone if unimproved after 48 hours.

#### Step 6: Correct Micronutrient Deficiencies [⭐ High-Yield]

- **Vitamin A**: Single oral mega-dose on Day 1 (<6 months: 50,000 IU; 6–12 months: 100,000 IU; >12 months: 200,000 IU).
- **Folic Acid**: 5 mg on Day 1, followed by 1 mg/day.
- **Zinc**: 2 mg/kg/day.
- **STRICT IRON RULE**: **NEVER give iron in Week 1 (Stabilization Phase)**. Unabsorbed free iron promotes bacterial proliferation and free-radical tissue damage.

#### Step 7: Initiate Cautious Starter Feeding (F-75 Diet) [⭐ High-Yield]

- **F-75 Starter Diet**: Provides **75 kcal and 0.9 g protein per 100 mL**.
- _Goal_: **80 to 100 kcal/kg/day** and **0.9 to 1.2 g protein/kg/day**.
- _Frequency_: Feed **2-hourly** day and night (12 feeds/24 hours) at **11 mL/kg per feed**.

#### Step 8: Achieve Catch-Up Growth (Rehabilitation Phase — Week 2 Onwards) [⭐ High-Yield]

- Transition from F-75 to **F-100 Catch-up Diet** (100 kcal and 2.9 g protein per 100 mL) or Ready-to-Use Therapeutic Food (RUTF).
- _Goal_: **150 to 220 kcal/kg/day** and **4 to 6 g protein/kg/day**.
- **Start Oral Elemental Iron (3 mg/kg/day)** once the child enters rehabilitation and starts gaining weight.

#### Step 9: Provide Sensory Stimulation & Emotional Support [⭐ High-Yield]

- Provide a cheerful environment with structured play therapy (15–30 min/day) and physical activity.

#### Step 10: Prepare for Discharge & Follow-up [⭐ High-Yield]

- _Discharge Criteria_: Edema resolved for ≥2 weeks, Weight-for-Height ≥-2 SDS or MUAC ≥12.5 cm, good appetite on home foods.
- _Deworming at Discharge_: Single oral dose of **Albendazole** (200 mg for 12–23 months; 400 mg for ≥24 months).

---

### DOSAGE RULE: Essential Pharmacotherapy in SAM Management

|Name|Mechanism of Action (Textbook Page)|Dose|Dosage / Route|Frequency|Features & Monitoring|Side Effects|When to Start / Stop|
|:--|:--|:--|:--|:--|:--|:--|:--|
|**Ampicillin**|Inhibits bacterial cell wall peptidoglycan synthesis _(OP Ghai p.94)_|**50 mg/kg/dose**|IV injection|**Every 6 hours** for 7 days|Empiric broad-spectrum coverage for Gram-positive and Gram-negative sepsis|Rash, diarrhea, hypersensitivity|**Start**: Day 1 of admission. **Stop**: Discontinue after 7 days.|
|**Gentamicin**|Binds 30S ribosomal subunit inhibiting protein synthesis _(OP Ghai p.94)_|**7.5 mg/kg/day**|IV or IM injection|**Once daily** for 7 days|Potent Gram-negative coverage; monitor renal function and urine output|Nephrotoxicity, ototoxicity|**Start**: Day 1 of admission. **Stop**: Discontinue after 7 days.|
|**ReSoMal**|Rehydration solution tailored for reductive adaptation _(OP Ghai p.93)_|**5 to 10 mL/kg/hr**|Oral or via NGT|**Hourly for 2 hrs**, then alternate hrs with F-75|Low Na⁺ (45 mEq/L), High K⁺ (40 mEq/L); prevents heart failure|Fluid overload (periorbital edema, tachypnea)|**Start**: If dehydrated. **Stop**: Cease once rehydrated.|
|**Potassium Chloride**|Repletes intracellular potassium lost to pump failure _(OP Ghai p.94)_|**3 to 4 mEq/kg/day**|Oral solution|Divided **BD or TDS** with feeds|Prevents paralytic ileus and fatal cardiac arrhythmias|Gastric irritation, hyperkalemia|**Start**: Day 1 of admission. **Stop**: Continue for at least 2 weeks.|
|**Zinc Sulfate**|Mucosal repair and enzyme cofactor _(OP Ghai p.95)_|**2 mg/kg/day**|Oral syrup|**Once daily**|Accelerates gut mucosal recovery and cellular immunity|Nausea, vomiting|**Start**: Day 1 of admission. **Stop**: Continue for 2 to 4 weeks.|
|**Vitamin A**|Retinol essential for epithelial integrity _(OP Ghai p.95)_|**200,000 IU**(>1 yr) / **100,000 IU**(6–12m)|Oral mega-dose|**Single dose on Day 1**|Prevents keratomalacia and blindness; repeat on Day 2 & Wk 4 if eye signs|Bulging fontanelle, vomiting|**Start**: Day 1 of admission.|
|**Elemental Iron**|Substrate for hemoglobin synthesis _(OP Ghai p.95)_|**3 mg/kg/day**|Oral syrup|Divided **BD**|**STRICTLY CONTRAINDICATED IN WEEK 1**; give only in Rehabilitation Phase|Gastric upset, dark stools|**Start**: Week 2 (Rehabilitation phase). **Stop**: Continue for 2–3 months.|
|**Albendazole**|Anthelminthic inhibiting microtubule synthesis _(OP Ghai p.96)_|**200 mg** (12–23m) / **400 mg** (≥24m)|Oral single dose|**Single dose** at discharge|Treats intestinal helminthiasis prior to home discharge|Mild abdominal pain, diarrhea|**Start**: Given prior to hospital discharge.|

---

### Clinical Pearl

> **Skin pinch test is completely unreliable for assessing dehydration in severe acute malnutrition**. Loss of subcutaneous fat in marasmus and tissue edema in kwashiorkor alter skin turgor independently of volume status. Rely instead on mental status, sunken eyes, dry oral mucosa, radial pulse volume, and capillary refill time.

---

### Exam Trap

- **The Mix-up**: Rehydrating a child with SAM using standard WHO-ORS or starting oral iron supplements on Day 1.
- **Distinguishing Fact**: **Standard WHO-ORS is contraindicated** because its high sodium content (75 mEq/L) triggers fatal congestive heart failure; **ReSoMal must be used**. **Oral iron is strictly contraindicated in Week 1 (Stabilization)** because free unabsorbed iron promotes bacterial proliferation and generates lethal free radicals.

---

### Diagram Guide: Timeline of WHO 10-Step SAM Management

### Diagram 1: Time Frame for Initiating and Achieving 10 Steps of SAM Management

(Cross-reference in text: "See Diagram 1 for the time frame of WHO 10-step SAM management.")

- **Type**: Stepwise timeline chart.
- **Outline shape to draw**: Horizontal timeline chart divided into Stabilization (Days 1–2, Days 3–7) and Rehabilitation (Weeks 2–6).
- **Labels in order**:
    1. **Days 1–2 (Initial Stabilization)**: Hypoglycemia, Hypothermia, Dehydration treatment, Electrolyte correction, Infection cover, Micronutrients (No Iron), Cautious F-75 feeding.
    2. **Days 3–7 (Late Stabilization)**: Continue Electrolytes, Infection cover, Micronutrients (No Iron), and F-75 feeds.
    3. **Weeks 2–6 (Rehabilitation Phase)**: Catch-up growth with F-100/RUTF + Oral Iron supplementation + Sensory stimulation + Prepare for follow-up.
- **Arrows/connections**: Initial Stabilization (Days 1–2) → Late Stabilization (Days 3–7) → Rehabilitation (Weeks 2–6).
- **Extra Mark Annotation**: Iron is introduced strictly in the Rehabilitation phase (Weeks 2–6) after edema resolves and appetite returns.

---

### 5. Mnemonic / Memory Palace [⭐ High-Yield]

#### Mnemonic: S-H-I-E-L-D-E-D (WHO 10-Step Hospital Management of SAM)

- **S** - **Sugar (Hypoglycemia)**: Step 1 — Treat blood glucose <54 mg/dL with 10% dextrose
- **H** - **Heating (Hypothermia)**: Step 2 — Keep warm, KMC, rewarm cautiously
- **I** - **Isotonic Fluid / ReSoMal (Dehydration)**: Step 3 — ReSoMal 5–10 mL/kg/hr (NO standard ORS)
- **E** - **Electrolytes**: Step 4 — Supplemental K⁺ & Mg²⁺, strictly NO added Na⁺
- **L** - **Lethal Infections**: Step 5 — Empiric IV Ampicillin + Gentamicin for 7 days
- **D** - **Deficiencies (Micronutrients)**: Step 6 — Vit A, Zinc, Folic acid (STRICTLY NO IRON in Week 1)
- **E** - **Eating Cautiously (F-75)**: Step 7 — Starter F-75 diet (80–100 kcal/kg/day) 2-hourly
- **D** - **Development & Discharge**: Steps 8, 9 & 10 — Catch-up F-100 diet + Iron + Play + Discharge

---

### Quick Revision

- **WHO Undernutrition Categories**: Wasting (Low W/H <-2 SDS), Stunting (Low H/A <-2 SDS), Underweight (Low W/A <-2 SDS).
- **SAM Criteria**: Weight-for-Height <-3 SDS, or Bipedal Pitting Edema, or MUAC <11.5 cm.
- **Rehydration Fluid**: ReSoMal (Low Na⁺ 45 mEq/L, High K⁺ 40 mEq/L) — Standard WHO-ORS is contraindicated.
- **Starter vs Catch-Up Diets**: F-75 (75 kcal/100 mL) for Stabilization → F-100 (100 kcal/100 mL) for Rehabilitation.
- **Iron Rule**: STRICTLY WITHHOLD IRON in Week 1; start in Week 2 (Rehabilitation Phase).

---

### One-Line Exam Opener

- **The WHO classifies undernutrition based on Z-scores into wasting (<-2 SDS weight-for-height), stunting (<-2 SDS height-for-age), and underweight (<-2 SDS weight-for-age), while Severe Acute Malnutrition (SAM <-3 SDS / edema / MUAC <11.5 cm) is managed in hospital via the WHO 10-step protocol utilizing F-75 starter feeds, ReSoMal, and withholding iron during initial stabilization before transitioning to F-100 catch-up feeds.**

---

📊 Would you like me to generate a set of practice flashcards or a clinical case-based quiz covering SAM WHO 10-step calculations and growth chart interpretations to help you revise for your university examination?