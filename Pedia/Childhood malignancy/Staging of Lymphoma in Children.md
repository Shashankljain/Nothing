[[C21-Childhood malignancy]]
#(Mark-Weightage Calibration: 5 Marks / Long Answer)

# Staging of Lymphoma in Children (Hodgkin & Non-Hodgkin Lymphoma) [⭐ High-Yield]

---

### 1. Definition [⭐ High-Yield]

- **Lymphoma**: Lymphomas represent a heterogeneous group of solid malignant neoplasms arising from the clonal proliferation of mature lymphocytes or lymphocyte precursor cells within the lymphoid tissues (lymph nodes, spleen, thymus, and mucosa-associated lymphoid tissue).
- **Pediatric Burden**: Lymphomas constitute the third most common childhood malignancy, accounting for 10% to 15% of all newly diagnosed childhood cancers. They are broadly categorized into **Hodgkin Lymphoma (HL, ~40%)** and **Non-Hodgkin Lymphoma (NHL, ~60%)**.
- **Role of Staging**: Anatomical staging determines the extent of disease spread at presentation, guides risk-stratified multi-agent chemotherapy regimens, predicts prognosis, and dictates the necessity of involved-field radiation therapy.

---

### 2. Etiology & Risk Factors [⭐ High-Yield]

- **Viral Infections**: Strong association with **Epstein-Barr Virus (EBV)** infection (EBV viral DNA is present in >90% of classic Hodgkin Lymphoma cases in developing nations and endemic Burkitt Lymphoma).
- **Immunodeficiency States**: Primary immunodeficiencies (Ataxia-telangiectasia, Wiskott-Aldrich syndrome, SCID) and acquired immunodeficiency (HIV/AIDS, post-transplant immunosuppression) confer a high risk.
- **Autoimmune Disorders**: Rheumatoid arthritis, Systemic Lupus Erythematosus (SLE), and Sarcoidosis increase susceptibility to Hodgkin lymphoma.

---

### 3. Staging Systems for Pediatric Lymphomas [⭐ High-Yield]

Anatomical staging differs fundamentally between Hodgkin Lymphoma (which spreads in an orderly, contiguous nodal fashion) and Non-Hodgkin Lymphoma (which spreads rapidly and non-contiguously to extranodal sites).

#### A. Modified Ann Arbor Staging System for Hodgkin Lymphoma (HL) [⭐ High-Yield]

|Stage [⭐ High-Yield]|Anatomical Extent of Disease [⭐ High-Yield]|
|:--|:--|
|**Stage I**|Involvement of a **single lymph node region** (I) or a single extralymphatic site/organ (IE) by direct extension.|
|**Stage II**|Involvement of **two or more lymph node regions on the same side of the diaphragm** (II), or with localized extralymphatic extension (IIE).|
|**Stage III**|Involvement of **lymph node regions on both sides of the diaphragm** (III), which may be accompanied by local extralymphatic extension (IIIE) or splenic involvement.|
|**Stage III₁**|Abdominal disease is **limited to the upper abdomen**: spleen, hilar nodes, celiac nodes, or porta hepatis nodes.|
|**Stage III₂**|Abdominal disease includes **paraaortic, mesenteric, or iliac nodes**, with or without upper abdominal involvement.|
|**Stage IV**|**Diffuse or disseminated involvement of one or more extralymphatic organs/sites** (bone marrow, liver, lung parenchyma, pleura, brain) with or without associated lymph node enlargement.|

#### B. Ann Arbor Modifiers & Clinical Sub-classifications [⭐ High-Yield]

- **Symptom Sub-classification (A vs. B)**:
    - **Category A**: Absence of systemic "B symptoms".
    - **Category B**: Presence of **≥1 systemic "B symptoms"**, defined as:
        1. Unexplained weight loss **>10%** of body weight within 6 months prior to diagnosis.
        2. Recurrent unexplained fever with temperatures **>38°C**.
        3. Recurrent drenching night sweats.
- **Sub-classification E (Extranodal Extension)**: Localized extranodal extension of tumor from an involved lymph node into contiguous nearby soft tissue or organ.
- **Sub-classification X (Bulky Tumor)**: Presence of a large tumor mass, defined as either a **single nodal mass >10 cm in maximum diameter**, OR a **mediastinal mass extending >1/3 of the maximum transverse intrathoracic diameter** on a chest radiograph.

#### C. St. Jude / Murphy Staging System for Childhood Non-Hodgkin Lymphoma (NHL) [⭐ High-Yield]

|Risk Category & Stage [⭐ High-Yield]|Anatomical Extent of Disease (Murphy Criteria) [⭐ High-Yield]|
|:--|:--|
|**Low Risk (Localized)**||
|**Stage I**|Single extranodal tumor or single anatomical nodal area, **excluding mediastinum and abdomen**.|
|**Stage II**|• Single extranodal tumor with regional node involvement.• Primary GI tract tumor (completely resected ± mesenteric node involvement).• Two or more nodal/extranodal areas on the **same side of the diaphragm**.|
|**High Risk (Advanced)**||
|**Stage III**|• All primary **intrathoracic** (mediastinal, pleural, thymic) tumors.• All extensive primary **intra-abdominal** disease (unresected).• All **paraspinal or epidural** tumors regardless of other sites.• Two or more nodal or extranodal areas on **both sides of the diaphragm**.|
|**Stage IV**|Any of the above stages with **Central Nervous System (CNS)** and/or **Bone Marrow involvement**.|

---

### 4. Staging Workup Flowchart [⭐ High-Yield]

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[Child Presenting with Lymphadenopathy / Mass]:::primary --> B[Tissue Biopsy: Excisional Excludes FNAC -> Histology & Immunophenotyping]:::primary

B --> C{Determine Lymphoma Subtype}:::primary
C -->|Hodgkin Lymphoma Reed-Sternberg Cells| D1[Apply Modified Ann Arbor Staging System]:::warning
C -->|Non-Hodgkin Lymphoma Burkitt, LL, DLBCL| D2[Apply St. Jude / Murphy Staging System]:::warning

D1 --> E1[Perform Staging Evaluation:<br>• Contrast CT Neck, Chest, Abdomen & Pelvis<br>• PET-CT Scan Gold Standard<br>• Bone Marrow Biopsy required for Stage III/IV<br>• Assess B Symptoms Fever >38°C, Weight Loss >10%]:::danger
D2 --> E2[Perform Staging Evaluation:<br>• Abdominal USG & CECT Chest/Abdomen<br>• Diagnostic Lumbar Puncture CSF Cytology<br>• Bone Marrow Aspirate & Biopsy]:::danger

E1 --> F1[Stage I-II A: Low-Risk -> 2-4 Cycles ABVD]<br>Stage III-IV or B: High-Risk -> 4-6 Cycles ABVD / BEACOPP]:::success
E2 --> F2[Stage I-II: Short Intensive Regimen<br>Stage III-IV: Intensive Multi-Agent Protocols with Intrathecal Prophylaxis]:::success
```

---

### 5. Clinical Features & B-Symptoms [⭐ High-Yield]

#### A. Clinical Features of Hodgkin Lymphoma (HL)

- **Painless Lymphadenopathy**: Firm, rubbery, non-tender enlargement of **cervical (80% of cases)** and supraclavicular lymph nodes. Nodes are typically discrete and non-matted initially.
- **Mediastinal Mass Effects**: Present in 50% of cases; produces persistent dry cough, dyspnea, orthopnea, and **Superior Vena Cava (SVC) Syndrome**.
- **Systemic "B Symptoms"**: Present in **20% to 30%** of children; includes unexplained fever >38°C (Pel-Ebstein fever), drenching night sweats, and weight loss >10%.
- **Pruritus & Hepatosplenomegaly**: Severe generalized itching and splenic involvement (seen in 30–40% of cases).

#### B. Clinical Features of Non-Hodgkin Lymphoma (NHL)

- **Rapidly Growing Tumor Masses**: Insidious onset is rare; NHL progresses extremely rapidly over days to weeks.
- **Abdominal Masses (Burkitt Lymphoma)**: Presenting with abdominal pain, distension, ileocecal mass, intestinal obstruction, intussusception, or gastrointestinal bleeding.
- **Mediastinal Mass (Lymphoblastic Lymphoma)**: Presenting with acute respiratory distress, stridor, pleural effusion, and SVC obstruction.
- **Compressive Emergencies**: Epidural involvement causing spinal cord compression and acute paraplegia.

---

### 6. Diagnostic Workup & Staging Investigations [⭐ High-Yield]

1. **Excisional Lymph Node / Mass Biopsy (Gold Standard)**:
    - Demonstrates pathognomonic **Reed-Sternberg (R-S) cells** (large binucleated or multinucleated giant cells with prominent owl-eye nucleoli) in Hodgkin lymphoma.
    - _Safety Note_: Fine needle aspiration cytology (FNAC) is **inadequate** for primary diagnosis.
2. **Whole-Body PET-CT Scan (18F-FDG PET-CT) [Gold Standard for Staging]**:
    - Accurately detects occult nodal and extranodal organ involvement, defines disease stage, and assesses early therapeutic metabolic response.
3. **Contrast-Enhanced Computed Tomography (CECT)**:
    - CECT of neck, chest, abdomen, and pelvis to measure nodal mass diameters and evaluate mediastinal thoracic cavity ratio.
4. **Bone Marrow Aspirate & Trephine Biopsy**:
    - Mandatory for staging in advanced HL (Stage III/IV) and all cases of NHL to detect marrow infiltration.
5. **Diagnostic Lumbar Puncture (CSF Cytology)**:
    - Essential in NHL to detect CNS blast dissemination.
6. **Laboratory Markers**: Serum LDH (elevated in high-grade NHL and tumor lysis), uric acid, ESR, and liver/kidney function tests.

---

### 7. Differential Diagnosis Comparison Matrix [⭐ High-Yield]

|Clinical Parameter [⭐ High-Yield]|**Hodgkin Lymphoma (HL)**|**Non-Hodgkin Lymphoma (NHL)**|**Tubercular Lymphadenitis**|
|:--|:--|:--|:--|
|**Nodal Spread Pattern**|**Orderly, contiguous nodal spread**|**Discontinuous, erratic, extranodal spread**|Regional contiguous spread|
|**Primary Age Peak**|Older children & adolescents (5–14 yr)|Toddlers & young children (5–15 yr)|Any age (common in endemic regions)|
|**Mediastinal & Abdominal Mass**|Mediastinal common; Abdominal rare|**Abdominal & mediastinal extremely common**|Hilar adenopathy common|
|**Pathognomonic Histology**|**Reed-Sternberg (R-S) cells (Owl-eye)**|High-grade blasts (Burkitt: Starry-sky)|Caseating granulomatous necrosis|
|**Bone Marrow & CNS Disease**|Rare at presentation (<10%)|**Common at presentation (Stage IV)**|Absent|
|**Staging System**|**Modified Ann Arbor Staging System**|**St. Jude / Murphy Staging System**|Anatomical site classification|

---

### 8. Treatment Protocol Based on Stage [⭐ High-Yield]

#### A. Hodgkin Lymphoma Management Protocol

- **Favorable / Low-Stage Disease (Stage I, IIA)**:
    - **2 to 4 cycles of ABVD** chemotherapy (Adriamycin, Bleomycin, Vinblastine, Dacarbazine) ± Low-Dose Involved-Field Radiation Therapy (15 to 25 Gy).
- **Unfavorable / Advanced-Stage Disease (Stage IIB, III, IV, Bulky X)**:
    - **4 to 6 cycles of ABVD** or **OEPA / OPPA** (Vincristine, Procarbazine, Prednisone, Doxorubicin) alternating with **COPP / BEACOPP**.
    - Overall 5-year survival in pediatric HL exceeds **>85% to 90%**.

#### B. Non-Hodgkin Lymphoma Management Protocol

- **Low Risk (Stage I & II)**: Short-duration intensive multi-agent chemotherapy regimens (3 to 6 months) including Cyclophosphamide, Vincristine, Methotrexate, and Prednisolone.
- **High Risk (Stage III & IV)**: Intensive multi-agent pulse chemotherapy combining High-Dose Methotrexate, Cytarabine, Etoposide, and Anthracyclines with mandatory **Intrathecal Methotrexate CNS prophylaxis**. Addition of anti-CD20 monoclonal antibody (**Rituximab**) improves survival in B-cell NHL to **>90%**.

---

### DOSAGE RULE: Comprehensive Pharmacotherapy Matrix for Pediatric Lymphomas

|Drug Name [⭐ High-Yield]|Mechanism of Action (Textbook Page) [⭐ High-Yield]|Dose [⭐ High-Yield]|Dosage / Route [⭐ High-Yield]|Frequency [⭐ High-Yield]|Key Features & Side Effects [⭐ High-Yield]|Start / Stop Criteria [⭐ High-Yield]|
|:--|:--|:--|:--|:--|:--|:--|
|**Doxorubicin (Adriamycin)**|Topoisomerase II inhibitor & DNA intercalator _(OP Ghai p.631)_|**25 mg/m²**per dose|IV slow infusion|Days 1 & 15 of **28-day ABVD cycle**|Component of ABVD; causes cardiotoxicity (arrhythmias, heart failure) & red urine|**Start**: Stage I–IV Hodgkin Lymphoma. **Stop**: Max cumulative dose 300 mg/m².|
|**Bleomycin**|Induces DNA strand scission by free radical generation _(OP Ghai p.631)_|**10 Units/m²**per dose|IV or IM injection|Days 1 & 15 of **28-day ABVD cycle**|Component of ABVD; causes dose-dependent pulmonary fibrosis & hyperpigmentation|**Start**: ABVD regimen for HL. **Stop**: Stop if pulmonary symptoms/PFT decline.|
|**Vinblastine**|Microtubule inhibitor; blocks mitotic spindle formation _(OP Ghai p.631)_|**6 mg/m²**per dose|IV push|Days 1 & 15 of **28-day ABVD cycle**|Component of ABVD; causes myelosuppression, peripheral neuropathy, vesicant|**Start**: ABVD regimen for HL. **Stop**: Complete 2–6 cycles.|
|**Dacarbazine (DTIC)**|Alkylating agent; inhibits DNA synthesis _(OP Ghai p.631)_|**375 mg/m²**per dose|IV infusion|Days 1 & 15 of **28-day ABVD cycle**|Component of ABVD; causes severe nausea/vomiting, myelosuppression|**Start**: ABVD regimen for HL. **Stop**: Complete 2–6 cycles.|
|**Rituximab**|Monoclonal anti-CD20 antibody; induces B-cell lysis _(OP Ghai p.633)_|**375 mg/m²**body surface area|IV infusion|**Once weekly** for 4 to 8 doses|Target therapy for mature B-cell NHL (Burkitt/DLBCL); risk of infusion reactions|**Start**: CD20+ B-cell Non-Hodgkin Lymphoma. **Stop**: Complete protocol doses.|

---

### Clinical Pearl

> **The distinction between Stage III and Stage IV Hodgkin Lymphoma rests on whether extranodal involvement is localized/contiguous (Stage IIE/IIIE) or diffuse/disseminated (Stage IV).** Diffuse hematogenous infiltration of the liver, bone marrow, or lung parenchyma automatically elevates the disease to **Stage IV**, requiring intensive systemic combination chemotherapy.

---

### Exam Trap

- **The Mix-up**: Applying the **Ann Arbor Staging System** to pediatric **Non-Hodgkin Lymphoma (NHL)**.
- **Distinguishing Fact**: **Ann Arbor staging is designed for Hodgkin Lymphoma (which spreads contiguously along nodal chains).** Pediatric NHL spreads rapidly and non-contiguously; therefore, pediatric oncologists strictly use the **St. Jude / Murphy Staging System**, where any mediastinal, primary intra-abdominal, or epidural tumor is automatically classified as **High-Risk Stage III**, regardless of nodal boundaries.

---

### Diagram Guide: Visual Reference

### Diagram 1: Anatomical Stages of the Modified Ann Arbor Staging System

(Cross-reference in text: "See Diagram 1 for Ann Arbor staging anatomical boundaries.")

- **Type**: Anatomical schematic diagram.
- **Outline shape to draw**: Full body human silhouette divided horizontally by the diaphragm line.
- **Labels in order**:
    1. **Stage I**: Single enlarged cervical lymph node group above diaphragm.
    2. **Stage II**: Cervical and axillary lymph node groups (two regions on same side of diaphragm).
    3. **Stage III**: Cervical (above) and para-aortic/splenic (below) node groups (both sides of diaphragm).
    4. **Stage IV**: Diffuse parenchymal involvement of liver, lungs, and bone marrow.
- **Arrows/connections**: Nodal Region I → Nodal Region II (Same Side) → Diaphragm Crossing (Stage III) → Diffuse Extranodal Dissemination (Stage IV).
- **Extra Mark Annotation**: The diaphragm serves as the primary anatomical landmark dividing Stage II (ipsilateral) from Stage III (bilateral).

---

### 9. Complications & Prognosis [⭐ High-Yield]

- **Oncological Emergencies**:
    1. **Superior Vena Cava (SVC) Syndrome**: Mediastinal mass compressing the SVC and trachea; managed urgently with IV Dexamethasone and emergency chemotherapy.
    2. **Acute Tumor Lysis Syndrome (TLS)**: Rapid cell lysis in high-grade NHL causing hyperuricemia, hyperkalemia, hyperphosphatemia, and acute renal failure.
    3. **Spinal Cord Compression**: Epidural tumor mass causing acute paraplegia.
- **Prognosis**:
    - Hodgkin Lymphoma: **Overall survival exceeds >85% to 90%** with modern risk-adapted ABVD chemotherapy.
    - Non-Hodgkin Lymphoma: **Long-term event-free survival is 70% to 90%** depending on stage and histology.

---

### 10. Mnemonic / Memory Palace [⭐ High-Yield]

#### Mnemonic: S-T-A-G-E-S (Hodgkin & Non-Hodgkin Lymphoma Staging)

- **S** - **Single Nodal Region (Stage I)**: Modified Ann Arbor stage I
- **T** - **Two Regions, Same Side of Diaphragm (Stage II)**: Ann Arbor stage II
- **A** - **Abdominal / Both Sides of Diaphragm (Stage III)**: Ann Arbor stage III (III₁ upper, III₂ lower)
- **G** - **Gross Disseminated Organs (Stage IV)**: Diffuse liver, marrow, or lung involvement
- **E** - **Extranodal Extension (E) & Excisional Biopsy**: Contiguous extension mark & diagnostic gold standard
- **S** - **St. Jude / Murphy System for NHL**: Specific staging system for childhood non-Hodgkin lymphoma

---

### Quick Revision

- **Hodgkin Lymphoma Staging**: **Modified Ann Arbor System** (Stage I to IV based on relationship to the diaphragm).
- **Non-Hodgkin Lymphoma Staging**: **St. Jude / Murphy Staging System** (Stage I to IV; Stage III includes all mediastinal and intra-abdominal tumors).
- **"B Symptoms" Definition**: Unexplained weight loss **>10%**, fever **>38°C**, and drenching night sweats.
- **Bulky Disease (X)**: Single mass **>10 cm** or mediastinal mass **>1/3 transverse chest width**.
- **Diagnostic Gold Standard**: **Excisional lymph node biopsy** (showing Reed-Sternberg cells in HL) + **Whole-body 18F-FDG PET-CT scan** for staging.
- **Primary Chemotherapy**: **ABVD** (Doxorubicin, Bleomycin, Vinblastine, Dacarbazine) for HL; intensive multi-agent regimens with Rituximab for NHL.

---

### One-Line Exam Opener

- **Lymphoma staging in pediatric oncology relies on anatomical disease extent—using the Modified Ann Arbor system for Hodgkin lymphoma based on diaphragm boundaries and B-symptom modifiers, and the St. Jude/Murphy system for Non-Hodgkin lymphoma—to guide risk-adapted multi-agent chemotherapy regimens yielding overall survival rates exceeding 85% to 90%.**

---

🧩 I could generate an interactive set of practice flashcards or a short clinical case quiz covering pediatric lymphoma staging, PET-CT interpretation, or ABVD chemotherapy dosage calculations to help test your recall before the university exam.