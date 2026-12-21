[[C15-Nephrology]]
# Hematuria (Causes & Approach)

**Exam Mark-Weightage Calibration:** **5 Marks / Answer Depth** _(Formatted for ~3 pages structured written answer reproduction under university exam conditions with Definition, Etiology & Causes, Obsidian-compatible Mermaid Flowchart, Glomerular vs. Non-Glomerular Differential Table, Clinical Pearl, Exam Trap, Diagram Guide, Memory Palace, and Quick Revision)._

---

## 1. Definition [⭐ High-Yield]

**Hematuria** is defined as the abnormal presence of red blood cells (RBCs) in the urine [Davidson 2 p. 391].

- **Gross / Macroscopic Hematuria:** Visible red, pink, tea-colored, or cola-colored discoloration of urine, detectable by the naked eye (requires as little as 1 mL of blood per liter of urine) [Davidson 2 p. 391, Marrow Vol 3 p. 742].
- **Microscopic / Non-Visible Hematuria (NVH):** Urine normal in color, but microscopic examination demonstrates **≥3 RBCs per high-power field (HPF)** on centrifuged urine sediment, or persistent positive dipstick testing (confirmed on 2 out of 3 consecutive dipstick tests) [Davidson 2 p. 391, Marrow Vol 3 p. 742, 756].

---

## 2. Etiology & Causes (Classified) [⭐ High-Yield]

Etiologically, hematuria is categorized into three primary anatomical and systemic domains [Davidson 2 p. 391, Marrow Vol 3 p. 742]:

```
                            ┌──────────────────────────────────────────┐
                            │           ETIOLOGY OF HEMATURIA          │
                            └────────────────────┬─────────────────────┘
                                                 │
   ┌─────────────────────────────────────────────┼─────────────────────────────────────────────┐
   ▼                                             ▼                                             ▼
┌──────────────────────────────┐              ┌──────────────────────────────┐              ┌──────────────────────────────┐
│ A. UROLOGICAL CAUSES (90%)   │              │ B. NEPHROLOGICAL /           │              │ C. HEMATOLOGICAL & SYSTEMIC  │
│    (Lower / Upper Tract)     │              │    GLOMERULAR CAUSES (9%)    │              │    CAUSES (1%)               │
├──────────────────────────────┤              ├──────────────────────────────┤              ├──────────────────────────────┤
│ 1. Malignancies (Most common │              │ 1. Primary Glomerulopathy:   │              │ 1. Coagulation Disorders:    │
│    cause of gross NVH >40y): │              │    • IgA Nephropathy (most   │              │    • Warfarin / Heparin toxicity │
│    • Carcinoma Bladder       │              │      common primary GN)      │              │    • Hemophilia A & B        │
│      (most common urological)│              │    • Post-Streptococcal GN   │              │    • Severe Thrombocytopenia │
│    • Renal Cell Carcinoma    │              │      (PSGN)                  │              │ 2. Intravascular Hemolysis:  │
│    • Prostate Carcinoma      │              │    • Rapidly Progressive GN  │              │    • Sickle Cell Trait /     │
│    • Ureteral Urothelial Ca  │              │      (RPGN / ANCA)           │      Disease (papillary       │
│ 2. Calculi / Stones:         │              │    • Thin Basement Membrane  │      necrosis)               │
│    • Nephrolithiasis         │              │      Disease                 │    • Paroxysmal Nocturnal    │
│    • Ureterolithiasis        │              │    • Alport Syndrome         │      Hemoglobinuria (PNH)    │
│    • Vesical Calculi         │              │ 2. Secondary Glomerulopathy: │              │ 3. Exercise-Induced:         │
│ 3. Infection & Inflammation: │              │    • Lupus Nephritis (SLE)   │              │    • Strenuous marathon      │
│    • Acute Cystitis / UTI    │              │    • Henoch-Schönlein        │      running ("runner's      │
│    • Acute Pyelonephritis    │              │      Purpura (HSP)           │      hematuria")             │
│    • Prostatitis             │              │    • Anti-GBM / Goodpasture  │              │                              │
│    • Urogenital Tuberculosis │              │ 3. Vascular & Cystic:        │              │                              │
│ 4. Benign Prostatic          │              │    • ADPKD                   │              │                              │
│    Hyperplasia (BPH)         │              │    • Renal Vein Thrombosis   │              │                              │
└──────────────────────────────┘              └──────────────────────────────┘              └──────────────────────────────┘
```

---

## 3. Diagnostic Approach & Testing Algorithm (with Flowchart) [⭐ High-Yield]

### The 40/5/1 Rule for Glomerular Hematuria

Microscopic urine sediment examination confirms a **Glomerular origin** of hematuria if it satisfies the **40/5/1 Rule**[Marrow Vol 3 p. 742, 756]:

- **≥40% Dysmorphic RBCs** (distorted, fragmented cell membranes) [Davidson 2 p. 391, Marrow Vol 3 p. 742, 756].
- **≥5% Acanthocytes** ("Mickey Mouse" shaped RBCs with characteristic membrane blebs) [Marrow Vol 3 p. 742, 743, 756].
- **≥1 Red Blood Cell (RBC) Cast** (pathognomonic hallmark of active glomerular inflammation/nephritis) [Davidson 2 p. 391, Marrow Vol 3 p. 742, 746, 756].

### Diagnostic Flowchart

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px

A[High-Colored / Red / Tea / Cola-Colored Urine Presentation]:::primary --> B{Urine Dipstick Test for Blood}:::primary
B -->|Negative| C[Non-Blood Pigmenturia: Porphyria / Beetroot Intake / Rifampicin]:::warning
B -->|Positive| D[Centrifugation of Urine at 1600 rpm for 5 minutes]:::warning

D --> E{Supernatant Appearance}:::warning
E -->|Clear Supernatant + Red RBC Pellet| F[TRUE HEMATURIA: Examine RBC Morphology under Phase-Contrast]:::danger
E -->|High-Colored Supernatant| G{Sample Undisturbed for 3–6 Hours}:::danger

G -->|Fades Short Half-Life| H[Myoglobinuria: Rhabdomyolysis / Severe Muscle Injury]:::warning
G -->|Persistent Long Half-Life| I[Hemoglobinuria: Intravascular Hemolysis / Mismatched Transfusion]:::danger

F --> J{RBC Microscopy & 40/5/1 Criteria}:::primary
J -->|≥40% Dysmorphic RBCs OR ≥5% Acanthocytes OR RBC Casts| K[GLOMERULAR HEMATURIA: IgA Nephropathy, PSGN, Lupus Nephritis → Consult Nephrology & Renal Biopsy]:::danger
J -->|Isomorphic / Normal / Crenated RBCs No Casts| L[NON-GLOMERULAR / UROLOGICAL: Bladder Carcinoma, Calculi, UTI → Consult Urology & USG / CT Urogram / Cystoscopy]:::success
```

---

## 4. Differential Diagnosis: Glomerular vs. Non-Glomerular Hematuria [⭐ High-Yield]

|Feature|Glomerular Hematuria|Non-Glomerular / Urological Hematuria|
|:--|:--|:--|
|**Urine Color**|**Brown, tea-colored, or cola-colored** [Davidson 2 p. 391, Marrow Vol 3 p. 742]|**Bright red or pink** with blood clots [Davidson 2 p. 391, Marrow Vol 3 p. 742]|
|**Blood Clots**|**ABSENT** (urinary fibrinolysis in nephron) [Davidson 2 p. 391]|**PRESENT** (vermiform/stringy clots) [Davidson 2 p. 391]|
|**RBC Morphology**|**Dysmorphic RBCs (≥40%) & Acanthocytes (≥5%)**[Davidson 2 p. 391, Marrow Vol 3 p. 742, 743, 756]|**Isomorphic / Normal / Crenated RBCs**[Davidson 2 p. 391, Marrow Vol 3 p. 743]|
|**Urinary Casts**|**RBC Casts present** (pathognomonic) [Davidson 2 p. 391, Marrow Vol 3 p. 742, 746, 756]|Absent [Marrow Vol 3 p. 742]|
|**Co-existing Proteinuria**|**Significantly present (>500 mg/day to >3.5 g/day)**[Davidson 2 p. 391, Marrow Vol 3 p. 742, 756]|Absent or minimal (<500 mg/day) [Marrow Vol 3 p. 742, 756]|
|**Associated Clinical Signs**|Hypertension, periorbital edema, oliguria [Davidson 2 p. 391, Marrow Vol 3 p. 775]|Dysuria, frequency, loin pain, voiding symptoms [Davidson 2 p. 391, 412]|
|**Primary Causes**|IgA Nephropathy, PSGN, Lupus Nephritis, RPGN [Davidson 2 p. 391, 399, Marrow Vol 3 p. 742]|Bladder cancer, RCC, BPH, Nephrolithiasis, UTI [Davidson 2 p. 391, 412, Marrow Vol 3 p. 742]|

---

## 5. Clinical Features & Associated Diagnostic Clues

- **Painful Hematuria:** Associated with acute Urinary Tract Infection (UTI/cystitis), acute Ureteric Colic (calculus disease), or passage of blood clots obstructing the ureter [Davidson 2 p. 391, 412].
- **Painless Gross Hematuria [⭐ Red Flag Sign]:** Highly suspicious for **urological malignancy (Bladder Carcinoma or Renal Cell Carcinoma)** until proven otherwise, especially in patients aged **>40 years** [Davidson 2 p. 391].
- **Syn-Pharyngitic Hematuria:** Visible hematuria occurring concurrently or within **1 to 3 days of an upper respiratory tract infection**, characteristic of **IgA Nephropathy** [Davidson 2 p. 398].
- **Post-Infectious Hematuria:** Tea-colored urine developing **1 to 3 weeks after a sore throat or skin infection**, characteristic of **Post-Streptococcal Glomerulonephritis (PSGN)** [Davidson 2 p. 391, Marrow Vol 3 p. 775].

---

## 6. Clinical Pearl

> **Clinical Pearl:** Always remember that **any patient aged >40 years presenting with unexplained, painless gross hematuria or persistent non-visible hematuria MUST undergo urgent flexible cystoscopy and CT Urography** to exclude underlying transitional cell bladder carcinoma or renal cell carcinoma [Davidson 2 p. 391]! Never attribute unexplained hematuria to anticoagulants without full urological evaluation [Davidson 2 p. 391]!

---

## 7. Exam Trap

### Exam Trap

- **The Mix-Up:** Assuming a dipstick positive for "blood" always means true hematuria, or confusing Hemoglobinuria/Myoglobinuria with Hematuria.
- **Distinguishing Fact:** Dipstick tests detect the pseudoperoxidase activity of heme, reacting positively to intact RBCs, free hemoglobin, and myoglobin [Davidson 2 p. 391, Marrow Vol 3 p. 742].
- **Resolution:** **Centrifuge the urine sample!** If the red pellet settles at the bottom leaving a clear supernatant, it is **TRUE HEMATURIA** [Marrow Vol 3 p. 742, 743]. If the supernatant remains dark red/brown, it is **Hemoglobinuria** (intravascular hemolysis) or **Myoglobinuria** (rhabdomyolysis) [Marrow Vol 3 p. 742, 743]!

---

## 8. Diagram Guide

### Diagram 1 : Isomorphic vs. Dysmorphic RBCs & Acanthocytes in Hematuria

_(Reference in text: See Section 3 & 4)_

- **Type:** Microscopic Cell Morphology Diagram.
- **Outline Shape to Draw:** Three distinct red blood cell morphology comparisons under microscopy.
- **Labels in Order:**
    1. **Isomorphic RBCs (Urological):** Biconcave, uniform smooth circular discs with central pallor.
    2. **Dysmorphic RBCs (Glomerular):** Fragmented, irregular, variable size with damaged cell membranes.
    3. **Acanthocytes (Glomerular Hallmark):** Ring-shaped RBCs with characteristic "Mickey Mouse" ear-like cytoplasmic blebs protruding from the membrane.
- **Extra Mark Annotation:** _"Presence of ≥5% acanthocytes or ≥40% dysmorphic RBCs confirms a glomerular basement membrane rupture."_

---

## 9. Mnemonic / Memory Palace

### Mnemonic for Urological Causes of Hematuria: "S-I-T-E-S" [⭐ High-Yield]

- **S** — **S**tones / Calculi (Nephrolithiasis, Ureterolithiasis, Bladder stones) [Davidson 2 p. 391, 412]
- **I** — **I**nfection / Inflammation (Cystitis, Pyelonephritis, Prostatitis, TB) [Davidson 2 p. 391]
- **T** — **T**umors / Malignancy (Bladder carcinoma, RCC, Prostate cancer) [Davidson 2 p. 391]
- **E** — **E**nlarged Prostate (BPH) [Davidson 2 p. 391]
- **S** — **S**urgical / Trauma / Catheterization injury [Davidson 2 p. 391]

### Memory Palace: "The Urology Outpatient Clinic"

Visualize walking through 3 stations in a urology outpatient room:

1. **Station 1 (The Dipstick Bench):** A nurse dipping a test strip into a tea-colored urine cup, then placing it in a centrifuge where red cells settle to the bottom (**Centrifugation Test**).
2. **Station 2 (The Microscope Station):** A pathologist observing phase-contrast microscopy, spotting **Mickey Mouse acanthocytes** and a dense **Red Blood Cell Cast** (**40/5/1 Rule for Glomerular Bleeding**).
3. **Station 3 (The Endoscopy Suite):** A urologist performing a **flexible cystoscopy** on a 50-year-old man with painless hematuria to inspect the bladder lining for papillary tumors (**Bladder Carcinoma Screening**).

---

## 10. Quick Revision & One-Line Exam Opener

### Quick Revision

- **Definition:** Presence of ≥3 RBCs/HPF on microscopy or positive dipstick test [Davidson 2 p. 391, Marrow Vol 3 p. 742].
- **Etiology Split:** Urological causes (90% - Carcinoma bladder, calculi, UTI, BPH); Nephrological causes (9% - IgA nephropathy, PSGN); Hematological (1%) [Davidson 2 p. 391, Marrow Vol 3 p. 742].
- **40/5/1 Rule (Glomerular):** ≥40% dysmorphic RBCs, ≥5% acanthocytes, ≥1 RBC cast [Marrow Vol 3 p. 742, 756].
- **Red Flag:** Painless gross hematuria in >40 years = Bladder/Renal Malignancy until proven otherwise → Cystoscopy + CT Urogram [Davidson 2 p. 391].

---

### One-Line Exam Opener

> **Hematuria is defined as the abnormal excretion of red blood cells in the urine (≥3 RBCs/HPF), categorized into urological causes (90% - bladder carcinoma, calculi, UTI), nephrological glomerular causes (9% - IgA nephropathy, PSGN), and hematological disorders (1%), differentiated at the bedside by urine centrifugation and microscopic evaluation of dysmorphic RBCs, acanthocytes, and RBC casts (the 40/5/1 rule).**