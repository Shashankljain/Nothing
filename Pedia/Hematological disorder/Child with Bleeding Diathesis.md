[[C13-Hemat disorder]]
#(Mark-Weightage Calibration: 5 Marks)

# Approach to a Child with Bleeding Diathesis [⭐ High-Yield]

### 1. Definition [⭐ High-Yield]

- **Bleeding Diathesis**: An abnormal clinical state characterized by an increased tendency to bleed spontaneously or excessively following minor, trivial trauma, resulting from quantitative or qualitative defects in **platelets**, **plasma coagulation factors**, or **vascular wall structural integrity**.

---

### 2. Etiology & Etiological Classification [⭐ High-Yield]

Bleeding disorders in children are broadly classified based on the component of hemostasis affected:

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[Child Presenting with Bleeding Diathesis]:::primary --> B1[Primary Hemostatic Defects Platelet / Vascular]:::danger
A --> B2[Secondary Hemostatic Defects Coagulation Factors]:::warning

B1 --> C1[Quantitative Platelet Defect: ITP, Leukemia, Aplastic Anemia]:::danger
B1 --> C2[Qualitative Platelet Defect: Glanzmann, Bernard-Soulier]:::danger
B1 --> C3[Vascular Defect: Henoch-Schonlein Purpura HSP, Scurvy]:::warning

B2 --> D1[Congenital Factor Deficiencies: Hemophilia A Factor VIII, Hemophilia B Factor IX, vWD]:::warning
B2 --> D2[Acquired Coagulation Defects: Vitamin K Deficiency Bleeding VKDB, Liver Disease, DIC]:::danger
```

#### A. Primary Hemostatic Disorders (Platelet / Vascular Defects)

1. **Quantitative Platelet Disorders (Thrombocytopenia)**:
    - **Immune Thrombocytopenic Purpura (ITP)** (most common acquired cause in children).
    - **Bone Marrow Suppression / Failure**: Leukemia, aplastic anemia, viral infections.
2. **Qualitative Platelet Disorders (Thrombasthenia)**:
    - **Glanzmann Thrombasthenia** (defective Glycoprotein IIb/IIIa receptor).
    - **Bernard-Soulier Syndrome** (defective Glycoprotein Ib/IX receptor).
3. **Vascular Wall Defects (Vasculitis / Connective Tissue)**:
    - **Henoch-Schönlein Purpura (IgA Vasculitis)**.
    - **Scurvy** (Vitamin C deficiency) and Sepsis-induced capillaritis.

#### B. Secondary Hemostatic Disorders (Coagulation Factor Deficiencies)

1. **Congenital Coagulation Defects**:
    - **Hemophilia A** (Factor VIII deficiency; X-linked recessive).
    - **Hemophilia B** (Factor IX deficiency; X-linked recessive).
    - **Von Willebrand Disease (vWD)** (Autosomal dominant; combined primary and secondary defect).
2. **Acquired Coagulation Defects**:
    - **Vitamin K Deficiency Bleeding (VKDB)** (early, classic, late in infants).
    - **Severe Liver Disease** (decreased hepatic synthesis of factors II, VII, IX, X).
    - **Disseminated Intravascular Coagulation (DIC)** (consumption coagulopathy).

---

### 3. Pathophysiology & Hemostatic Cascade [⭐ High-Yield]

- **Primary Hemostasis**: Injury exposes subendothelial collagen → Von Willebrand Factor (vWF) binds GpIb receptor → Platelet activation and aggregation via GpIIb/IIIa → Primary unstable platelet plug. Failure leads to **mucocutaneous bleeding** (petechiae, purpura, epistaxis).
- **Secondary Hemostasis**: Tissue factor activates extrinsic pathway (Factor VII) and contact surface activates intrinsic pathway (Factors XII, XI, IX, VIII) → Activation of common pathway (Factor X to Xa) → Conversion of Prothrombin (II) to Thrombin (IIa) → Cleavage of Fibrinogen (I) to stable cross-linked Fibrin clot. Failure leads to **deep tissue hematomas and hemarthrosis**.

---

### 4. Clinical Features: Differentiating Primary vs Secondary Bleeding [⭐ High-Yield]

A detailed clinical history and physical examination reliably distinguish platelet/vascular disorders from coagulation factor deficiencies:

|Clinical Feature|**Primary Hemostatic Defect (Platelet / Vascular)** [⭐ High-Yield]|**Secondary Hemostatic Defect (Coagulation Factors)** [⭐ High-Yield]|
|:--|:--|:--|
|**Primary Bleeding Sites**|**Mucocutaneous**: Skin (petechiae, purpura, ecchymosis), gums, epistaxis, GI bleeding.|**Deep Tissues**: Intramuscular hematomas, hemarthrosis (joint bleeding), deep retroperitoneal bleeds.|
|**Petechiae**|**Present / Characteristic** (pinpoint non-blanching spots)|**Absent**|
|**Hemarthrosis (Joint Bleeding)**|**Rare / Absent**|**Characteristic / Pathognomonic** (Hemophilia A/B)|
|**Bleeding after Minor Cuts**|**Immediate** and persistent|**Delayed** (starts hours/days after initial clot breaks)|
|**Bleeding after Surgery/Dental**|Immediate; controlled by local pressure|Delayed, recurrent, deep soft-tissue bleeding|
|**Sex Predilection**|Females equal to Males|**Predominantly Males** (X-linked: Hemophilia A/B)|
|**Classic Examples**|ITP, Glanzmann, Henoch-Schönlein Purpura|Hemophilia A, Hemophilia B, VKDB|

---

### 5. Diagnostic Approach & Laboratory Workup [⭐ High-Yield]

The diagnostic evaluation follows a logical, step-by-step laboratory screening cascade:

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[Initial Screening: CBC, Platelet Count, PBS, PT, aPTT]:::primary --> B{Analyze Screening Results}:::warning

B -->|Low Platelets + Normal PT/aPTT| C1[Isolated Thrombocytopenia: Acute ITP, Drug-Induced]:::danger
B -->|Normal Platelets + Prolonged aPTT + Normal PT| C2[Intrinsic Pathway Defect: Hemophilia A Factor VIII, Hemophilia B Factor IX]:::warning
B -->|Normal Platelets + Prolonged PT + Normal aPTT| C3[Extrinsic Pathway Defect: Early Vit K Deficiency, Factor VII Defect]:::warning
B -->|Normal Platelets + Prolonged PT AND Prolonged aPTT| C4[Common Pathway / Multiple Defects: Severe VKDB, Liver Disease, Warfarin]:::danger
B -->|Low Platelets + Prolonged PT + Prolonged aPTT + Low Fibrinogen| C5[Consumption Coagulopathy: Disseminated Intravascular Coagulation DIC]:::danger
```

#### A. Initial First-Line Screening Panel

1. **Complete Blood Count (CBC) & Peripheral Blood Smear (PBS)**:
    - Evaluates platelet quantity and morphology (giant megathrombocytes in ITP, blast cells in leukemia, schistocytes in HUS/DIC).
2. **Prothrombin Time (PT / INR)**:
    - Evaluates **Extrinsic and Common Pathways** (Factors VII, X, V, II, I).
    - Prolonged in **Vitamin K Deficiency Bleeding (VKDB)**, liver disease, Warfarin ingestion, and DIC.
3. **Activated Partial Thromboplastin Time (aPTT)**:
    - Evaluates **Intrinsic and Common Pathways** (Factors XII, XI, IX, VIII, X, V, II, I).
    - Prolonged in **Hemophilia A (Factor VIII)**, **Hemophilia B (Factor IX)**, Von Willebrand Disease, and Heparin therapy.
4. **Bleeding Time (BT) / PFA-100**:
    - Assesses primary hemostatic plug formation; prolonged in thrombocytopenia, platelet function defects, and vWD.

#### B. Second-Line Confirmatory Investigations

- **Specific Factor Assays**: Factor VIII and Factor IX activity levels (confirms Hemophilia A vs B).
- **Von Willebrand Profile**: vWF Antigen (vWF:Ag), Ristocetin Cofactor Activity (vWF:RCo), and Factor VIII levels.
- **Mixing Studies (1:1 Normal Plasma Correction)**: Differentiates specific factor deficiency (corrects PT/aPTT) from circulating factor inhibitors/antibodies (fails to correct).
- **Fibrinogen & D-Dimer**: Low fibrinogen and markedly elevated D-dimer confirm active fibrinolysis in **DIC**.

---

### 6. Differential Diagnosis Matrix [⭐ High-Yield]

|Condition|Platelet Count|Bleeding Time (BT)|Prothrombin Time (PT)|aPTT|Specific Characteristic / Key Test|
|:--|:--|:--|:--|:--|:--|
|**Immune Thrombocytopenic Purpura (ITP)**|**Markedly Low (<20,000/μL)**|Prolonged|Normal|Normal|Isolated thrombocytopenia; normal RBC/WBC morphology|
|**Hemophilia A / B**|Normal|Normal|Normal|**Markedly Prolonged**|Isolated low Factor VIII or IX level; hemarthrosis|
|**Von Willebrand Disease (vWD)**|Normal (or mildly low in Type 2B)|**Prolonged**|Normal|**Prolonged**|Low vWF antigen & reduced Ristocetin cofactor activity|
|**Vitamin K Deficiency Bleeding (VKDB)**|Normal|Normal|**Prolonged (First)**|**Prolonged**|Rapid correction of PT/aPTT following parenteral Vitamin K1|
|**Disseminated Intravascular Coagulation (DIC)**|**Low**|Prolonged|**Prolonged**|**Prolonged**|Low Fibrinogen + High D-Dimer; schistocytes on PBS|

---

### 7. Treatment & Management Principles [⭐ High-Yield]

#### A. General & Emergency Stabilization

- **Airway & Hemodynamic Support**: Restore intravascular volume with isotonic crystalloids or packed RBCs if in hypovolemic shock.
- **Local Hemostasis**: Application of direct pressure, ice packs, or topical thrombin/fibrin glue for mucosal bleeding.
- **Strict Precautions**: Absolute avoidance of anti-platelet agents / NSAIDs (**aspirin, ibuprofen**), avoidance of intramuscular (IM) injections, and restriction of contact sports.

#### B. Targeted Pharmacological & Replacement Protocols [⭐ High-Yield]

|Name|Mechanism of Action|Dose & Route|Indications|Special Features / Monitoring|
|:--|:--|:--|:--|:--|
|**Vitamin K1 (Phytonadione)**|Essential gamma-carboxylation co-factor for clotting factors II, VII, IX, X|**1–5 mg IV / SC**slow injection|Vitamin K Deficiency Bleeding (VKDB), warfarin toxicity, obstructive jaundice|Reverses coagulopathy within 4–8 hours; give prophylactically at birth (0.5–1 mg IM)|
|**Factor VIII Concentrate**|Replaced recombinant / plasma-derived Factor VIII|**20–50 IU/kg IV**bolus|Hemophilia A active hemorrhage or pre-operative coverage|1 IU/kg raises serum Factor VIII level by 2%|
|**Factor IX Concentrate**|Replaced recombinant / plasma-derived Factor IX|**30–100 IU/kg IV**bolus|Hemophilia B active hemorrhage|1 IU/kg raises serum Factor IX level by 1%|
|**Desmopressin (DDAVP)**|Triggers endothelical release of stored vWF and Factor VIII|**0.3 μg/kg IV / SC**in 50 mL NS over 30 mins|Mild Hemophilia A, Type 1 vWD, platelet dysfunction|Monitor for fluid retention and dilutional hyponatremia|
|**Fresh Frozen Plasma (FFP)**|Contains all soluble plasma coagulation factors|**10–15 mL/kg IV**infusion|DIC, severe liver disease, unknown coagulopathy, severe VKDB|Requires blood group matching; risk of volume overload|
|**Intravenous Immunoglobulin (IVIG)**|Competitive blockade of splenic macrophage Fc receptors|**1 g/kg IV** single dose (or 400 mg/kg/day for 2–5 days)|Acute ITP with active mucosal bleeding ("wet purpura")|Rapidly elevates platelet count within 24–48 hours|

---

### Clinical Pearl

> **Petechiae and purpura always point to primary hemostatic (platelet or vascular) failure, whereas hemarthrosis and deep muscle hematomas point to secondary hemostatic (coagulation factor) defects.**Hemarthrosis is virtually never seen in isolated thrombocytopenia like ITP.

---

### Exam Trap

- **The Mix-up**: Differentiating **Hemophilia A** from **Vitamin K Deficiency Bleeding (VKDB)** on initial screening coagulation tests.
- **Distinguishing Fact**: **Hemophilia A** causes an **isolated prolongation of aPTT** (PT is strictly normal) because Factor VIII belongs exclusively to the intrinsic pathway. **Vitamin K Deficiency** causes **prolongation of both PT and aPTT** (affects Factors II, VII, IX, X), with **PT affected first and most severely** due to the ultra-short half-life (4–6 hours) of Factor VII.

---

### Mnemonic / Memory Palace

#### Mnemonic: P-A-T-H-S

- **P** - **Platelet count & Bleeding Time**: Assesses primary hemostasis (platelet plug)
- **A** - **aPTT**: Assesses intrinsic pathway (prolonged in Hemophilia A/B)
- **T** - **Thrombin time & PT**: Assesses extrinsic and common pathways
- **H** - **Hemarthrosis**: Cardinal sign of secondary coagulation factor deficiency
- **S** - **Stop NSAIDs & IM injections**: Essential safety precaution in all bleeding diatheses

---

### Quick Revision

- **Primary vs Secondary**: Primary = petechiae/epistaxis (platelets/vessels); Secondary = hemarthrosis/hematomas (coagulation factors).
- **aPTT Prolonged (Isolated)**: Hemophilia A (Factor VIII) or Hemophilia B (Factor IX).
- **PT Prolonged (Isolated / First)**: Early Vitamin K deficiency or Factor VII deficiency.
- **Both PT & aPTT Prolonged**: Severe Vitamin K deficiency, liver disease, DIC.
- **First-Line Medical Therapy**: Vitamin K1 (1–5 mg IV) for VKDB; IVIG (1 g/kg) or steroids for ITP; Factor VIII/IX replacement for Hemophilia.

---

### One-Line Exam Opener

- **The clinical approach to a child with bleeding diathesis begins with differentiating primary mucocutaneous platelet/vascular defects from secondary deep-tissue coagulation factor deficiencies using a initial screening panel of Platelet Count, PT, and aPTT.**