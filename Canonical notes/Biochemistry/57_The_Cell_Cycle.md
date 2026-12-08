---
title: The Cell Cycle
subject: Biochemistry
chapter: 57
batch: 6
tags:
- cell-cycle
- cyclins
- cdks
- apoptosis
- oncogenes
- medical-notes
- neet-pg
- ini-cet
- biochemistry
aliases: []
---

# 57. The Cell Cycle

The **cell cycle** is a tightly regulated, ordered sequence of events by which a cell duplicates its genetic material and divides into two daughter cells. Proper regulation is essential for tissue homeostasis, development, and genomic integrity; dysregulation is a central hallmark of carcinogenesis.

---

## 1. Phases of the Cell Cycle

```mermaid
flowchart TD
  A[G1: growth and restriction point] --> B[S phase: DNA replication]
  B --> C[G2: preparation and DNA damage check]
  C --> D[M phase: mitosis and cytokinesis]
  D --> A
  E[p53-p21 and Rb-E2F pathways] -. regulate G1/S .-> A
  F[ATM/ATR signalling] -. check DNA integrity .-> C
```

### A. Interphase (95% of Cell Cycle Duration)
1. **$G_1$ Phase (Gap 1):**
   * *Events:* Rapid cell growth, organelle biogenesis, intense RNA and protein synthesis.
   * *Duration:* Most variable phase (determines overall cell cycle length).
   * *G0 Phase (Quiescence):* Non-dividing, metabolically active state entered from $G_1$. Can be reversible (e.g., hepatocytes upon partial hepatectomy) or permanent/terminal (e.g., neurons, cardiac myocytes).
2. **S Phase (Synthesis):**
   * *Events:* Nuclear **DNA replication** (DNA content doubles from 2C to 4C while the cell remains diploid, 2n, until chromosome segregation) and histone protein synthesis. Centrosomes duplicate.
   * *Duration:* $\sim 6–8\text{ hours}$.
3. **$G_2$ Phase (Gap 2):**
   * *Events:* Synthesis of proteins required for cell division (tubulin for mitotic spindle), growth verification, and DNA damage repair.
   * *Duration:* $\sim 3–4\text{ hours}$.

### B. M Phase (Mitosis and Cytokinesis)
* **Karyokinesis (Mitosis):** Divided into **Prophase** (chromatin condensation, centrosome migration), **Prometaphase** (nuclear envelope breakdown, kinetochore attachment), **Metaphase** (chromosomal alignment at equatorial plate), **Anaphase** (sister chromatid separation via cohesin cleavage), and **Telophase** (nuclear membrane reconstitution, chromatin decondensation).
* **Cytokinesis:** Cleavage furrow formation via actin-myosin contractile ring resulting in physical cell division.

---

## 2. Molecular Regulators: Cyclins and Cyclin-Dependent Kinases (CDKs)

Transition through the cell cycle is driven by serine/threonine protein kinases called **CDKs**, which are enzymatically active only when complexed with regulatory proteins called **Cyclins**.

| Phase Transition | Cyclin | CDK Partner | Key Substrates & Functions |
| :--- | :--- | :--- | :--- |
| **Early $G_1$** | **Cyclin D** | **CDK4 / CDK6** | Phosphorylates Retinoblastoma protein ($Rb$), releasing $E2F$ |
| **Late $G_1 \rightarrow S$** | **Cyclin E** | **CDK2** | Hyperphosphorylates $Rb$; promotes $S$-phase entry |
| **$S$ Phase** | **Cyclin A** | **CDK2** | Activates replication origins (pre-RC activation); drives DNA synthesis |
| **$G_2 \rightarrow M$** | **Cyclin B** | **CDK1 (CDC2)** | Forms **Mitosis-Promoting Factor (MPF)**; drives nuclear envelope breakdown & spindle assembly |

**Exam distinction — Rb phosphorylation state:** **Hypophosphorylated (underphosphorylated) Rb is active** and binds E2F, suppressing transcription of S-phase genes. **Hyperphosphorylated Rb is inactive** and releases E2F, permitting $G_1 \rightarrow S$ progression.

### Regulation of CDK Activity
1. **Phosphorylation/Dephosphorylation:**
   * **CAK (CDK-Activating Kinase):** Phosphorylates thr-160 residue to activate CDK.
   * **Wee1 Kinase:** Phosphorylates inhibitory sites (Thr-14, Tyr-15) to keep MPF inactive during $G_2$.
   * **Cdc25 Phosphatase:** Removes inhibitory phosphates to trigger rapid $M$-phase entry.
2. **CDK Inhibitors (CKIs):**
   * **INK4 Family ($p16^{INK4a}, p15, p18, p19$):** Specifically inhibit CDK4 and CDK6 in early $G_1$. Mutation/loss of $p16$ is frequent in melanoma and pancreatic cancer.
   * **CIP/KIP Family ($p21^{CIP1/WAF1}, p27^{KIP1}, p57$):** Broadly inhibit Cyclin E-CDK2, Cyclin A-CDK2, and Cyclin B-CDK1 complexes. Expression of $p21$ is directly induced by **$p53$**.

---

## 3. Cell Cycle Checkpoints

Checkpoints are quality-control mechanisms that arrest the cell cycle if DNA is damaged or cellular processes are incomplete.

```mermaid
flowchart TD
  A[G1/S checkpoint] --> B[Growth signals and DNA integrity]
  B -->|Pass| C[Enter S phase]
  B -->|Fail| D[Arrest, repair or senescence/apoptosis]
  E[G2/M checkpoint] --> F[Check completed replication and DNA damage]
  F -->|Pass| G[Enter mitosis]
  F -->|Fail| D
  H[Spindle assembly checkpoint] --> I[Verify kinetochore attachment]
  I -->|All attached| J[APC/C activation and anaphase]
  I -->|Unattached| K[APC/C inhibited; metaphase arrest]
```

1. **$G_1/S$ Checkpoint (Restriction Point / R-Point):**
   * *Mechanism:* 
	   * Unphosphorylated $Rb$ binds and sequesters the $E2F$ transcription factor. 
	   * Mitogenic growth factors induce **Cyclin D**, which complex with **CDK4/6** to partially phosphorylate $Rb$. 
	   * **Cyclin E-CDK2** then hyperphosphorylates $Rb$, releasing active $E2F$. 
	   * $E2F$ transactivates genes for $S$-phase entry (DNA Polymerase $\alpha$, Thymidine kinase, DHFR).
   * *DNA Damage Response:* $p53$ is stabilized by ATM/ATR phosphorylation, transactivating $p21$, which arrests the cycle in $G_1$.
2. **$G_2/M$ Checkpoint:**
   * *Mechanism:* Prevents mitotic entry in the presence of uncorrected DNA damage or incomplete DNA replication.
   * *Sensors:* **ATM** (double-strand breaks) and **ATR** (RPA-coated single-stranded DNA/replication stress, including stalled forks) activate **Chk1/Chk2** kinases, which phosphorylate and inhibit **Cdc25**, keeping Cyclin B-CDK1 inactive.
3. **Spindle Assembly Checkpoint (SAC / M-Checkpoint):**
   * *Mechanism:* Ensures all kinetochores are properly attached to spindle microtubules at the metaphase plate before anaphase initiation.
   * *Effector:* Unattached kinetochores activate the Mitotic Checkpoint Complex (MCC / Mad2-BubR1), inhibiting **APC/C (Anaphase-Promoting Complex/Cyclosome)**. Once attached, APC/C ubiquitinates **Securin**, releasing **Separase** to cleave **Cohesin** and allow chromatid segregation.

---

## 4. Tumor Suppressor Genes and Oncogenes

<<<<<<< HEAD
| Category                       | Normal Function                                                                                | Mechanism of Activation/Loss                                     | Clinical Examples                                                                                                                  |
| :----------------------------- | :--------------------------------------------------------------------------------------------- | :--------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------- |
| **$p53$ (Guardian of Genome)** | Transcription factor ==triggering $p21$ (growth arrest), DNA repair, or Bax/Puma (apoptosis)== | Loss-of-function mutation on chromosome 17p                      | **Li-Fraumeni Syndrome** (sarcomas, breast, brain, adrenal cancers); present in $>50\%$ human tumors                               |
| **$Rb$ (Retinoblastoma)**      | $E2F$ sequestration; negative regulator of $G_1 \rightarrow S$                                 | ==Two-hit loss of 13q14==                                        | **Retinoblastoma** (leukocoria), ==**Osteosarcoma**==                                                                              |
| **Proto-Oncogenes**            | Promote normal cell growth/proliferation                                                       | Gain-of-function point mutation, amplification, or translocation | **Ras** (GTPase), **Myc** (==translocation $t(8;14)$ in Burkitt lymphoma==), **HER2/neu** ($ERBB2$ amplification in breast cancer) |
=======
| Category | Normal Function | Mechanism of Activation/Loss | Clinical Examples |
| :--- | :--- | :--- | :--- |
| **$p53$ (Guardian of Genome)** | Transcription factor triggering $p21$ (growth arrest), DNA repair, or Bax/Puma (apoptosis) | Loss-of-function mutation on chromosome 17p | **Li-Fraumeni Syndrome** (sarcomas, breast, brain, adrenal cancers); present in $>50\%$ human tumors |
| **$Rb$ (Retinoblastoma)** | $E2F$ sequestration; negative regulator of $G_1 \rightarrow S$ | Two-hit loss of 13q14 | **Retinoblastoma** (leukocoria), **Osteosarcoma** |
| **Proto-Oncogenes** | Promote cell growth, proliferation, or survival | Gain-of-function point mutation, amplification, or translocation | **RAS** (small GTPase), **MYC** ($t(8;14)$ in Burkitt lymphoma), **HER2/neu** ($ERBB2$ amplification in breast cancer), **Cyclin D1** ($CCND1$; $t(11;14)$ in mantle cell lymphoma), **BCL2** ($t(14;18)$ in follicular lymphoma; anti-apoptotic) |

**RAS activation mechanism:** Normal RAS cycles between an inactive GDP-bound state and an active GTP-bound state. Its intrinsic GTPase activity, accelerated by GTPase-activating proteins (GAPs), hydrolyses GTP to GDP and switches RAS off. Oncogenic RAS mutations impair GTP hydrolysis or GAP-mediated inactivation, leaving RAS predominantly GTP-bound and sustaining downstream **RAF–MEK–ERK (MAPK)** and **PI3K–AKT** signalling.
>>>>>>> origin/main

---

## 5. Apoptosis (Programmed Cell Death)

Apoptosis is an energy-dependent ($ATP$-requiring) pathway of cell death characterized by cell shrinkage, pyknosis (nuclear condensation), karyorrhexis (fragmentation), membrane blebbing, and formation of apoptotic bodies without surrounding inflammation.

```mermaid
flowchart TD
  A[Cell stress or DNA damage] --> B[Intrinsic pathway: mitochondrial cytochrome c release]
  B --> C[Apaf-1 apoptosome]
  C --> D[Initiator caspase-9]
  D --> E[Executioner caspases-3, -6 and -7]
  F[Fas/FasL or death receptor] --> G[Initiator caspase-8]
  G --> E
  E --> H[Apoptosis]
```

### Caspases and the BCL-2 Family

* **Initiator caspases:** **Caspase-9** (intrinsic/mitochondrial pathway) and **caspase-8** (extrinsic/death-receptor pathway).
* **Executioner caspases:** **Caspase-3, -6 and -7**; caspase-3 is the major executioner commonly emphasized in exam questions.
* The **BCL-2 protein family** regulates mitochondrial outer-membrane permeabilization (**MOMP**), a key control point in intrinsic apoptosis.

| Functional Group | Key Members | Action |
| :--- | :--- | :--- |
| **Anti-apoptotic** | **BCL-2, BCL-XL, MCL-1** (also BCL-W) | Inhibit BAX/BAK and prevent MOMP and cytochrome c release |
| **Pro-apoptotic effectors** | **BAX, BAK** | Oligomerize in the outer mitochondrial membrane, forming pores that permit cytochrome c release |
| **BH3-only pro-apoptotic proteins** | **BAD, BID, BIM, PUMA, NOXA** | Sense cellular stress; neutralize anti-apoptotic proteins and/or activate BAX/BAK |

**p53 connection:** Following severe DNA damage, p53 can increase expression of pro-apoptotic proteins such as **BAX, PUMA and NOXA**. If damage cannot be repaired, BAX/BAK-mediated MOMP releases cytochrome c and activates the intrinsic caspase cascade. **BCL-2 overexpression blocks this mitochondrial release step.**

### Key Differences: Apoptosis vs. Necrosis

| Feature | Apoptosis | Necrosis |
| :--- | :--- | :--- |
| **Mechanism** | Gene-regulated, $ATP$-dependent execution | Uncontrolled, $ATP$-depleted cell lysis |
| **Cell Volume** | Shrinkage, membrane blebbing | Swelling, membrane disruption |
| **Chromatin** | Internucleosomal DNA fragmentation ($180–200\text{ bp}$ ladder on agarose gel) | Smear pattern of random DNA degradation |
| **Inflammation** | **Absent** (phagocytosis by macrophages via phosphatidylserine exposure) | **Present** (pro-inflammatory cellular contents released) |

### Other Regulated Cell-Death Pathways

| Pathway | Key Mediators | Defining Feature / Exam Clue |
| :--- | :--- | :--- |
| **Pyroptosis** | **Caspase-1** (canonical); **caspase-4/5** (noncanonical in humans); **gasdermin D** | Inflammatory, lytic cell death. Gasdermin D forms membrane pores; inflammasome-associated caspase-1 also promotes IL-1β and IL-18 maturation. |
| **Necroptosis** | **RIPK1, RIPK3, MLKL** | Regulated, necrosis-like membrane-disruptive death. RIPK3 phosphorylates MLKL, which oligomerizes at membranes; caspase-independent. |
| **Ferroptosis** | Iron, lipid peroxides, **GPX4** | Iron-dependent lipid peroxidation; failure of the glutathione–GPX4 antioxidant defence permits toxic lipid-peroxide accumulation. Caspase-independent. |

**Exam distinction:** **Apoptosis and pyroptosis are caspase-dependent.** Pyroptosis is inflammatory and lytic, whereas classical apoptosis is non-lytic and typically non-inflammatory. **Necroptosis and ferroptosis are caspase-independent** forms of regulated cell death.

---

## High-Yield NEET PG / INI-CET Clinical Facts

* **E7 Protein of HPV:** Binds and inactivates $Rb$.
* **E6 Protein of HPV:** Binds and targets $p53$ for ubiquitin-mediated proteasomal degradation.
* **Flow Cytometry / DNA Content:** $G_1/G_0$ cells have 2C DNA content, S-phase cells range from 2C to 4C, and $G_2/M$ cells have 4C DNA content. These are DNA-content (C-value) descriptions; ploidy remains 2n in ordinary diploid somatic cells before anaphase.
<<<<<<< HEAD
* ==**Bcl-2 Overexpression:** $t(14;18)$ translocation in **Follicular Lymphoma** places $BCL2$ under the heavy-chain Ig promoter, blocking cytochrome c release and preventing apoptosis.==
=======
* **BCL-2 Overexpression:** $t(14;18)(q32;q21)$ in **Follicular Lymphoma** places $BCL2$ under the immunoglobulin heavy-chain ($IgH$) enhancer, causing anti-apoptotic BCL-2 overexpression and preventing cytochrome c release.
* **Cyclin D1 Overexpression:** $t(11;14)(q13;q32)$ in **Mantle Cell Lymphoma** places $CCND1$ under the $IgH$ regulatory region, increasing Cyclin D1 and accelerating the $G_1 \rightarrow S$ transition.
* **Translocation recall:** $t(8;14)$ → **MYC** → Burkitt lymphoma; $t(14;18)$ → **BCL2** → follicular lymphoma; $t(11;14)$ → **CCND1/Cyclin D1** → mantle cell lymphoma.
>>>>>>> origin/main

---

## Related Notes
* 60 Structure of DNA
* 63 Replication of DNA Part 1
* 65 DNA Damage and Repair
* 08 Tertiary Quaternary Structure and Collagen
