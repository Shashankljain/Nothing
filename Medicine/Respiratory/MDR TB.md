[[C17- Respiratory]]
# Multidrug-Resistant Tuberculosis (MDR-TB)

**Exam Mark-Weightage Calibration:** **5 Marks** _(Formatted for ~3 pages structured written answer reproduction under university exam conditions with Definition, Etiology & Risk Factors, Pathophysiology & Resistance Mechanisms with Mermaid Flowchart, Clinical Features & Suspicion, Diagnostic Workup & Molecular DST, Treatment Protocols & Pharmacotherapy Dosage Rules, Complications, Clinical Pearl, Exam Trap, Diagram Guides, Memory Palace, Quick Revision, and One-Line Exam Opener)._ [Davidson 1 p. 116, Davidson 2 p. 592]

---

## 1. Definition [⭐ High-Yield]

**Multidrug-Resistant Tuberculosis (MDR-TB)** is defined as infection caused by _Mycobacterium tuberculosis_ strains that demonstrate in-vitro resistance to at least **both Isoniazid (H) and Rifampicin (R)** simultaneously, with or without resistance to other first-line or second-line anti-tubercular drugs.

### Related Resistance Definitions [⭐ High-Yield]

- **Pre-Extensively Drug-Resistant TB (Pre-XDR-TB):** MDR-TB with additional resistance to any **fluoroquinolone**(Levofloxacin or Moxifloxacin).
- **Extensively Drug-Resistant TB (XDR-TB):** MDR-TB resistant to Isoniazid and Rifampicin, PLUS resistance to any fluoroquinolone AND at least one additional Group A drug (**Bedaquiline** or **Linezolid**).

---

## 2. Etiology / Causes / Risk Factors [⭐ High-Yield]

### A. Primary vs. Secondary Resistance Pathways

1. **Acquired (Secondary) Resistance [⭐ Most Common]:** Arises due to inadequate, incomplete, or irregular previous anti-TB therapy. Key drivers include:
    - Patient non-adherence or premature drug discontinuation.
    - Inappropriate drug regimens or inappropriate monotherapy.
    - Subtherapeutic drug concentrations (poor drug quality, malabsorption, or dosing errors).
    - Frequent supply chain interruptions of anti-TB drugs.
2. **Primary Resistance:** Direct transmission of an MDR-TB strain from an infectious index case to a previously uninfected individual.

---

### B. High-Risk Patient Groups for MDR-TB Screening [⭐ High-Yield]

- Patients who fail initial first-line anti-TB treatment (sputum positive at 5 months of treatment).
- Tuberculosis contacts of confirmed MDR-TB index cases.
- Previously treated TB patients presenting with disease relapse or treatment after loss to follow-up.
- Patients with co-existent **HIV/AIDS infection**.

---

## 3. Pathophysiology & Genetic Mechanisms of Resistance (with Flowchart) [⭐ High-Yield]

Unlike many bacteria, _Mycobacterium tuberculosis_ does not acquire drug resistance via horizontal gene transfer (plasmids or transposons). MDR-TB develops strictly through **spontaneous chromosomal gene mutations** selected by inadequate antibiotic pressure.

```
                     ┌──────────────────────────────────────────────┐
                     │    GENETIC MECHANISMS OF DRUG RESISTANCE     │
                     └──────┬───────────────────────────────────────┘
                                 │
   ┌─────────────────────────────┴─────────────────────────────┐
   ▼                                                           ▼
┌──────────────────────────────┐            ┌──────────────────────────────┐
│ 1. RIFAMPICIN RESISTANCE     │            │ 2. ISONIAZID RESISTANCE      │
├──────────────────────────────┤            ├──────────────────────────────┤
│ • Mutation in rpoB gene      │            │ • Mutation in KatG gene      │
│ • Alters β-subunit of RNA    │            │   (catalase-peroxidase)      │
│   polymerase, preventing     │            │   prevents INH activation    │
│   Rifampicin binding         │            │ • Mutation in InhA promoter  │
│   [Davidson 1 p. 116]        │            │   overexpresses target enzyme│
│                              │            │   [Davidson 1 p. 116]        │
└──────────────────────────────┘            └──────────────────────────────┘
```

---

### Pathophysiology Flowchart

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px

A[Irregular / Inadequate First-Line Anti-TB Therapy or Contact with MDR Case]:::primary --> B[Selective Survival of Mutated M. tuberculosis Strains rpoB & KatG/InhA]:::primary
B --> C[Selection Pressure Eliminates Sensitive Bacilli → Unchecked Multiplication of Resistant Mutants]:::warning

C --> D[MDR-TB STRAIN ESTABLISHED Resistant to Both Isoniazid & Rifampicin]:::danger
D --> E[Persistent Sputum Smear/Culture Positivity at >5 Months of Therapy]:::danger

E --> F[RAPID MOLECULAR DIAGNOSIS: GeneXpert MTB/RIF + Line Probe Assay LPAs]:::danger
F --> G[Immediate Initiation of All-Oral Second-Line Regimen: Bedaquiline + Levofloxacin + Linezolid]:::danger

G -->|24-Week Regimen Completion & Negative Culture Conversion| H[Bacillary Clearance, Scarring & Clinical Cure]:::success
```

---

## 4. Clinical Features & Suspicion

The clinical features of MDR-TB are identical to drug-susceptible pulmonary tuberculosis (chronic productive cough, fever with evening rise, night sweats, weight loss, hemoptysis, and apical cavitary consolidation).

**Key Clinical Suspicion Red Flags:**

- Persistence or worsening of symptoms despite >2 to 3 months of compliant first-line ATT.
- Failure of sputum smear or culture to convert to negative at month 2 or month 5 of treatment.

---

## 5. Diagnosis / Investigations [⭐ High-Yield]

Rapid diagnosis of MDR-TB relies on **molecular Nucleic Acid Amplification Tests (NAATs)** followed by phenotypic Drug Susceptibility Testing (DST).

```
                     ┌──────────────────────────────────────────────┐
                     │    DIAGNOSTIC WORKFLOW FOR SUSPECTED MDR-TB  │
                     └──────┬───────────────────────────────────────┘
                                 │
   ┌─────────────────────────────┼─────────────────────────────┐
   ▼                             ▼                             ▼
┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────────┐
│ 1. RAPID MOLECULAR   │ │ 2. LINE PROBE ASSAY  │ │ 3. PHENOTYPIC DST    │
│    NAAT (FIRST-LINE) │ │    (LPA)             │ │    (GOLD STANDARD)   │
├──────────────────────┤ ├──────────────────────┤ ├──────────────────────┤
│ • GeneXpert MTB/RIF  │ │ • First-Line LPA:    │ │ • Liquid Culture    │
│   (CBNAAT):          │ │   Detects KatG & InhA│   (MGIT):            │
│   Detects MTB DNA +  │ │   (INH resistance)   │   Confirms 2nd-line  │
│   Rifampicin rpoB    │ • Second-Line LPA:   │   susceptibility     │
│   mutation in <2 hrs │ │   Detects gyrA &     │ • Low-cost options:  │
│   [Davidson 2 p. 592]│ │   rrs (fluoroquinol- │   MODS, CRI, Nitrate │
└──────────────────────┘ │   ones & injectables)│   reductase assay    │
                         │   [Davidson 2 p. 592]│   [Davidson 2 p. 592]│
                         └──────────────────────┘ └──────────────────────┘
```

---

### Detailed Diagnostic Modalities [⭐ High-Yield]

1. **GeneXpert MTB/RIF (CBNAAT) [⭐ First-Line Rapid Test]:**
    - Automated real-time PCR assay that simultaneously detects _M. tuberculosis_ and **Rifampicin resistance (_rpoB_ gene mutation)** in less than **2 hours**. Rifampicin resistance serves as a reliable surrogate marker (~90% correlation) for MDR-TB.
2. **Line Probe Assays (LPAs):**
    - **First-Line LPA:** Confirms resistance to both Rifampicin (_rpoB_) and Isoniazid (_KatG_ high-level resistance and _InhA_ low-level resistance).
    - **Second-Line LPA:** Rapidly screens for Pre-XDR/XDR-TB by detecting resistance to fluoroquinolones (_gyrA_, _gyrB_) and second-line injectables (_rrs_, _eis_).
3. **Liquid Mycobacterial Culture & Phenotypic DST (MGIT) [⭐ Gold Standard]:**
    - Performed in liquid media (Mycobacteria Growth Indicator Tube - MGIT) to evaluate susceptibility to second-line drugs (Bedaquiline, Linezolid, Moxifloxacin, Clofazimine).
4. **Alternative Phenotypic DST Methods:**
    - Microscopically Observed Drug Susceptibility (MODS), Colorimetric Redox Indicator (CRI), and Nitrate Reductase Assays provide low-cost diagnostic alternatives in resource-limited settings.

---

## 6. Treatment / Management & Regimens (Dosage Rules) [⭐ High-Yield]

Management of MDR-TB requires an **all-oral second-line drug regimen** categorized according to WHO Drug Groupings:

```
                     ┌──────────────────────────────────────────────┐
                     │    WHO SECOND-LINE DRUG CATEGORIZATION       │
                     └──────┬───────────────────────────────────────┘
                                 │
   ┌─────────────────────────────┼─────────────────────────────┐
   ▼                             ▼                             ▼
┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────────┐
│ GROUP A (Include ALL │ │ GROUP B (Add 1 or 2) │ │ GROUP C (Add to      │
│ 3 core agents)       │ ├──────────────────────┤ │ Complete Regimen)    │
├──────────────────────┤ │ • Clofazimine   │ ├──────────────────────┤
│ • Levofloxacin /     │ │ • Cycloserine /      │ │ • Ethambutol    │
│   Moxifloxacin  │   Terizidone      │ │ • Delamanid     │
│ • Bedaquiline   │ └──────────────────────┘ │ • Pyrazinamide       │
│ • Linezolid │                          │ • Meropenem +        │
│   [Davidson 1 p. 116]│                          │   Co-amoxiclav  │
└──────────────────────┘                          └──────────────────────┘
```

---

### Pharmacotherapy & Dosage Protocols (Dosage Rules) [⭐ High-Yield]

#### 1. Bedaquiline (Group A Diarylquinoline Agent)

- **Name:** Bedaquiline.
- **Mechanism of Action:** (Davidson Textbook Vol 1 p. 116). Directly inhibits the proton pump of mycobacterial **ATP synthase** (subunit c), depleting intracellular ATP energy generation in both active and dormant bacilli.
    
    ```
    Bedaquiline → Inhibits Mycobacterial ATP Synthase → Depletes Intracellular ATP → Bacillary Death
    ```
    
- **Target / Enzyme:** Mycobacterial ATP Synthase.
- **Dose & Frequency:**
    - **Loading Dose:** **400 mg PO once daily (OD)** for the first 2 weeks.
    - **Maintenance Dose:** **200 mg PO three times weekly (TIW)** (given at least 48 hours apart) for the remaining 22 weeks (Total treatment duration = **24 weeks**).
- **Dosage / Route:** Oral (PO) tablet taken with food.
- **Features:** Core novel bactericidal agent in all-oral MDR-TB regimens.
- **Side Effects:** **QTc prolongation** (requires routine baseline and monthly ECG monitoring), hepatic transaminase elevation.
- **When to Start / Stop:** Initiate immediately upon confirmation of MDR-TB; stop at 24 weeks.

#### 2. Linezolid (Group A Oxazolidinone Agent)

- **Name:** Linezolid.
- **Mechanism of Action:** (Davidson Textbook Vol 1 p. 116). Binds to the 23S ribosomal RNA of the 50S bacterial ribosomal subunit, preventing formation of the 70S initiation complex and inhibiting protein synthesis.
- **Dose:** **600 mg PO once daily (OD)**. _(May be reduced to 300 mg OD after 2 to 3 months if adverse effects arise)_.
- **Dosage / Route:** Oral (PO) tablet.
- **Frequency:** Once daily (OD).
- **Side Effects:** **Bone marrow suppression** (anemia, thrombocytopenia), **peripheral neuropathy**, **optic neuritis**, lactic acidosis, weak MAO inhibition (risk of serotonin syndrome if combined with SSRIs).
- **When to Start / Stop:** Give throughout the intensive phase of MDR-TB therapy; monitor complete blood counts monthly.

#### 3. Moxifloxacin / Levofloxacin (Group A Fluoroquinolone Agent)

- **Name:** Moxifloxacin / Levofloxacin.
- **Mechanism of Action:** Inhibits bacterial **DNA gyrase (topoisomerase II)**, blocking DNA replication and transcription.
- **Dose:** **Moxifloxacin 400 mg PO once daily (OD)** OR **Levofloxacin 750 mg to 1000 mg PO once daily (OD)**.
- **Side Effects:** QTc prolongation, tendinitis / tendon rupture, arthralgia, gastrointestinal upset.

---

## 7. Complications & Treatment Failure

1. **Amplification to Pre-XDR and XDR-TB:** Development of additional resistance to fluoroquinolones or Bedaquiline due to poor treatment adherence.
2. **Severe Drug Toxicities:** Synergistic **QTc prolongation and cardiac arrhythmias** when combining Bedaquiline, Moxifloxacin, and Delamanid.
3. **Irreversible Organ Damage:** Permanent optic atrophy (Linezolid/Ethambutol), severe peripheral neuropathy (Linezolid/Cycloserine), and irreversible ototoxicity (if aminoglycosides used).
4. **Treatment Failure & High Mortality:** Persistently positive sputum cultures at month 5 or later.

---

## 8. Clinical Pearl

> **Clinical Pearl:** Always perform a **baseline 12-lead ECG and monitor QTc intervals monthly** when starting an all-oral MDR-TB regimen! **Bedaquiline**, **Moxifloxacin**, and **Delamanid** all cause additive **QTc prolongation**. If the QTc interval exceeds **>500 ms**, hold the offending QT-prolonging drugs immediately and correct serum potassium, magnesium, and calcium levels!

---

## 9. Exam Trap

### Exam Trap

- **The Mix-Up:** Assuming that a patient with Rifampicin resistance on GeneXpert can be safely treated by simply adding one second-line drug (e.g., Ciprofloxacin) to their existing first-line regimen.
- **Distinguishing Fact:** **NEVER add a single drug to a failing regimen!** Adding a single drug to an ineffective regimen rapidly selects out mutants resistant to that new drug, driving the evolution of XDR-TB.
- **Resolution:** **Replace the failing regimen entirely with a standard multi-drug all-oral MDR-TB regimen (Bedaquiline + Moxifloxacin + Linezolid + Clofazimine)!**

---

## 10. Diagram Guides

### Diagram 1 : Chromosomal Mutations in MDR-TB Resistance

_(Reference in text: See Section 3 - Pathophysiology)_

- **Type:** Molecular Genetics Schema.
- **Outline Shape to Draw:** Bacterial chromosome circle showing key gene loci.
- **Labels in Order:**
    1. **rpoB Gene Mutation:** Alters RNA polymerase → Rifampicin Resistance.
    2. **KatG / InhA Mutations:** Inhibits catalase-peroxidase / enoyl-ACP reductase → Isoniazid Resistance.
    3. **gyrA / gyrB Mutations:** Alters DNA gyrase → Fluoroquinolone Resistance.
    4. **ATP Synthase Gene Mutation:** Bedaquiline resistance target.
- **Extra Mark Annotation:** _"MDR-TB resistance arises strictly via spontaneous chromosomal point mutations, NOT plasmids."_

---

### Diagram 2 : Diagnostic & Treatment Pathway for MDR-TB

_(Reference in text: See Section 5 - Diagnosis & Section 6 - Management)_

- **Type:** Clinical Triage Algorithm.
- **Outline Shape to Draw:** Flow diagram from initial suspicion to treatment delivery.
- **Labels in Order:**
    1. **Suspected MDR Case:** Preserved fever/cough or Treatment Failure at 5 months.
    2. **GeneXpert MTB/RIF:** Rifampicin resistance detected (_rpoB_) in <2 hours.
    3. **Second-Line LPA:** Rule out fluoroquinolone resistance.
    4. **All-Oral Regimen:** Bedaquiline + Levofloxacin + Linezolid + Clofazimine × 24 weeks.
- **Extra Mark Annotation:** _"GeneXpert provides rapid diagnosis of Rifampicin resistance within 2 hours."_

---

## 11. Mnemonic / Memory Palace

### Mnemonic for Core Oral MDR-TB Regimen: "B-L-A-C-K" [⭐ High-Yield]

- **B** — **B**edaquiline (ATP synthase inhibitor; monitor QTc)
- **L** — **L**inezolid (50S ribosome inhibitor; monitor blood counts)
- **A** — **A**spirate / Sputum GeneXpert for rapid diagnosis
- **C** — **C**lofazimine (Alternative oral Group B agent)
- **K** — **K**illing via Fluoroquinolones (**M**oxifloxacin / **L**evofloxacin)

### Memory Palace: "The Molecular Tuberculosis Reference Lab"

Visualize walking through 2 loci in a specialized MDR-TB treatment center:

1. **Locus 1 (The GeneXpert Diagnostic Suite):** A technician loading a sputum sample into a **GeneXpert cartridge**, which displays a red alert: _"M. tuberculosis DETECTED — Rifampicin Resistance DETECTED (rpoB Mutation)"_.
2. **Locus 2 (The Isolation Ward & Pharmacy):** A patient receiving an all-oral regimen of **Bedaquiline (400 mg OD)**, **Moxifloxacin (400 mg OD)**, and **Linezolid (600 mg OD)**, while a nurse records a baseline **ECG to check the QTc interval**.

---

## 12. Quick Revision & One-Line Exam Opener

### Quick Revision

- **Definition:** MDR-TB is defined as _M. tuberculosis_ infection resistant to at least both Isoniazid and Rifampicin.
- **Genetic Basis:** Acquired via spontaneous chromosomal point mutations (_rpoB_ for Rifampicin; _KatG/InhA_ for Isoniazid) selected by poor adherence or inadequate regimens.
- **Diagnostic Hallmark:** **GeneXpert MTB/RIF** assay detecting MTB DNA and Rifampicin resistance within **2 hours**.
- **Core Oral Regimen (Group A):** Combination of **Bedaquiline** (ATP synthase inhibitor), **Levofloxacin/Moxifloxacin** (DNA gyrase inhibitor), and **Linezolid** (23S rRNA inhibitor).
- **Major Toxicity Risk:** Additive **QTc prolongation** with Bedaquiline and Moxifloxacin (requires monthly ECGs).

---

### One-Line Exam Opener

> **Multidrug-Resistant Tuberculosis (MDR-TB) is defined as tuberculosis caused by Mycobacterium tuberculosis strains resistant to at least both Isoniazid and Rifampicin, developing primarily through spontaneous chromosomal mutations (rpoB and KatG/InhA) under selective drug pressure, diagnosed rapidly within 2 hours by GeneXpert MTB/RIF and Line Probe Assays, and managed with an all-oral second-line regimen centered on Bedaquiline, Moxifloxacin/Levofloxacin, and Linezolid.**

---

🩺 _I can also help you generate flashcards, a mock quiz, or a detailed revision checklist for drug-resistant tuberculosis whenever you're ready!_