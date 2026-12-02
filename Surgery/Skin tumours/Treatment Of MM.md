[[C19 Skin tumours]]
### Mark Weightage: 5 Marks

# Treatment of Malignant Melanoma

### Definition [⭐ High-Yield]

**Treatment of malignant melanoma** consists of a multimodal oncological strategy centered on definitive surgical excision with standardized thickness-guided margins, regional lymphatic staging via **Sentinel Lymph Node Biopsy (SLNB)**, and systemic administration of **targeted BRAF/MEK inhibitors** or **immune checkpoint inhibitors** for advanced, recurrent, or metastatic disease.

---

### Treatment Algorithm & Pathophysiology [⭐ High-Yield]

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[Suspicious Pigmented Lesion ABCDE Criteria]:::primary --> B[Diagnostic Excision Biopsy: 2-3 mm Margin + Subdermal Fat Cuff]:::primary
B --> C[Histopathological Evaluation: Breslow Thickness & Ulceration]:::primary

C --> D{Staging & Breslow Thickness Category}:::warning

D -->|Tis: Melanoma In Situ| E[Wide Local Excision: 5 mm Clearance Margin]:::success
D -->|Breslow <1.0 mm T1| F[Wide Local Excision: 1 cm 10 mm Margin]:::success
D -->|Breslow >1.0 mm T2-T4| G[Wide Local Excision: 2 cm 20 mm Margin]:::warning

G --> H{Lymph Node & Metastatic Evaluation}:::warning

H -->|T2a & Greater: Breslow ≥0.8 mm| I[Sentinel Lymph Node Biopsy SLNB using Dual Tracers]:::primary
I -->|SLNB Positive / Node Macrometastasis| J[Completion Lymphadenectomy for Regional Control]:::danger
I -->|SLNB Negative| K[Routine Clinical & Dermoscopic Surveillance]:::success

H -->|Stage IV / Visceral / Metastatic Disease| L{Molecular Mutation Screening: BRAF V600}:::warning

L -->|BRAF V600 Mutated 50%| M[Targeted Therapy: Dabrafenib + Trametinib / Vemurafenib]:::success
L -->|BRAF Wild-Type / Immunogenic| N[Immunotherapy: Anti-PD-1 Nivolumab / Anti-CTLA-4 Ipilimumab]:::success
```

---

### Primary Surgical Management (Wide Local Excision) [⭐ High-Yield]

#### 1. Diagnostic Excision Biopsy

- **Standard Technique**: Complete excisional biopsy under local anesthesia with a **2 to 3 mm normal skin clearance margin** and an intact cuff of subdermal fat.
- **Incision Biopsy**: Strictly restricted to exceptionally large facial or acral lesions where complete excision would cause major cosmetic or functional disfigurement.

#### 2. Definitive Surgical Margins (Thickness-Guided Resection) [⭐ High-Yield]

Following histopathological staging, wide local excision down to the deep muscular fascia is performed based on the **Breslow thickness**:

- **Melanoma In Situ (Tis / Lentigo Maligna)**: Complete wide local excision with a **5 mm clearance margin**.
- **Breslow Thickness <1.0 mm (T1)**: Wide local excision with a **1 cm (10 mm) clearance margin**.
- **Breslow Thickness >1.0 mm (T2, T3, T4)**: Wide local excision with a **2 cm (20 mm) clearance margin**.
- _Surgical Rule_: Randomized controlled trials confirm that margins wider than 2 cm provide no additional survival or local recurrence benefit.

---

### Regional Lymph Node Management [⭐ High-Yield]

#### 1. Sentinel Lymph Node Biopsy (SLNB) [⭐ High-Yield]

- **Indications**: Offered as a staging procedure to all patients with **T2a disease and greater (Breslow thickness ≥0.8 mm or any thickness with ulceration)**.
- **Dual-Tracer Localization Technique**: Performed by injecting technetium-99m-labeled colloid radioisotope (peritumoral/subareolar) combined with intraoperative patent blue or methylene blue dye, or fluorescent indocyanine green (ICG) / fluorescein.
- **Clinical Significance**: The sentinel node is the first draining lymph node in the regional basin. A negative SLNB spares the patient the morbidity of radical lymphadenectomy.

#### 2. Completion Lymphadenectomy

- **Indication**: Recommended for regional locoregional control when the sentinel node demonstrates macrometastases or when regional lymph nodes are clinically/radiologically palpable (N1–N3 disease).

---

### Systemic Targeted Therapy & Immunotherapy [⭐ High-Yield]

Systemic therapy is indicated in stage III/IV metastatic disease or as adjuvant treatment in high-risk resected disease:

#### 1. Targeted Therapy (BRAF / MEK Inhibitors) [⭐ High-Yield]

- Approximately **50% of malignant melanomas harbor an activating BRAF V600 mutation** that locks the mitogen-activated protein kinase (MAPK) signaling pathway in the "ON" position.
- **BRAF Inhibitors**: **Dabrafenib** or **Vemurafenib** selectively block the mutated BRAF kinase.
- **MEK Inhibitors**: **Trametinib** inhibits MEK1/2 downstream, stopping cell growth and promoting apoptosis. Combining dabrafenib with trametinib prevents acquired resistance via MAPK pathway reactivation.

#### 2. Immunotherapy (Immune Checkpoint Inhibitors) [⭐ High-Yield]

- Melanoma evades immune detection by upregulating T-cell inhibitory checkpoints.
- **Anti-PD-1 Antibodies**: **Nivolumab** or **Pembrolizumab** block PD-1 signaling on T-lymphocytes, restoring antitumor T-cell activity.
- **Anti-CTLA-4 Antibodies**: **Ipilimumab** blocks CTLA-4, releasing the brake on T-cell activation.

---

### Role of Radiotherapy [⭐ High-Yield]

- Cutaneous melanoma is relatively radioresistant.
- **Indications**: Palliative external beam radiotherapy (~30 Gy) is reserved for symptomatic, unresectable brain metastases or painful skeletal/bone deposits.

---

### Complications of Treatment [⭐ High-Yield]

- **Lymphedema**: Secondary to radical completion lymphadenectomy of the axillary or inguinal basins.
- **Immune-Related Adverse Events (irAEs)**: Checkpoint inhibitors cause severe autoimmune colitis, pneumonitis, hepatitis, hypophysitis, and thyroiditis.
- **Targeted Therapy Toxicity**: Pyrexia, severe skin rash, photosensitivity, and secondary cutaneous squamous cell carcinomas.

---

### Prognosis [⭐ High-Yield]

- **Regional Nodal Status**: The single **most important overall prognostic factor**; once regional nodes contain clinical metastases, 70–85% of patients harbor occult distant metastases.
- **Breslow Thickness**: The primary prognostic factor in localized (Stage I & II) disease.

---

### Clinical Pearl

When planning surgical resection for cutaneous melanoma, **never perform an immediate wide excision (>1–2 cm) prior to histological confirmation**. Always perform a narrow (2–3 mm) excisional biopsy first to determine the exact Breslow thickness, which dictates the definitive surgical clearance margin and SLNB eligibility.

---

### Exam Trap

- **The Mix-up**: Recommending routine radical lymph node dissection for all patients with melanoma regardless of nodal status, or using margins wider than 2 cm for thick lesions.
- **The Distinguishing Fact**: Elective lymph node dissection in node-negative patients offers no survival benefit and has been replaced by **Sentinel Lymph Node Biopsy (SLNB)**; furthermore, **surgical margins >2 cm do not improve survival**.

---

### Dosage Rule (Targeted & Immunotherapy Regimens)

#### 1. Dabrafenib + Trametinib

- **Name**: Dabrafenib + Trametinib
- **Mechanism of Action**: Dabrafenib selectively inhibits mutated BRAF V600 kinase; Trametinib inhibits MEK1/2 kinases downstream in the MAPK pathway.
- **Dose**: Dabrafenib 150 mg + Trametinib 2 mg.
- **Dosage / Route**: Oral administration.
- **Frequency**: Dabrafenib 150 mg BD (twice daily) + Trametinib 2 mg OD (once daily).
- **Features**: First-line targeted therapy for unresectable or metastatic BRAF V600-mutated melanoma.
- **Side Effects**: Chills, pyrexia, severe fatigue, skin rash, arthralgia, and secondary cutaneous neoplasms.
- **When to Start / Stop**: Start upon molecular confirmation of a BRAF V600 mutation in Stage III/IV melanoma; continue until disease progression or unmanageable toxicity.

#### 2. Nivolumab

- **Name**: Nivolumab
- **Mechanism of Action**: Human IgG4 monoclonal antibody that blocks Programmed Death-1 (PD-1) receptors on T-cells, preventing immune suppression by tumor PD-L1.
- **Dose**: 240 mg or 480 mg.
- **Dosage / Route**: Intravenous (IV) infusion over 30 minutes.
- **Frequency**: 240 mg IV every 2 weeks OR 480 mg IV every 4 weeks.
- **Features**: Immune checkpoint inhibitor for adjuvant or metastatic melanoma.
- **Side Effects**: Immune-related colitis, pneumonitis, endocrinopathies, and severe hepatitis.
- **When to Start / Stop**: Start in stage III/IV resected or unresectable disease; continue for up to 12–24 months or until disease progression.

---

### Diagram Guide

### Diagram 1: Thickness-Guided Surgical Excision Margins

(Number sequentially within the answer — Diagram 1)

- **Type**: Operative surgical margin schematic diagram.
- **Outline shape to draw**: Concentric oval surgical excision rings around a primary central melanoma.
- **Labels in order**:
    1. _Primary Melanoma Site_ — central index lesion.
    2. _2–3 mm Diagnostic Biopsy Margin_ — initial excisional biopsy line.
    3. _5 mm Clearance Margin Ring_ — for Melanoma In Situ (Tis).
    4. _1 cm (10 mm) Clearance Margin Ring_ — for Breslow thickness <1.0 mm.
    5. _2 cm (20 mm) Clearance Margin Ring_ — for Breslow thickness >1.0 mm.
- **Annotation worth extra marks**: _"Surgical excision margins are dictated strictly by Breslow thickness; clearance margins wider than 2 cm provide no additional survival advantage."_

---

### Diagram 2: Dual Tracer Sentinel Lymph Node Biopsy (SLNB)

(Number sequentially within the answer — Diagram 2)

- **Type**: Procedural lymphatic mapping diagram.
- **Outline shape to draw**: Cutaneous primary lesion with lymphatic channels draining to the regional axillary/inguinal nodal basin.
- **Labels in order**:
    1. _Primary Tumor Injection Site_ — peritumoral subareolar/intradermal injection.
    2. _Technetium-99m Radioisotope_ — localized with gamma probe (Hot Node).
    3. _Patent Blue / Methylene Blue Dye_ — visualizes blue lymphatic trunk & Blue Node.
    4. _Sentinel Lymph Node (First Echelon Node)_ — first draining node excised for histology.
- **Annotation worth extra marks**: _"SLNB identifies micrometastatic nodal spread in patients with Breslow thickness ≥0.8 mm, sparing node-negative patients the morbidity of full lymphadenectomy."_

---

### Mnemonic / Memory Palace

#### Topic Mnemonic: M-E-L-A-N-O-M-A

- **M** – **M**argins of excision: 5 mm for In Situ, 1 cm for <1 mm thickness, 2 cm for >1 mm thickness.
- **E** – **E**xcisional biopsy with a 2–3 mm margin is the diagnostic standard.
- **L** – **L**ymph node status is the single most important overall prognostic factor.
- **A** – **A**nti-PD-1 (Nivolumab) and Anti-CTLA-4 (Ipilimumab) immune checkpoint inhibitors.
- **N** – **N**o benefit from surgical excision margins wider than 2 cm.
- **O** – **O**ffered SLNB for T2a disease and greater (Breslow thickness ≥0.8 mm).
- **M** – **M**APK pathway target: Dabrafenib + Trametinib for BRAF V600 mutated tumors.
- **A** – **A**djuvant completion lymphadenectomy indicated for positive sentinel nodes.

---

### Quick Revision

- **Diagnostic Biopsy**: Complete excisional biopsy with a **2–3 mm margin** and subdermal fat cuff.
- **Definitive Excision Margins**: In Situ = **5 mm**; <1.0 mm thickness = **1 cm**; >1.0 mm thickness = **2 cm**.
- **SLNB Criteria**: Indicated for Stage T2a and above (**Breslow thickness ≥0.8 mm** or ulcerated) using dual radiotracer and blue dye.
- **Systemic Therapies**:
    - _BRAF V600 Mutated (50%)_: Dabrafenib (BRAF inhibitor) + Trametinib (MEK inhibitor).
    - _Immunotherapy_: Nivolumab/Pembrolizumab (Anti-PD-1) and Ipilimumab (Anti-CTLA-4).
- **Prognostic Key**: Breslow thickness for primary tumor; **regional node status** for overall survival.

---

### One-Line Exam Opener

_Treatment of malignant melanoma is guided by histopathological Breslow thickness, combining primary diagnostic excisional biopsy (2–3 mm margin) with definitive thickness-based wide local excision (5 mm to 2 cm margins), staging via dual-tracer sentinel lymph node biopsy for lesions ≥0.8 mm, and targeted BRAF/MEK inhibitors (dabrafenib + trametinib) or immune checkpoint inhibitors (nivolumab/ipilimumab) for advanced disease._