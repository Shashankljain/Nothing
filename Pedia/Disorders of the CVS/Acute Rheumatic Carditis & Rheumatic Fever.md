[[C16- Disorders of the CVS]]
#(Mark-Weightage Calibration: 10 Marks / Long Answer)

# Acute Rheumatic Carditis & Rheumatic Fever in Children [⭐ High-Yield]

---

### 1. Definition [⭐ High-Yield]

- **Acute Rheumatic Fever (ARF)**: Acute rheumatic fever is a systemic, post-streptococcal, non-suppurative inflammatory autoimmune disease affecting connective tissues throughout the body—predominantly the heart, joints, subcutaneous tissues, brain, and skin—occurring 1 to 5 weeks following a pharyngeal infection caused by Group A β-hemolytic streptococcus (_Streptococcus pyogenes_).
- **Acute Rheumatic Carditis**: Carditis is the most critical and life-threatening manifestation of ARF (occurring in 60% to 70% clinically and up to 90% on echocardiography). It presents as a **pancarditis** involving the endocardium, myocardium, and pericardium, and is the only manifestation of ARF capable of causing permanent organ damage or chronic disability in the form of **Rheumatic Heart Disease (RHD)**.
- **Epidemiology**: Most commonly affects school-age children aged **5 to 15 years** (peak incidence around 7 to 10 years). It is strongly associated with poverty, overcrowding, poor housing, and inadequate medical facilities.

---

### 2. Etiology / Causes / Risk Factors [⭐ High-Yield]

- **Causative Organism**: **Group A β-hemolytic Streptococcus (GAS / _Streptococcus pyogenes_)**.
- **Site of Preceding Infection**: Strictly follows **streptococcal pharyngitis / sore throat**; skin infections (pyoderma / impetigo) do NOT trigger rheumatic fever.
- **Latent Period**: Symptoms manifest after a lag period of **10 days to 5 weeks** (average 2 to 3 weeks) after the pharyngeal episode.
- **Attack Rate**: Approximately 0.3% following untreated streptococcal pharyngitis in the general population, rising up to 3% during epidemics.
- **Risk Factors**: Overcrowded living conditions, low socioeconomic status, family history of ARF/RHD, and poor compliance with secondary penicillin prophylaxis.

---

### 3. Pathophysiology & Etiopathogenesis [⭐ High-Yield]

The pathogenesis of acute rheumatic carditis centers on the concept of **molecular mimicry** and an aberrant autoimmune reaction:

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[Group A Beta-Hemolytic Streptococcal Pharyngitis]:::primary --> B[Antigen Presentation by APCs to CD4+ T-Cells]:::primary
B --> C[Production of Cross-Reactive Antibodies & Primed CD4+ T-Cells]:::danger

C --> D[Molecular Mimicry: Antibodies Cross-React with Cardiac Tropomyosin, Myosin, & Valvar Endothelium]:::danger
D --> E[Upregulation of VCAM-1 on Valvar Endothelium -> Infiltration of T-Cells & Macrophages]:::danger

E --> F[Fibrinoid Degeneration & Granulomatous Inflammation: Aschoff Nodules]:::danger
F --> G1[Pericarditis: Serofibrinous Bread-and-Butter Exudate]:::warning
F --> G2[Myocarditis: Myocyte Damage & Conduction Block]:::warning
F --> G3[Endocarditis / Valvulitis: Verrucae Formation & Valvular Regurgitation]:::danger

G3 --> H[Permanent Valvular Fibrosis & Deformity: Chronic Rheumatic Heart Disease RHD]:::danger
```

1. **Molecular Mimicry (Cross-Reactive Autoimmunity)**:
    - Streptococcal cell wall components (specifically the **M-protein** and Group A carbohydrate antigen) share structural epitopes with human cardiac α-helical proteins (myosin, tropomyosin, vimentin) and valvar endothelium.
2. **Humoral & Cell-Mediated Endothelial Damage**:
    - Cross-reactive anti-streptococcal antibodies bind to the cardiac valvar endothelium, upregulating Vascular Cell Adhesion Molecule-1 (**VCAM-1**).
    - Primed CD4⁺ and CD8⁺ T-lymphocytes and macrophages infiltrate the subendothelial valvar tissue, releasing pro-inflammatory cytokines (**TNF-α, INF-γ, IL-2**).
3. **Histopathological Hallmark — Aschoff Nodule**:
    - Pathognomonic granulomatous focus featuring central fibrinoid collagen necrosis surrounded by lymphocytes, plasma cells, and specialized activated histiocytes:
        - **Anitschkow Cells ("Caterpillar Cells")**: Large histiocytes with abundant cytoplasm and central serrated chromatin bars.
        - **Aschoff Giant Cells**: Multinucleated giant cells formed by fused histiocytes.
4. **Pancarditis Spectrum**:
    - **Endocarditis (Valvulitis)**: Most common and significant; edema and small, bead-like, non-friable verrucae form along lines of valve closure. The **mitral valve** is involved in >90–95% of cases (mitral regurgitation), followed by the **aortic valve**.
    - **Myocarditis**: Causes cardiac enlargement, loss of myocardial tone, elevated troponin, and conduction delays (prolonged PR interval).
    - **Pericarditis**: Serofibrinous ("bread-and-butter") pericarditis causing precordial pain and friction rub.

---

### 4. Clinical Features & Modified Jones Criteria (2015) [⭐ High-Yield]

Diagnosis is established clinically using the **Revised Jones Criteria (2015 AHA/WHO guidelines)**, which stratifies criteria based on population risk (India is classified as a Moderate/High-Risk population):

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[Suspected Acute Rheumatic Fever]:::primary --> B1[Major Criteria]:::danger
A --> B2[Minor Criteria]:::warning
A --> B3[Essential Criteria]:::success

B1 --> C1[1. Pancarditis Clinical / Echo Subclinical<br>2. Arthritis Mono/Polyarthritis/Polyarthralgia<br>3. Sydenham Chorea<br>4. Erythema Marginatum<br>5. Subcutaneous Nodules]:::danger
B2 --> C2[1. Monoarthralgia<br>2. Fever >=38.0°C<br>3. ESR >=30 mm/hr or CRP >=3.0 mg/dL<br>4. Prolonged PR Interval on ECG]:::warning
B3 --> C3[Evidence of Preceding GAS Infection:<br>Elevated/Rising ASO Titer >200-330 IU/mL OR<br>Positive Throat Swab Culture OR Recent Scarlet Fever]:::success

D[Diagnosis Established]:::success
C1 & C2 & C3 -->|2 Major OR 1 Major + 2 Minor + Essential Evidence| D
```

#### A. Major Criteria (Moderate/High-Risk Populations like India) [⭐ High-Yield]

1. **Carditis (Clinical or Subclinical)** [⭐ High-Yield]:
    
    - Early manifestation appearing within the first 2 weeks in ~90% of cases.
    - Manifests as pancarditis (endocarditis, myocarditis, pericarditis) or subclinical carditis (detected via echocardiography).
    - **Mitral Regurgitation (MR)**: Soft S₁, apical high-pitched **pansystolic murmur** radiating to axilla.
    - **Carey Coombs Murmur**: A soft, low-pitched, delayed **mid-diastolic murmur** heard best at the apex, caused by increased blood flow across an inflamed, edematous mitral valve.
    - **Aortic Regurgitation (AR)**: High-pitched, decrescendo early diastolic murmur at the left sternal border.
    - **Pericarditis**: Precordial pain relieved by leaning forward and a transient **pericardial friction rub**.
    - **Congestive Cardiac Failure (CCF)**: Tachycardia out of proportion to fever, gallop rhythm (S₃), cardiomegaly, hepatomegaly, and basal rales.
2. **Arthritis (Migratory Polyarthritis / Monoarthritis / Polyarthralgia)** [⭐ High-Yield]:
    
    - Earliest manifestation (70–75% of cases); involves large joints (knees, ankles, elbows, wrists) in a **migratory pattern** (pain/swelling shifts from one joint to another every few days).
    - Characterized by severe pain, redness, and swelling with **dramatic, prompt response to Aspirin** within 24 to 48 hours; resolves leaving no residual joint damage.
3. **Sydenham's Chorea (Chorea Minor / "St. Vitus Dance")** [⭐ High-Yield]:
    
    - Late manifestation occurring 3 months after streptococcal infection.
    - Characterized by involuntary, non-repetitive, semi-purposeful, jerky movements of extremities, facial grimacing, hypotonia, and emotional lability.
    - **Clinical Signs**:
        - _Milkmaid's Grip Sign_: Alternate squeezing and relaxing when gripping the examiner's fingers.
        - _Darting Tongue Sign (Spoon Tongue)_: Inability to keep the tongue protruded smoothly; it darts in and out.
        - _Jacksonian March of Hand_: Pronation and extension of hands when held overhead.
4. **Erythema Marginatum**:
    
    - Rare (<2–5%), early dermatological manifestation.
    - Pinkish, non-pruritic, macular rash with pale central clearing and elevated serpiginous borders; located on the trunk and proximal limbs (spares the face); transient and induced by heat.
5. **Subcutaneous Nodules**:
    
    - Late finding (3–5% of cases) appearing 6 weeks after onset.
    - Firm, painless, small (pea-sized) free-floating nodules over bony prominences (extensor tendons of elbows, knees, ankles, occiput, spinal processes).
    - **High-Yield Association**: Strongly associated with **severe rheumatic carditis**.

#### B. Minor Criteria (Moderate/High-Risk Populations) [⭐ High-Yield]

- **Clinical**: Monoarthralgia, Fever (**≥38.0°C**).
- **Laboratory**: Acute Phase Reactants—**ESR ≥30 mm in 1st hour** or **CRP ≥3.0 mg/dL**.
- **Electrocardiographic**: **Prolonged PR interval** on ECG (first-degree AV block).

#### C. Essential Diagnostic Criteria [⭐ High-Yield]

Direct or indirect evidence of preceding Group A Streptococcal infection is MANDATORY:

1. **Elevated or Rising Anti-Streptolysin O (ASO) Titer**: >200–330 IU/mL in children (preferred test).
2. Positive throat culture or rapid streptococcal antigen test (RSAT).
3. History of recent scarlet fever.

#### D. Diagnostic Rules for Acute Rheumatic Fever [⭐ High-Yield]

- **First Episode**: **2 Major** OR **1 Major + 2 Minor criteria** + Evidence of preceding GAS infection.
- **Recurrence**: **2 Major** OR **1 Major + 2 Minor** OR **3 Minor criteria** + Evidence of preceding GAS infection.
- _Exceptions (Diagnosis made without fulfilling full criteria)_: Isolated Sydenham's chorea or indolent/insidious onset carditis.

---

### 5. Diagnosis & Essential Investigations [⭐ High-Yield]

1. **Serological Evidence of Streptococcal Infection**:
    - **ASO Titer**: Elevated (>200–330 IU/mL) in >80–85% of acute cases; peak levels occur 3 to 4 weeks after infection.
    - Anti-DNase B titer: Useful in skin/throat post-streptococcal states.
2. **Acute Phase Reactants**:
    - **ESR (≥30–60 mm/hr)** and **CRP (≥3.0 mg/dL)** are elevated, reflecting systemic inflammation. Normalization of CRP is a reliable marker of disease subsidence.
3. **Electrocardiogram (ECG)**:
    - **Prolonged PR interval** (first-degree AV block) is classic. Tachycardia out of proportion to fever and ST-T segment changes (in pericarditis).
4. **Echocardiography with Color Doppler (Gold Standard)**:
    - Identifies subclinical valvalitis, quantifies mitral/aortic regurgitation, evaluates chamber enlargement (LA/LV dilation), assesses LV systolic function, and detects pericardial effusion.
5. **Chest Radiography**:
    - Reveals cardiomegaly (Cardiothoracic ratio >0.50) and pulmonary venous congestion in severe carditis with cardiac failure.

---

### 6. Differential Diagnosis Comparison Matrix [⭐ High-Yield]

|Clinical Feature [⭐ High-Yield]|**Acute Rheumatic Fever (ARF)** [⭐ High-Yield]|**Post-Streptococcal Reactive Arthritis (PSRA)** [⭐ High-Yield]|**Infective Endocarditis (IE)** [⭐ High-Yield]|
|:--|:--|:--|:--|
|**Latent Period Post-GAS**|**1 to 5 weeks (10–35 days)**|Short (1 to 14 days)|Variable (weeks to months)|
|**Joint Involvement**|**Migratory polyarthritis**(large joints)|Non-migratory, persistent arthritis|Arthralgia / Myalgia|
|**Response to Aspirin**|**Dramatic / Rapid response (<24–48h)**|Poor / Sluggish response|No response|
|**Carditis / Valvulitis**|**Pancarditis (MR > AR)**|Absent|Valvular vegetations / Destruction|
|**ASO Titer / Blood Culture**|ASO Elevated; Blood culture **negative**|ASO Elevated; Blood culture **negative**|Blood culture **POSITIVE**|

---

### 7. Treatment & Management Protocol [⭐ High-Yield]

Management aims to eradicate streptococci, suppress systemic inflammation, manage cardiac failure, and establish secondary prophylaxis:

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[Diagnosis of Acute Rheumatic Fever / Carditis]:::primary --> B1[1. General & Bed Rest]:::primary
A --> B2[2. Streptococcal Eradication]:::success
A --> B3[3. Anti-Inflammatory Therapy]:::danger
A --> B4[4. Secondary Prophylaxis]:::warning

B1 --> C1[Strict Bed Rest for 2-4 weeks<br>Mobilize gradually as CRP normalizes]:::primary
B2 --> C2[Single IM Inj Benzathine Penicillin G 1.2 MU >30kg / 0.6 MU <30kg]:::success
B3 --> C3{Presence of Carditis?}:::danger

C3 -->|Carditis with CCF / Cardiomegaly| D1[Oral Prednisolone 2 mg/kg/day x 3 wks -> Taper over 9 wks Total 12 wks]:::danger
C3 -->|Arthritis OR Mild Carditis without CCF| D2[Oral Aspirin 90-120 mg/kg/day x 10 wks -> Taper over 2 wks Total 12 wks]:::warning

B4 --> E[Initiate Regular IM Benzathine Penicillin G every 3-4 weeks]:::warning
```

#### A. General Care & Rest [⭐ High-Yield]

- **Bed Rest**: Strict bed rest for **2 to 4 weeks** in mild cases; extended to **6 to 8 weeks** (or until CCF resolves and ESR/CRP normalize) in severe carditis.

#### B. Eradication of Streptococcal Infection (Primary Therapy) [⭐ High-Yield]

- Administer immediate anti-streptococcal therapy even if throat culture is negative to eliminate lingering pharyngeal GAS organisms:
    - **Single IM Injection of Benzathine Penicillin G**: **1.2 Million Units** for children >30 kg; **600,000 Units** for children <30 kg.
    - _Oral Alternative_: Oral Penicillin V 250 mg 4 times daily for 10 days.
    - _In Penicillin Allergy_: Oral **Erythromycin** 250 mg 4 times daily (or 40 mg/kg/day) for 10 days OR Azithromycin.

#### C. Anti-Inflammatory Suppressive Therapy [⭐ High-Yield]

- **Carditis with Cardiomegaly or Congestive Cardiac Failure (CCF)**:
    - **Corticosteroids (Oral Prednisolone)**: **2 mg/kg/day** (maximum 60 mg/day) in divided doses for **3 weeks**, then gradually tapered over the next 9 weeks (Total duration = **12 weeks**). Steroids rapidly reduce pericardial friction rubs, gallop rhythm, and toxic symptoms.
- **Arthritis Alone OR Mild Carditis WITHOUT CCF/Cardiomegaly**:
    - **Oral Aspirin (Acetylsalicylic Acid)**: **90 to 120 mg/kg/day** in 4 divided doses for **10 weeks**, followed by tapering over 2 weeks (Total duration = **12 weeks**).

#### D. Management of Congestive Cardiac Failure (CCF) [⭐ High-Yield]

- Administer diuretics (**Inj. Furosemide 1 to 2 mg/kg IV**) and ACE inhibitors (Enalapril / Captopril). Digoxin is used with extreme caution due to heightened risk of digitalis toxicity in inflamed myocardium.

#### E. Management of Sydenham's Chorea [⭐ High-Yield]

- Nurse in a quiet, dark room; administer **Haloperidol (0.5 to 2 mg/day)**, **Diazepam**, or Sodium Valproate/Carbamazepine to control involuntary movements.

---

### DOSAGE RULE: Comprehensive Pharmacotherapy Matrix for ARF & Carditis

|Drug Name [⭐ High-Yield]|Mechanism of Action (Textbook Page) [⭐ High-Yield]|Dose [⭐ High-Yield]|Route [⭐ High-Yield]|Frequency [⭐ High-Yield]|Key Features & Side Effects [⭐ High-Yield]|Start / Stop Criteria [⭐ High-Yield]|
|:--|:--|:--|:--|:--|:--|:--|
|**Benzathine Penicillin G**|Beta-lactam antibiotic; inhibits bacterial cell wall peptidoglycan synthesis _(OP Ghai p.461; Marrow p.151)_|**1.2 Million Units** (>30 kg) or **600,000 Units** (<30 kg)|Deep Intramuscular (IM) injection|Single STAT dose for eradication; then **every 3 to 4 weeks** for prophylaxis|Primary eradication & secondary prophylaxis gold standard; risk of anaphylaxis|**Start**: STAT on ARF diagnosis. **Stop**: Per secondary prophylaxis duration rules.|
|**Prednisolone**|Glucocorticoid; inhibits NF-κB, suppressing cytokine transcription & vascular permeability _(OP Ghai p.461; Marrow p.151)_|**2 mg/kg/day**(Maximum 60 mg/day)|Oral|Divided BD / TDS for 3 weeks, then tapered over 9 weeks|Preferred for severe carditis/CCF; monitor BP, blood glucose, cushingoid signs|**Start**: Severe carditis / CCF. **Stop**: Taper gradually over total 12 weeks.|
|**Aspirin (Acetylsalicylic Acid)**|Irreversible COX-1 & COX-2 inhibitor; blocks prostaglandin synthesis _(OP Ghai p.461; Marrow p.151)_|**90 to 120 mg/kg/day**|Oral|Divided in **4 doses (q6h)**for 10 weeks, then tapered over 2 weeks|Preferred for arthritis; side effects include gastritis, tinnitus, Reye syndrome|**Start**: Rheumatic arthritis / mild carditis. **Stop**: Total 12-week course.|
|**Erythromycin**|Macrolide; binds 50S ribosomal subunit inhibiting bacterial protein synthesis _(OP Ghai p.461; Marrow p.151)_|**250 mg/dose**(or 40 mg/kg/day)|Oral|**QID (4 times daily)** for eradication; **BD** for prophylaxis|Alternative for penicillin-allergic patients; causes GI distress, abdominal cramps|**Start**: Penicillin allergy. **Stop**: 10 days (eradication) or long-term prophylaxis.|

---

### 8. Prevention & Secondary Prophylaxis [⭐ High-Yield]

#### A. Primary Prophylaxis (Prevention of First Episode) [⭐ High-Yield]

- Prompt, complete 10-day treatment of all Group A streptococcal sore throats/pharyngitis with oral Penicillin V or single IM Benzathine Penicillin G.

#### B. Secondary Prophylaxis (Prevention of Recurrences) [⭐ High-Yield]

- Regular administration of antibiotics to prevent GAS reinfection and recurrent carditis attacks.
- **Drug of Choice**: **Inj. Benzathine Penicillin G 1.2 Million Units IM every 3 to 4 weeks** (every 3 weeks in high-prevalence areas like India).
- _Oral Alternatives_: Oral Penicillin V 250 mg BD OR Oral Erythromycin 250 mg BD.

#### Secondary Prophylaxis Duration Guidelines Matrix [⭐ High-Yield]

|Clinical Category of Patient [⭐ High-Yield]|Duration of Secondary Prophylaxis [⭐ High-Yield]|
|:--|:--|
|**ARF WITHOUT Carditis** [⭐ High-Yield]|**5 years** or until **18 years of age** (whichever is longer).|
|**ARF WITH Carditis (without permanent RHD / mild MR)** [⭐ High-Yield]|**10 years** or until **25 years of age** (whichever is longer).|
|**Established RHD / Post-Valve Surgery / Severe Carditis** [⭐ High-Yield]|**Till 40 years of age** (or **Lifelong prophylaxis**).|

---

### 9. Complications of Acute Rheumatic Fever [⭐ High-Yield]

Complications are divided into **Acute (Early)** and **Chronic (Late)** sequelae:

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[Complications of Acute Rheumatic Fever]:::primary --> B1[1. Acute / Early Complications]:::danger
A --> B2[2. Chronic / Late Complications: RHD]:::warning

B1 --> C1[Congestive Cardiac Failure CCF d/t Severe Valvulitis / Myocarditis<br>Cardiac Arrhythmias AV Block, Atrial Fibrillation<br>Pericardial Effusion & Friction Rub<br>Acute Chordae Tendineae Rupture -> Flail Leaflet]:::danger
B2 --> C2[Chronic Rheumatic Heart Disease RHD:<br>- Mitral Regurgitation MR & Mitral Stenosis MS<br>- Aortic Regurgitation AR & Aortic Stenosis AS<br>Infective Endocarditis IE on damaged valvar endothelium<br>Systemic Thromboembolism Stroke, Renal Infarction<br>Pulmonary Arterial Hypertension PAH & Cor Pulmonale]:::warning
```

#### A. Acute / Early Complications [⭐ High-Yield]

1. **Acute Congestive Cardiac Failure (CCF)**: Primary cause of mortality during the acute phase; results from severe fulminant myocarditis and acute volume overload secondary to severe mitral/aortic regurgitation.
2. **Cardiac Arrhythmias**: First-degree to complete AV heart block, atrial flutter, or atrial fibrillation secondary to atrial dilation and myocardial inflammation.
3. **Acute Pericardial Effusion**: Fibrinous pericardial exudate; rarely leads to cardiac tamponade.
4. **Acute Rupture of Chordae Tendineae**: Acute fulminant valvalitis causing chordal rupture, flail mitral leaflet, and catastrophic pulmonary edema.

#### B. Chronic / Late Complications (Rheumatic Heart Disease - RHD) [⭐ High-Yield]

1. **Chronic Valvular Lesions**:
    - **Mitral Regurgitation (MR)**: Most common acute and chronic lesion in children.
    - **Mitral Stenosis (MS)**: Classic chronic lesion taking 5 to 20 years to develop post-ARF; leads to "fish-mouth" / "button-hole" valvular stenosis, LA enlargement, and pulmonary venous hypertension.
    - **Aortic Regurgitation (AR)** and **Aortic Stenosis (AS)**.
2. **Infective Endocarditis (IE)**: Turbulent blood flow across scarred, deformed rheumatic valves damages the endothelium, predisposing to bacterial colonization (_Streptococcus viridans_) and vegetation formation.
3. **Systemic Thromboembolism**: Left atrial stasis (especially in MS with Atrial Fibrillation) causes atrial thrombus formation, predisposing to ischemic stroke, renal infarction, and mesenteric ischemia.
4. **Pulmonary Hypertension & Cor Pulmonale**: Chronic back-pressure from elevated LA pressure (in MS/MR) leads to pulmonary arterial hypertension and right ventricular failure.

---

### Clinical Pearl

> **Carditis is the ONLY manifestation of Acute Rheumatic Fever that causes permanent, irreversible structural damage (Rheumatic Heart Disease).** All other manifestations—arthritis, chorea, erythema marginatum, and subcutaneous nodules—resolve completely without leaving residual organ damage.

---

### Exam Trap

- **The Mix-up**: Discontinuing penicillin secondary prophylaxis as soon as joint pains and fever resolve.
- **Distinguishing Fact**: **Secondary prophylaxis MUST be continued for years regardless of symptom resolution.**Stopping prophylaxis early exposes the child to recurrent streptococcal infections, triggering recurrent carditis attacks that accelerate valvular scarring and chronic RHD.

---

### Diagram Guide: Visual Reference

### Diagram 1: Pathogenetic Cascade of Acute Rheumatic Carditis

(Cross-reference in text: "See Diagram 1 for molecular mimicry pathway.")

- **Type**: Pathophysiological flow diagram.
- **Outline shape to draw**: Sequential flow boxes linking infection to cardiac tissue injury.
- **Labels in order**:
    1. **Group A Beta-Hemolytic Streptococcal Pharyngitis**: M-protein presentation.
    2. **Molecular Mimicry**: Cross-reactive antibodies against myosin, tropomyosin, and valvar endothelium.
    3. **VCAM-1 Endothelial Upregulation**: T-cell and macrophage tissue infiltration.
    4. **Pancarditis & Aschoff Nodules**: Fibrinoid necrosis, Anitschkow cells, and Aschoff giant cells.
- **Arrows/connections**: Streptococcal Pharyngitis → Autoantibody Production → Endothelial VCAM-1 Expression → Pancarditis & Valvulitis.
- **Extra Mark Annotation**: Cross-reactivity between streptococcal M-protein and cardiac myosin/valvar endothelium drives the autoimmune inflammatory cascade.

### Diagram 2: Auscultatory Murmurs in Rheumatic Valvulitis

(Cross-reference in text: "See Diagram 2 for auscultatory findings.")

- **Type**: Phonocardiogram sound-wave diagram.
- **Outline shape to draw**: Phonocardiography tracings showing S₁, S₂, and cardiac murmurs at apex.
- **Labels in order**:
    1. **Mitral Regurgitation (MR)**: Soft S₁ + High-pitched **Pansystolic Murmur (PSM)** extending from S₁ to S₂.
    2. **Carey Coombs Murmur**: Soft, low-pitched **mid-diastolic murmur** following S₃ during acute valvalitis.
- **Arrows/connections**: S₁ → Pansystolic Murmur → S₂ → S₃ → Carey Coombs Mid-Diastolic Murmur.
- **Extra Mark Annotation**: Carey Coombs mid-diastolic murmur signifies active mitral valvalitis with edematous valve leaflets.

---

### 10. Mnemonic / Memory Palace [⭐ High-Yield]

#### Mnemonic 1: J-O-N-E-S (Major Revised Jones Criteria)

- **J** - **Joints (Migratory Polyarthritis)**: Large joints, fleeting, excellent response to aspirin
- **O** - **O / Heart (Carditis / Pancarditis)**: Clinical or subclinical MR/AR, Carey Coombs murmur
- **N** - **Nodules (Subcutaneous Nodules)**: Firm, painless over bony prominences; associated with severe carditis
- **E** - **Erythema Marginatum**: Serpiginous non-pruritic rash with central clearing on trunk
- **S** - **Sydenham's Chorea**: Involuntary jerky movements, milkmaid grip, darting tongue

#### Mnemonic 2: P-E-N-I-C-I-L-L-I-N (Secondary Prophylaxis Rules)

- **P** - **Penicillin G Benzathine**: 1.2 MU (>30 kg) or 0.6 MU (<30 kg) IM
- **E** - **Every 3 to 4 Weeks**: Injections given q3-4w (q3w in India)
- **N** - **No Carditis = 5 Years / Age 18**: Duration if no carditis present
- **I** - **Invasive Carditis without RHD = 10 Years / Age 25**: Duration if carditis healed without RHD
- **C** - **Chronic RHD = Till Age 40 / Lifelong**: Prophylaxis duration for established RHD

---

### Quick Revision

- **Etiology**: Post-streptococcal delayed autoimmune reaction following Group A β-hemolytic streptococcal pharyngitis (1–5 weeks lag period).
- **Jones Criteria (First Episode)**: **2 Major** OR **1 Major + 2 Minor** + Evidence of preceding GAS infection (ASO >200–330 IU/mL).
- **Carditis Features**: Pancarditis; **Pansystolic murmur of MR** + **Carey Coombs mid-diastolic murmur**.
- **Anti-Inflammatory Treatment**: **Prednisolone 2 mg/kg/day x 12 weeks** for severe carditis/CCF; **Aspirin 90–120 mg/kg/day x 12 weeks** for arthritis.
- **Secondary Prophylaxis**: **Inj. Benzathine Penicillin G IM q3–4 weeks** (No carditis: 5y/age 18; Carditis without RHD: 10y/age 25; Established RHD: till age 40/lifelong).
- **Complications**: Acute = CCF, Arrhythmias, Chordal rupture; Chronic = Rheumatic Heart Disease (MR, MS, AR, AS), Infective Endocarditis, Thromboembolism.

---

### One-Line Exam Opener

- **Acute rheumatic carditis is a post-streptococcal, non-suppurative autoimmune pancarditis triggered by molecular mimicry between Group A β-hemolytic streptococcal antigens and human cardiac tissues, clinically diagnosed via the Revised Jones Criteria (2 Major or 1 Major + 2 Minor with essential ASO titer evidence), managed suppressively with corticosteroids or aspirin, and prevented against recurrences via regular 3 to 4 weekly intramuscular Benzathine Penicillin G secondary prophylaxis.**

---

🎧 Would you like me to generate a audio briefing or a practice flashcards/quiz set covering pediatric cardiovascular conditions and rheumatic heart disease guidelines to help you revise for your university exam?