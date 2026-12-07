[[C13- Arterial disease]]
# Digital Subtraction Angiography (DSA)

_(Mark Weightage: 5 Marks)_

### Definition [⭐ High-Yield]

**Digital Subtraction Angiography (DSA)** is an invasive fluoroscopic vascular imaging technique in which radiopaque contrast medium is injected directly into the arterial tree via catheterization, and computerized digital processing subtracts pre-contrast "mask" background images (bones and soft tissues) from post-contrast images, leaving an isolated, high-resolution, dynamic image of the opacified blood vessels.

---

### Basic Principle & Mechanism [⭐ High-Yield]

1. **Mask Image Acquisition**: A baseline radiological image ("mask image") of the targeted anatomical region is recorded prior to contrast injection.
2. **Contrast Injection & Frame Rate**: Radiopaque contrast medium (low-osmolality contrast media - LOCM) is injected into the target vessel, and images are acquired at **2 to 30 frames per second**.
3. **Digital Subtraction**: A digital computer electronically subtracts the pixel values of the pre-contrast mask image from all subsequent contrast-enhanced frames.
4. **Final Visual Output**: Non-vascular background structures (bones, soft-tissue shadows) are deleted, producing a high-contrast digital map of dynamic arterial flow.
5. **Patient Motion Requirement**: The patient must remain completely motionless during acquisition to achieve optimal image subtraction.

---

### Indications [⭐ High-Yield]

#### 1. Diagnostic & Gold-Standard Staging

- **Intracranial Aneurysms & Arteriovenous Malformations (AVMs)** [⭐ High-Yield]: Considered the diagnostic gold standard for visualizing cerebral vascular anatomy and planning surgical or endovascular coiling.
- **Peripheral Arterial Disease (PAD)**: Mapping arterial stenoses, occlusions, and distal outflow ("run-off") prior to revascularization.
- **Carotid & Renal Artery Stenosis**: Evaluating critical narrowing of the carotid bifurcation or renal arteries.

#### 2. Therapeutic Interventional Radiology (Concomitant Interventions) [⭐ High-Yield]

- **Percutaneous Transluminal Angioplasty (PTA) & Stenting**: Provides dynamic intraoperative roadmapping for balloon dilatation and stent deployment.
- **Intra-Arterial Thrombolysis**: Catheter placement into occluded vessels for targeted thrombolytic infusion.
- **Transcatheter Arterial Embolization**: Diagnostic localization and therapeutic occlusion of active gastrointestinal bleeding, acute vascular trauma, or tumor devascularization.

---

### Procedure / Technique (Seldinger Access) [⭐ High-Yield]

```
flowchart TD

classDef primary fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
classDef danger fill:#ffebee,stroke:#c62828,stroke-width:2px
classDef success fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
classDef warning fill:#fff8e1,stroke:#f57f17,stroke-width:2px

A[Patient Preparation & Local Anesthesia at Groin / Radial Site]:::primary --> B[Percutaneous Arterial Puncture using Seldinger Needle]:::primary
B --> C[Passage of Guidewire into Common Femoral Artery CFA]:::primary

C --> D[Intradermal Sheath Insertion over Guidewire & Catheter Advanced under Fluoroscopy]:::primary
D --> E[Acquisition of Pre-Contrast Mask Image Patient Remains Motionless]:::warning

E --> F[Intra-Arterial Injection of Radiopaque Contrast Media LOCM]:::primary
G[Computer Subtraction of Mask from Contrast Images 2-30 frames/sec]:::warning

F & E --> G
G --> H[High-Resolution Dynamic Visualization of Arterial Lumen]:::success

H --> I{Interventional Decision}:::warning
I -->|Diagnostic Only| J[Catheter Removal + Manual Compression / Closure Device]:::success
I -->|Stenosis / Occlusion Identified| K[Concomitant PTA Balloon Angioplasty / Stenting / Embolization]:::success
```

- **Vascular Access (Seldinger Technique)** [⭐ High-Yield]: Access is established percutaneously, most commonly via the **Common Femoral Artery (CFA)** in the groin under local anesthesia using a Seldinger needle and flexible guidewire. Alternative access sites include the radial or brachial arteries.
- **Catheter Placement**: A vascular sheath is introduced over the guidewire, allowing selective catheterization of target vessels (e.g., carotid, renal, or femoral arteries) under fluoroscopic guidance.
- **Contrast Injection & Subtraction**: Low-osmolality contrast medium (LOCM) is injected while sequential digital images are recorded (2–30 frames/sec) and automatically subtracted by the computer software.

---

### Differential Diagnosis / Comparison Table (DSA vs CTA vs MRA) [⭐ High-Yield]

| Feature | Digital Subtraction Angiography (DSA) [⭐ High-Yield] | Computed Tomography Angiography (CTA) [⭐ High-Yield] | Magnetic Resonance Angiography (MRA) [⭐ High-Yield] | | :--- | :--- | :--- | :--- | :--- | | **Invasiveness & Access** [⭐ High-Yield] | **Invasive (Arterial puncture via Seldinger technique)** | Minimally invasive (Intravenous peripheral line) | Non-invasive (IV contrast or non-contrast) | | **Primary Advantage** [⭐ High-Yield] | **Dynamic flow visualization + Concomitant Endovascular Intervention** | Rapid acquisition, 3D anatomical reconstruction | No ionizing radiation; separates contrast from wall calcification | | **Contrast Used** | **Intra-arterial Iodinated Contrast (LOCM)** | IV Iodinated Contrast | IV Gadolinium-based contrast | | **Major Complication Risk** [⭐ High-Yield] | **Puncture site bleeding, thrombosis, dissection (up to 5%), stroke (1–2%)** | Contrast-Induced Acute Kidney Injury (eGFR <30 mL/min/1.73m²) | Nephrogenic Systemic Fibrosis (NSF) in severe renal impairment | | **Aneurysm Size Accuracy** [⭐ High-Yield] | **Can under-read size due to mural thrombus** | Highly accurate for total outer diameter | Highly accurate |

---

### Complications & Limitations [⭐ High-Yield]

- **Local Puncture Site Complications (~5% overall rate)** [⭐ High-Yield]: Bleeding, groin hematoma, pseudoaneurysm formation, arteriovenous fistula, local arterial thrombosis, or intimal dissection.
- **Systemic & Neurological Risks**:
    - _Ischemic Stroke or Arterial Dissection (1–2%)_: Associated with cerebral catheterization.
    - _Contrast-Induced Acute Kidney Injury (AKI)_: Highest risk in patients with eGFR <30 mL/min/1.73m² or diabetic nephropathy.
    - _Anaphylactoid Reactions_: Severe allergic reactions to iodinated contrast media.
- **Diagnostic Limitation in Aneurysms**: Aneurysms filled with circumferential mural thrombus display a falsely narrowed lumen on DSA, underestimating true aneurysm size (CT scan is superior).

---

### Clinical Pearl

DSA should be reserved primarily for patients in whom a **concomitant therapeutic endovascular intervention (angioplasty, stenting, coiling, or embolization)** is anticipated, or when non-invasive imaging (DUS, CTA, MRA) is inconclusive.

---

### Exam Trap

- **The Mix-up**: Using DSA to measure the overall diameter of an Abdominal Aortic Aneurysm (AAA).
- **The Distinguishing Fact**: Aneurysms are frequently lined with thick circumferential mural thrombus. Because DSA only visualizes the patent blood-filled central lumen, **DSA gives a falsely narrowed impression of aneurysm size**. CT angiography is the investigation of choice for measuring AAA diameter.

---

### Contrast Media Safety Rule

#### Low-Osmolality Contrast Media (LOCM)

- **Name**: Low-Osmolality Non-Ionic Contrast Media (e.g., Iohexol, Iopamidol)
- **Mechanism of Action**: Radiopaque iodinated compound that absorbs X-rays during transit through the vascular bed, highlighting the arterial lumen.
- **Dose / Administration**: Lowest effective volume administered intra-arterially or intravenously; observe patient for at least 30 minutes post-injection with IV cannula in situ.
- **Toxicity & Precautions**: Risk of Contrast-Induced Acute Kidney Injury (AKI); ensure pre-procedural hydration in patients with eGFR <30 mL/min/1.73m² and discontinue metformin in diabetics to prevent lactic acidosis.

---

### Diagram Guide

### Diagram 1: Digital Subtraction Angiography (DSA) Subtraction Principle

_(Number sequentially within the answer — Diagram 1)_

- **Type**: Procedural mechanism schematic diagram.
- **Outline shape to draw**: Three sequential image frames showing mask, contrast image, and subtracted output.
- **Labels in order**:
    1. _Frame 1: Pre-Contrast Mask Image_ — visualizes bone structures and soft tissues.
    2. _Frame 2: Post-Contrast Image_ — visualizes bone structures + contrast-filled artery.
    3. _Digital Subtraction Process_ — Frame 2 minus Frame 1 (computer background elimination).
    4. _Final Subtracted Image_ — isolated high-contrast arterial lumen without background shadows.
- **Annotation worth extra marks**: _"Computerized digital subtraction of the pre-contrast mask image eliminates bony and soft tissue shadows, yielding an isolated dynamic map of the contrast-filled arterial tree."_

---

### Mnemonic / Memory Palace

#### Topic Mnemonic: D-S-A

- **D** – **D**ynamic arterial flow information with ability to perform concomitant interventions.
- **S** – **S**eldinger percutaneous common femoral artery access technique.
- **A** – **A**neurysm size under-estimated due to circumferential mural thrombus.

---

### Quick Revision

- **Definition**: Fluoroscopic technique using computer software to subtract pre-contrast background images from contrast images, isolating the arterial lumen.
- **Access Method**: Percutaneous arterial puncture using the **Seldinger technique** (usually Common Femoral Artery) under local anesthesia.
- **Gold Standard For**: Intracranial aneurysms, AVMs, and intraoperative roadmapping for endovascular angioplasty/stenting.
- **Key Complication**: Local vascular complications (5%), contrast-induced AKI, stroke/dissection (1–2%).
- **Diagnostic Pitfall**: Underestimates aneurysm size due to un-opacified mural thrombus.

---

### One-Line Exam Opener

_Digital Subtraction Angiography (DSA) is an invasive fluoroscopic vascular imaging modality utilizing percutaneous Seldinger catheterization and computerized digital background subtraction to produce dynamic, high-resolution arterial maps while enabling concomitant endovascular therapeutic interventions._

---

💡 _Would you like to review **CT Angiography vs MR Angiography**, **Seldinger Technique Procedural Steps**, or **Endovascular Interventions (PTA & Stenting)** next?_